Welcome to the repository wiki!

Here you'll find a guide for the data repository.

The _data repository_ is meant to be a place where you can store hash-like tabular data. You can create formats that describe the nature of your data, create users that can access specific formats, assign access rules, load data, query your data and so much more.

Since this solution is entirely written in rust, it'll try to parallelize everything as much as possible. When you're loading data, it'll use more than just 1 connection to upload everything. If you want to query your data, it'll also try to parallelize the query internally. This will effectively exploit the database to its fullest extent.