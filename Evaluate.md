# Evaluate

We tested our search engine with the following queries: 3 simple search queries, 1 advanced search query and 1 faceted search query. We specified the information need behind the query.

`<topic number="1"  >`\
    `<query>black hole event horizon</query>`\
    `<description>Find information on the event horizon of black holes.`\
    `</description>`\
`</topic>`

`<topic number="2"  >`\
    `<query>solar ring spot statistics</query>`\
    `<description>Find information on how many solar spots (rings) occured.`\
    `</description>`\
`</topic>`

`<topic number="3"  >`\
    `<query>hash function</query>`\
    `<description>Find information on hash functions.`\
    `</description>`\
`</topic>`

`<topic number="4"  >`\
    `<query>magnets year='2002'</query>`\
    `<description>Find general information on magnets from the year 2002.`\
    `</description>`\
`</topic>`

`<topic number="5"  >`\
    `<query>radiation facet='quantum'</query>`\
    `<description>Find information on quantum radiation.`\
    `</description>`\
`</topic>`

We let 2 judges judge the 10 results on relevancy to the information need, represented below in a bitstring over the ranked results (1 = relevant, 0 = not relevant).

| Query | Judge 1  | Judge 2  | P@10 | P@10 |
|-------|----------|----------|------|------|
| 1     |1111101110|1001000100| 0.8  | 0.3  |
| 2     |0000000000|0000000000| 0.0  | 0.0  |
| 3     |0000000000|0000000000| 0.0  | 0.0  |
| 4     |0111101000|0010101000| 0.5  | 0.3  |
| 5     |0000000000|0000000000| 0.0  | 0.0  |
|       |          |      Avg.| 0.26 | 0.12 |

As you can see, query 2, 3 and 5 did not return any relevant results. This probably has to do with the fact that our database is focussed around High Energy Physics, a topic we know very little about, and could not give knowledgeable about. But you can see that the queries that did return relevant results show that higher ranked result have a higher chance of being relevant. For more on the evaluation of simple search, advanced search and faceted search, see the respective wiki pages.

We calculated Cohen's Kappa for the judges agreement score (0 = minimal agreement, 1 = maximal agreement).\
Kappa = 0.5592