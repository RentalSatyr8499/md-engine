* Indexing is a data structure technique to optimize the performance of a database by {{minimizing the number of disk accesses}} required when a query is processed.
    * Without an index, answering a query means fetching every tuple and testing the `WHERE` condition on each one. Ex. finding 2nd year students with fewer than 45 credits in a 10,000-tuple `students` relation.
    * The basic search algorithm is linear, and indexing helps performance, especially for complex queries like joins.
    * The common structure used by a typical DBMS is the {{B+ tree}}.
    * The key for the index can be any attribute or set of attributes, and need not be the key of the relation the index is built on.
    * Rule of thumb: create an index on the attribute that is used {{frequently in the search}}.
    * Book analogy: a book's table of contents works like a primary (clustered) index, and a book's index works like a secondary (unclustered) index.
* An index record has two fields: {{search key}} (the field(s) on whose values the index is based, may be the primary key or a candidate key, in sorted order) and {{data reference}} (holds the address of the disk block where the key value can be found).
* Selection of indexes is a trade-off:
    * An index on an attribute may speed up queries in which a value, or a range of values, is specified for that attribute, and may speed up joins involving that attribute.
    * Every index built on one or more attributes of a relation makes insertions, deletions, and updates to that relation more complex and time-consuming.
    * Database designers must analyze the trade-off.
* Aspects to consider when choosing an indexing technique:
| aspect | what it means |
|---|---|
| Access types | finding records with a specified attribute value, or with a value in a specified range |
| Access time | time needed to find a particular data item or set of data items |
| Insertion time | time to find the place to insert, plus time to insert, plus time to update the index structure |
| Deletion time | time to find the data item, plus time to delete it, plus time to update the index structure |
| Space overhead | space occupied by the index structure, weighed against performance |
* Two types of file organization:
    * Sequential file organization (ordered index): indices are based on the {{sorted ordering}} of the values. Generally fast, and the basic, traditional structure most DBs use.
    * Hash file organization (hash index): indices are based on a {{uniform distribution}} of values across a range of buckets. A hash function determines which bucket a value is assigned to.
    * Ex. sequential file: `Instructor` records stored in sorted order of instructor ID, and the search key defines the sequential order of the file.
    * Ex. hash file: a bucket array `0` to `B-1`, where the hash function maps each search key to a bucket holding `(key, pointer)` pairs.
* Ordered index structures: a file may have several indices on different search keys.
    * Primary index (clustered index): the search key {{defines the sequential order of the file}}. The search key of a clustering index is often the primary key, but not necessarily.
    * Secondary index (unclustered index): the search key {{specifies an order different from the sequential order of the file}}. It uses an extra level of indirection, with pointers to all the records.
    * Ex. primary index on `Instructor` ID: fast, but can result in unnecessary indices and a big space needed.
    * Ex. secondary index on `dept_name`: improves performance of queries on non-primary keys but imposes overhead.
* An ordered index is created on the basis of the key of the table, with the two fixed fields (search key, data reference) and a unique 1:1 mapping to each record. Since primary keys are stored in sorted order, search is quite efficient. Two types: dense index and sparse index.
* Dense index: an index record is created for {{every}} search key value.
    * Needs more space to store the index records.
    * Ex. find the instructor with ID 58583 by following the index entry's pointer directly to the record.
    * A primary index that is dense on an ordered table is redundant (it requires unnecessary space), so a primary index on an ordered table is always sparse.
    * On a non-primary key, the pointer points to the first data record with the search value, and the rest of the records are sorted on the same search key, so dense indices support range queries.
    * Lookup: scan the index for key `K`, follow the pointer, and read the block containing the record. The index is usually kept in main memory, so only one disk I/O is performed during lookup. Since the index is sorted, binary search can be used: with `n` search keys, at most {{`log2(n)`}} steps are needed.
* Sparse index: one key-pointer pair per {{data block}}, used when indices are too large for a dense index.
    * Can be used only if the relation is stored in sorted order of the search key.
    * Ex. find the instructor with ID 22222: start with the search-key value less than or equal to the desired value, then linear search within the block.
    * Lookup: binary search the sparse index for the greatest key `≤ K`, retrieve the pointed block, then search within the block. Two binary searches, so it is efficient in space but may require more computation time.
* Dense vs sparse:
| dense | sparse |
|---|---|
| Faster in general | Requires less space |
| Needs more space | Less maintenance for insertions and deletions |
* More on indexing:
    * When a primary key is created for a table, the table is ordered based on the primary key, and at least one sparse index is created on that record to reduce search time.
    * If a column (or some columns) is declared `UNIQUE`, a secondary index is created on it.
    * Every index introduces more data and more overhead on insert, delete, and update, so we cannot just add indices to any table.
    * Read-heavy DBs: can index a lot (if space allows). Write-heavy DBs: index sparingly (take a balanced approach). Write-only DBs: one or no index.
* Multi-level indices: if an index is too large to fit in main memory, it must be fetched from disk one block at a time, and searching results in several disk reads.
    * If there are no overflow blocks in the index, use binary search; if there are overflow blocks, use sequential search.
    * Solution: use a sparse index on the index.
    * Ex. two-level sparse index: binary search the outer index, scan the index block until the correct record is found, then scan the data block pointed to for the desired record.
    * For very large files, add additional levels; levels improve search performance, but indices at all levels must be updated on insertion or deletion.
