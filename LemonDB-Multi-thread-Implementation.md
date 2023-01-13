## LemonDB Multi-thread Implementation
### Overview
Our core idea of multi-thread implementation is constructing a flexible thread pool to take and perform tasks submitted by the main thread. And for each query, it will divide the searching task (check if the entry satisfies the given condition) into many sub tasks, each of which will be given to a thread in the well-designed thread pool to perform. Then the main thread will yield the result contributed from all the other threads, and perform the final operation.
### Multi-thread Library
In `multi_thread.h`
```c++
class Thread_group {
    typedef std::function<void()> task_type;
private:
    std::mutex lock_t;
    std::condition_variable cv;
    std::atomic<bool> finish;
    std::atomic<unsigned int> idle_threadCnt;
    std::vector<std::unique_ptr<std::thread>> thread_list;
    std::queue<task_type> task_queue;

    void thread_begin_work(); // thread work

public:
    explicit Thread_group();

    void set_thread(unsigned int threadCnt); // set the idle thread number, create all the other threads 

    template<class F_type, class... Args_type>
    auto worker(F_type &&func_t, Args_type &&...args_t) -> std::future<decltype(func_t(args_t...))>; // submit tasks to threads

    void close_all_threads();  // destroy all the other threads

    ~Thread_group();
};
```
`std::mutex lock_t`: lock for thread_list, task queue and `idle_threadCnt`, when threads are taking task from task pool.

`std::condition_variable cv`: conditional variable when there's no task in the task pool.

`std::atomic<bool> finish`: atomic object for mutual exclusion, indicate whether threads should be destroyed.

`std::atomic<unsigned int> idle_threadCnt`: atomic object for mutual exclusion, number of idle threads.

`std::vector<std::unique_ptr<std::thread>> thread_list`: thread pool.

`std::queue<task_type> task_queue`: task pool, FIFO principle.

`void thread_begin_work()`: take a task from `task_queue` and execute it. If empty, sleep.

`worker`: add a task into task_queue, and awake one thread to perform it.

### Query Real Implementation
We divide the task of each query into various worker to perform searching and operations on sub-portion of one given table concurrently on each thread. And then we combine the results from each worker using `std::future`, then get the final result. To improve the performance and efficiency of LemonDB database system, some operations, including ADD, SUB, DUPLICATE, SWAP, DELETE, UPDATE, SELECT, COUNT, SUM and MAX/MIN, are upgraded with multiple implementation.

### Performance Improvement
#### Delete() re-implementation
The original version of delete function in `Table.cpp` is using `std::vector::erase`, which requires time complexity of O(n). Not only does it waste a lot time, but also it pollutes the keymap index. And if we want to recover and ensure the correctness of keymap, we need extra O(n) time, which is not economical and efficient. Hence, We design a better solution to it. We move the last element of the data vector to the position where a data item needs to be deleted. Hence, the time complexity reduces to O(1), and it ensures the correctness of the original keymap index with a little help of modification.
```c++
const size_t index = this->keyMap.find(key)->second;
  keyMap[data.back().key] = index;
  keyMap.erase(key);
  data[index] = data.back();
  data.pop_back();
```
#### Multi-worker Implementation
The original version is using single thread to run each query. Our multi-thread version is dividing the table into multiple sub-workers to concurrently perform the task on each portion of a table. And considering the switch between threads and the possible cost of combining the results from all the threads, we set the boundary as 2000 lines for a table needed to be run in multiple threads. Our multi-thread version is capable of running 5-6 faster than the original single-thread version, as well as providing safe development and implementation.

#### Conditional Variable
We use conditional variable to let unused threads go to sleep. And when there's new task coming, we use `notify_one()` method to awake one to take and perform the task. This crtical thing avoids the idle thread to waste CPU cycles to loop in while, instead it voluntarily gives up the CPU and gives other useful threads CPU time to run, which increases the speed and efficiency.

### Common problems related to multi-threading & solutions to overcome
- Mutual exclusion for table data and task pool: using `std::mutex` and `lock()` & `unlock()` method to ensure the mutual exclusion of some crtical region. Also we use `std::unique_lock<std::mutex>` and `std::lock_guard<std::mutex>` to provide safer method of lock and unlock implementation.
- Deadlock avoidance: each submitted task only awake one waiting thread to task and perform the task. All the other idle threads are asleep and give up their holding locks for critical region.