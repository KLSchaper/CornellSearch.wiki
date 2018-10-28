This is a description of how our search engine should be used.

1. Download and unpack the ZIP.
2. Make sure you have all the right packages installed; mainly Elasticsearch, Wordcloud and NLTK. Also, if you want to open the returned documents, you will need Atom installed, since the title links in our interface open articles in Atom.
3. Run Latex_parsing.py with an internet connection. This downloads and parses all the data in a way the rest of the program can use it.
4. Run Elasticsearch locally.
5. Run search.py, which indexes all downloaded data to Elasticsearch.
6. Run interface.py, to use the search engine.
7. IMPORTANT: possible queries:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a) Just text, executes normal search.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b) Query containing \<field='FIELD'\> to run advanced search on your chosen author, &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;abstract or title.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c) Query containing \<date='YEAR-MONTH-DAY'\> to run advanced search on your chosen &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;date.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;d) Query containing \<facet='FACETS'\> to run faceted search on your chosen facets.
8. Enjoy!