# Roadmap

##### __SQL Layer__  
- [x] Simple DML/QUERY 
- [ ] Advanced SQL Parser
    - DDL/DAL
    - Homemade Instructions
- [ ] Query plan and optimization
- [ ] Relational Algebra Executor
- [ ] Distributed paging (Limit m,n)
- [ ] Distributed functions support  (e.g. MAX / MIN / COUNT / CONCAT ... )
- [ ] Distributed aggregation support
- [ ] Cost Based Optimizer
    - [ ] Data Histogram
- [ ] Distributed Join (LEFT JOIN / RIGHT JOIN / CROSS JOIN)
    - Nest Loop
    - Sort Merge
    - Hash Join
- [ ] Subquery
- [ ] Distributed Transactions
- [ ] Global Index and optimization
- [ ] MPP SQL

##### __API__  
- [x] MySQL protocol server
- [ ] TensorFlow connector

##### __Admin Tool__  
- [x] Homemade admin tool(Cobar Manager)
- [ ] PhpMyAdmin 

##### __Storage__  
- [x] MySQL
- [ ] MVCC database:
    - [ ] Transactions
    - [ ] Distributed File System