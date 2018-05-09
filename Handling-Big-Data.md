In non-test learning dataset, missing data is common. Not all students finish all the items. When the number of students and items are large, the data can be extremely sparse.

The package deals with the sparse structure in two ways:

- Efficient memory storage. 

Use collapsed list to index data. The memory usage is about 3 times of the text data file. If the workstation has 6G free memory, it can handle 2G data file. 

If the data are truly big, say billions, a mongo DAO is implemented to go beyond the memory limit of a workstation by using a cloud/server storage. 

- No joint estimation. 

Under conditional independence assumption, estimate each item's parameter is consistent but inefficient.