* Updating indices: all associated indices must be updated when a record is inserted into or deleted from a file.
| operation | dense index | sparse index |
|---|---|---|
| Insertion | insert the search key value if not present | no change unless a new block is created; if the first search key value appears in the new block, insert the search key value |
| Deletion | if it is the last record with that key, delete the search key value | if the deleted key was the block's entry, replace the key value's entry with the next search key value if not already present |
* As the database and file grow, index performance degrades and reorganization is costly, so B+ trees are used to maintain indices.
    * A B+ tree is a balanced sorted tree that allows fast search and maintenance without file overflow pages.
    * It has exactly one root, a unique path from the root to each leaf, and all paths are the same length (balance).
    * Keys are stored only at the leaves; internal nodes hold references that guide the search from the root to the leaves.
    * `n` is the number of pointers at any given node (the tree is extensible in `n`).
* B+ tree nodes: each node is exactly one disk page ("page" and "node" are used interchangeably), and a node contains `n` pointers and `(n − 1)` key values.
    * Ex. with `n = 5`, a root with keys 25, 50, 75 routes keys by range: `< 25`, `25 ≤ key < 50`, `50 ≤ key < 75`, `≥ 75`, down to leaves holding the actual keys, with a direct 1:1 mapping to the actual data.
| node type | contents | occupancy |
|---|---|---|
| Leaf node | each entry is a key value plus a pointer to the storage location of the matching data; leaves are chained into a linked list | `⌈(n−1)/2⌉ ≤` key values `≤ (n−1)` (ex. `n = 4`: at least 2, at most 3) |
| Internal node | a multilevel (sparse) index; each entry is a reference value plus a pointer to child nodes | `⌈n/2⌉ ≤` pointers `≤ n` (ex. `n = 4`: at least 2, at most 4) |
| Root node | one or more reference values plus pointers to leaf or internal nodes | `1 ≤` key values `≤ (n−1)`; at least two pointers if it points to internal nodes, at least one entry if it is the only node in the tree |
* For an `n`-order B+ tree with height `h`, the maximum number of records indexed is {{`r_max = n^h − n^(h−1)`}} and the minimum is {{`r_min = 2(n/2)^(h−1)`}}.
* Searching a B+ tree: use the sorted property. At each node with keys `k1, k2, ..., kn`, follow the subtree for the range the search key falls into (`search key < k1`, `k1 ≤ search key < k2`, ..., `search key ≥ kn`). If the search key is found at a leaf, return the position the pointer locates; otherwise the search key is not found. A leaf pointer is the address of a disk block.
* Insertion into a B+ tree:
    * Locate the leaf node where the key goes. If the leaf is not full, place the key.
    * If the leaf is full, split the leaf, place the key, and copy the key up to the parent.
    * If the parent is full, split the parent and push the middle value up; if the parent is the root, create a new root. Reorganize the parent's pointers, copy the key to the split node, and update the upper levels as needed.
* Deletion from a B+ tree:
    * Locate the leaf node. If the key is not found, do nothing. If found, remove the key and its pointer from the leaf and shift keys as needed.
    * If the deletion violates the B+ tree properties (underflow): if a sibling is more than half full, redistribute by transferring the first or last key of the sibling into the node and update the parent. Otherwise merge the node with a sibling, update the keys of the combined node, update the parents and redistribute pointers, combining and collapsing upper levels as needed.
* Low `n` vs high `n`:
| small `n` (tall, thin tree) | large `n` (short, wide tree) |
|---|---|
| Advantage: consistent performance, equal depth means constant lookup time | Advantage: low overhead |
| Disadvantage: high overhead on insert and delete, must reorganize up and down the tree | Disadvantage: performance varies |
    * Read-heavy DB: consistent time, so use low `n`. Read/write-mix DB: less overhead, so use high `n`.
* Index-sequential files vs B+ tree indices:
    * Index-sequential files degrade as the file grows because many overflow blocks are created, and periodic reorganization of the entire file is required.
    * B+ trees automatically reorganize with small, local changes when data is inserted or deleted, and range queries on indexed attributes are fast. Their disadvantage is extra insertion and deletion overhead and space overhead.
    * B+ trees are used extensively in all DBMS, as alternatives to index-sequential files.
* Clustered vs unclustered, revisited: with a clustered index, records close in the index are close in the data; with an unclustered index, they are not.
* Cost of disk I/O operations (assume a disk block holds 4 tuples, and we want tuples with key values 40 to 85):
    * No index: sequential scanning, estimated cost = {{number of blocks scanned}}.
    * Clustered index (index and data sorted the same way): estimated cost = {{selectivity estimate × number of blocks}}.
    * Unclustered index (index and data sorted differently): estimated cost = {{selectivity estimate × number of tuples}}. Worst case, a different block is read every time, so choose keys carefully.
    * Ex. with 100 blocks, 10,000 tuples, and selectivity `X = 0.1`: no index costs 100 (the number of blocks), while an unclustered index costs `0.1 × 10000 = 1000`. A full sequential scan is the better option when selectivity is high (many tuples match) or the ratio of tuples to blocks is high.
* Creating indices in SQL:
    * {{`CREATE INDEX index_name ON table_name(column)`}} (unclustered by default)
    * {{`CREATE INDEX index_name ON table_name(column1, column2)`}} (column order specifies precedence in sorting)
    * {{`CREATE CLUSTERED INDEX index_name ON table_name(column1, column2)`}} (reorders the data on disk; fails if another clustered index exists)
* Wrap-up: an index may speed up queries where a value or range is specified for the attribute, and may speed up joins involving that attribute, but every index makes insertions, deletions, and updates more complex and time-consuming. When creating indices, take the transactions that will be executed into account, and create indices to match the expected query workload.
* Practice: POTD 6 has you construct a B+ tree with `n = 5` for the keys 10, 15, 20, 30, 60, 65, 80, 95, 100, 112, 124, 140, 148 (inserted in ascending order), count the pointers followed for the range query 40 to 85, then apply inserts (18, 40, 85, 138, 135, 120) and a delete (124) in order.
