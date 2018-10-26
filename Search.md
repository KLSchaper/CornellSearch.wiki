### Searching the documents

For regular search we used the standard Elasticsearch.search() functionality on the content. The content in this case is the set of all .txt documents parsed to JSON files. We convert raw text queries to JSON files and match these to the bodies of each text, to really search the content of the file. Command: `{"query" : {"bool" : {"should" : {"match" : {"content" : txt}}}}}`. This might be more complicated than necessary but scales easier to advanced search.

Latex expressions are mostly parsed out. This does not work completely, mainly due to mathematical expressions being difficult to handle.
