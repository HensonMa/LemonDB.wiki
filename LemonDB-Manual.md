## LemonDB: an Efficient Multi-thread Database System
This documentation is the user manual for LemonDB database system.

### Introduction
LemonDB is an in-memory database system including basic data processing operations. Table is the basic data structure in this system and data is stored as a query in the table. With this system, users can manipulate data either on query level or on table level. To improve the performance of LemonDB database system, some data processing operations are upgraded with multi-thread implementation.

### Compilation
#### Prerequisites
- C++ compiler: Clang >= 6.0
- CMake >= 2.7
#### Linux/macOS Quick Start
```bash
$ mkdir build && cd build
$ cmake -DCMAKE_C_COMPILER=/usr/bin/clang -DCMAKE_CXX_COMPILER=/usr/bin/clang++ ../src
$ cmake --build . -- -j8
$ cd ..
```
If everything goes fine, there will be a lemondb binary `./build/lemondb`.

### Basic Operations
The LemonDB database system can support the following data processing operations.

- Query level: INSERT, UPDATE, DELETE, SELECT, SWAP, DUPLICATE, SUM, COUNT, MAX/MIN, ADD, SUB.
- Table level: LOAD, COPY, DUMP, DROP, TRUNCATE.
- System level: QUIT.

When using LemonDB, users should follow the formats below.

#### *Query Level*
**INSERT**: insert new record into a table
`INSERT () FROM Students;`

**UPDATE**: update data in a table
`UPDATE ( field value ) FROM table WHERE (cond) ...;`

**DELETE**: delete records from a table
`DELETE ( ) FROM table WHERE ( cond ) ...;`

**SELECT**: access data in a table
`SELECT ( KEY field ... ) FROM table WHERE ( cond ) ...;`

**SWAP**: swap values in a table
`SWAP ( field1 field2 ) FROM table WHERE ( cond ) ...;`

**DUPLICATE**: duplicate records
`DUPLICATE ( ) FROM table WHERE ( cond ) ...;`

**SUM**: get the sum of records
`SUM ( fields ... ) FROM table WHERE ( cond ) ...;`

**COUNT**: count the number of records
`COUNT ( ) FROM table WHERE ( cond ) ...;`

**MAX**: find the maxima in the table
`MAX ( fields ... ) FROM table WHERE ( cond ) ...;`

**MIN**: find the minima in the table
`MIN ( fields ... ) FROM table WHERE ( cond ) ...;`

**ADD**: sum up one or more fields given in fields and store the result in destField
`ADD ( fields ... destField ) FROM table WHERE ( cond ) ...;`

**SUB**: subtract values of fields from fieldSrc field and store the result in destField
`SUB ( fieldSrc fields ... destField ) FROM table WHERE ( cond ) ...;`

#### *Table Level*
**LOAD**: load a new table from a file
`LOAD tableFilePath;`

**COPY**: create a copy of an existing table with name newtable
`COPYTABLE table newtable;`

**DUMP**: dump existing table to file
`DUMP table filePath;`

**DROP**: delete an existing table
`DROP table;`

**TRUNCATE**: clear an existing table
`TRUNCATE table;`

#### *System Level*
**QUIT**: Quit database
`QUIT;`