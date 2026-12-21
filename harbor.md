# Why “bicycle” found “motorcycle maintenance” and missed “cycling routes”

Harbor is a private archive app I built with on-device search. I wanted a search for “bicycle” to find something I'd saved under “bike.” It does. The more interesting results came from trying a few other phrases.

Harbor combines keyword matches with results from Apple's English word embeddings. It drops common words, averages the remaining vectors and uses cosine similarity to decide which additional items to include.

Here are five examples from a local run of Harbor's embedding code on my Mac. I used invented titles and the query `bicycle`. The cutoff was 0.55.

| Title | Similarity | Included by the semantic filter |
| --- | ---: | --- |
| bike | 0.784 | Yes |
| motorcycle maintenance | 0.590 | Yes |
| skateboard | 0.574 | Yes |
| cycling routes | 0.502 | No |
| coffee beans | 0.244 | No |

For someone planning a bike ride, I'd want “cycling routes” ahead of “motorcycle maintenance.” **No single cutoff can include the first and exclude the second with these scores.**

That matters because Harbor uses similarity to decide what gets in, then sorts by date saved. A recent motorcycle article can take the first spot while a useful route never appears.

This was a small check of the embedding code. To evaluate a change, I'd label a set of searches by hand and compare the first five results from keyword search, the current filter and a version that ranks by relevance. I'd count both the useful items each approach finds and the ones it pushes out of view.
