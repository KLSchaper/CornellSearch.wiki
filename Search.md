### Searching the documents

For regular search we used the standard Elasticsearch.search() functionality on the content. The content in this case is the set of all .txt documents parsed to JSON files. We convert raw text queries to JSON files and match these to the bodies of each text, to really search the content of the file. Command: `{"query" : {"bool" : {"should" : {"match" : {"content" : txt}}}}}`. This might be more complicated than necessary but scales easier to advanced search.

Latex expressions are mostly parsed out. However, we were not able to eliminate all commands, mainly due to mathematical expressions being difficult to handle and the different tex versions used over time.

Nevertheless, our search performs quite well. Our limited database has very specific entries, so not every possible query returns results, but queries that fall under the topics contained in the database return relevant results.