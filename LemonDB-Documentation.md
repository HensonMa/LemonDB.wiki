## LemonDB Documentation
This document is a record for the design of the LemonDB database system.

### Design
The LemonDB database system is implemented with C++ programming language. A plenty of classes is defined model this system. The first class is the Database class defined in src/db/Database.h, which represents underlying data structure of the system. The Database class includes two vectors, one storing the data of tables in the system and another storing the name of the table. Also, this class includes several functions to manipulate tables. The details of Database class are shown below.

```c++
#include <memory>
#include <unordered_map>
class Database {
private:
    static std::unique_ptr<Database> instance;
    std::unordered_map<std::string, Table::Ptr> tables;
    std::unordered_map<std::string, std::string> fileTableNameMap;
};
```
Table is the basic data structure in LemonDB. LemonDB defines the Table class in `src/db/Table.h` to represent the 'table' structure in the system. The Table includes a lot of parameters, which stores the information and data of the table. Besides, the Table class involves plenty of functions. Most of functions related to operations in LemonDB are declared and implemented in this class. The details of Table class are shown below.
```c++
// Table class
#include <limits>
#include <memory>
#include <string>
#include <unordered_map>
#include <utility>
#include <vector>
class Table {
public:
    typedef std::string KeyType;
    typedef std::string FieldNameType;
    typedef size_t FieldIndex;
    typedef int ValueType;
    static constexpr const ValueType ValueTypeMax =
      std::numeric_limits<ValueType>::max();
    static constexpr const ValueType ValueTypeMin =
      std::numeric_limits<ValueType>::min();
    typedef size_t SizeType;
private:
    /** A row in the table */
    struct Datum {
        /** Unique key of this datum */
        KeyType key;
        /** The values in the order of fields */
        std::vector<ValueType> datum;
    };
    typedef std::vector<Datum>::iterator DataIterator;
    typedef std::vector<Datum>::const_iterator ConstDataIterator;
    /** The fields, ordered as defined in fieldMap */
    std::vector<FieldNameType> fields;
    /** Map field name into index */
    std::unordered_map<FieldNameType, FieldIndex> fieldMap;
    /** The rows are saved in a vector, which is unsorted */
    std::vector<Datum> data;
    /** Used to keep the keys unique and   provide O(1) access with key */
    std::unordered_map<KeyType, SizeType> keyMap;
    /** The name of table */
    std::string tableName;
public:
    typedef std::unique_ptr<Table> Ptr;
    /**
    * A proxy class that provides abstraction on internal Implementation.
    * Allows independent variation on the representation for a table object
    *
    * @tparam Iterator
    * @tparam VType
    */
    template <class Iterator, class VType> class ObjectImpl {
        friend class Table;
        /** Not const because key can be updated */
        Iterator it;
        Table *table;
    public:
        typedef std::unique_ptr<ObjectImpl> Ptr;
        ObjectImpl(Iterator datumIt, const Table *t)
        : it(datumIt), table(const_cast<Table *>(t)) {}
        ObjectImpl(const ObjectImpl &) = default;
        ObjectImpl(ObjectImpl &&) noexcept = default;
        ObjectImpl &operator=(const ObjectImpl &) = default;
        ObjectImpl &operator=(ObjectImpl &&) noexcept = default;
        ~ObjectImpl() = default;
        KeyType key() const { return it->key; }
        void setKey(KeyType key) {
            auto keyMapIt = table->keyMap.find(it->key);
            auto dataIt = std::move(keyMapIt->second);
            table->keyMap.erase(keyMapIt);
            table->keyMap.emplace(key, std::move(dataIt));
            it->key = std::move(key);
        }
    };
    typedef ObjectImpl<DataIterator, ValueType> Object;
    typedef ObjectImpl<ConstDataIterator, const ValueType> ConstObject;
};
```
In LemonDB, each query represents a single data. A virtual class name as Query is defined in `src/query/Query.h`, which includes a targetTable and a pointer to the query which the data locates. Besides, the Query class includes two virtual functions `execute()` and `toString()`. The former one is for a specific operation and the latter one is for the operating message. The details of Query class is shown below.

