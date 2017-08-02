# Roadmap

##### __SQL Layer__  
- [x] Simple CRUD 
- [ ] DDL
- [ ] Query plan and optimization
    - [ ] Push down
- [ ] Distributed paging (Limit m,n)
- [ ] Distributed functions support  (e.g. MAX / MIN / COUNT / CONCAT ... )
- [ ] Distributed aggregation support
    - [ ] Group by clause
    - [ ] Order by clause
    - [ ] Distinct clause
- [ ] Distributed Join (LEFT JOIN / RIGHT JOIN / CROSS JOIN)
- [ ] Subquery
- [ ] Distributed Transactions
- [ ] Global Index and optimization
- [ ] MPP SQL

##### __API__  
- [x] MySQL protocol server
- [ ] Spark connector

##### __Admin Tool__  
- [x] Homemade admin tool(Cobar Manager)
- [ ] PhpMyAdmin 

##### __Storage__  
- [x] MySQL
- [ ] MVCC database:
    - [ ] Transactions
    - [ ] Distributed File System