```c++
class Query {
protected:
    std::string targetTable;
    int id = -1;
public:
    typedef std::unique_ptr<Query> Ptr;
    virtual QueryResult::Ptr execute() = 0;
    virtual std::string toString() = 0;
};
LemonDB achieves LOAD, COPY, DUMP, DELETE table, TRUNCATE operations by defining plenty of child classes of the Query class. For example, LemonDB defines the LoadTableQuery to achieve the LOAD operation with its internal `execution()` function. The parameters of LoadTableQuery class is shown below.

class LoadTableQuery : public Query {
    static constexpr const char *qname = "LOAD";
    const std::string fileName;
public:
  explicit LoadTableQuery(std::string table, std::string fileName)
      : Query(std::move(table)), fileName(std::move(fileName)) {}
  QueryResult::Ptr execute() override;
  std::string toString() override;
};
```

The reason to use `std::move()` function is to improve the efficiency of the system.
The details of child classes of the operations listed above can be seen in files with .h extension in `/src/query/management` folder. Besides of these child classes for specific operations, NopQuery and ComplexQuery are also two child classes of Query class, which is defined in `Query.h`. The NopQuery represents a query without data and operation. And the ComplexQuery class is defined to achieve some operations with some restricted conditions. The details of NopQuery and ComplexQuery are shown below.

```c++
class NopQuery : public Query {
public:
  QueryResult::Ptr execute() override {
    return std::make_unique<NullQueryResult>();
  }
  std::string toString() override { return "QUERY = NOOP"; }
};
class ComplexQuery : public Query {
protected:
    /** The field names in the first () */
    std::vector<std::string> operands;
    /** The function used in where clause */
    std::vector<QueryCondition> condition;
public:
    typedef std::unique_ptr<ComplexQuery> Ptr;
    std::pair<std::string, bool> initCondition(const Table &table);
    bool evalCondition(const Table::Object &object);
    bool testKeyCondition(Table &table, const std::function<void(bool, Table::Object::Ptr &&)>& function);
    const std::vector<std::string> &getOperands() const { return operands; }
    const std::vector<QueryCondition> &getCondition() { return condition; }
};
```

Comparing to the Query class, the ComplexQuery class has two more vector parameters operands and condition. The former one is a string vector which stores the name of the condition. The latter is a vector of a pre-defined structure named as QueryCondition, which stores the content of conditions. The parameters of QueryCondition struct is shown below.

```c++
struct QueryCondition {
    std::string field;
    size_t fieldId;
    std::string op;
    std::function<bool(const Table::ValueType &, const Table::ValueType &)> comp;
    std::string value;
    Table::ValueType valueParsed;
};
```
Besides, the ComplexQuery class has some functions to check the correctness of conditions, in order to check whether this query data is eligible with given conditions. The ComplexQuery class is defined to help to solve operations including DELETE query, UPDATE, SELECT, SWAP, DUPLICATE, SUM, COUNT, MAX/MIN, which has some conditions to be pre-tested. To achieve these operations, LemonDB defines some child classes based on the ComplexQuery and fills their internal `execution()` and `toString()` function. For example, for the SELECT operation, there is a class named as SelectQuery defined in `src/query/data/SelectQuery.h`, which will execute the SELECT operation after getting specific arguments. The definition of SelectQuery class is shown below, which is similar to LoadTableQuery because functions of comparing conditions is declared and finished in ComplexQuery class. The SelectQuery can directly inherit these functions.

```c++
class SelectQuery : public ComplexQuery {
  static constexpr const char *qname = "SELECT";
public:
  using ComplexQuery::ComplexQuery;
  QueryResult::Ptr execute() override;
  std::string toString() override;
};
```
The class of INSERT, DELETE, UPDATE, COUNT, ADD, SUB, DUPLICATE, SUM, SWAP operations are similar to SelectQuery class. The details and implementations of these class can be viewed in files with .h extension in `/src/query/data` folder.
When users using LemonDB, the system may meet some error for some reasons. In this case, LemonDB will send some error message back to users. To achieve this function, the LemonDB defines some structs which inherits from the standard error library. The details can be seen in `uexception.h`.

