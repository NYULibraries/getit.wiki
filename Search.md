GetIt's search implementation uses Solr.
Title searching is tricky and is described below.

## Preprocess
Before searching the query is preprocessed and stripped of the words "the", "an", and "a". The query term is also capitalized as our indices are all capitalized.

## Contains

The contains search does a fulltext search for the given query. In doing the fulltext search, it selects results with the given query in the title. To do this it does a phrase search, which means that it boosts (or ranks more highly) results that have search terms closer together. Furthermore, it boosts results with titles that are exact matches with the query. 

## Starts with

The starts with search also does a phrase search on the title. This time the phrase slop, or the amount of slack to give between words, is at 0. It then boosts the results with titles that begin with the query, and then boosts the same thing again from within the results, this time by half. Finally, it boosts titles that have an exact match with the query, but by half of the original boost.

## Exact

The exact search does a phrase search on the title, this time boosting more highly when terms are closer together. Again, the phrase slop is set to 0, giving no slack between words. Finally, it boosts highly on results that are an exact match with the query.

## Post search

After completing the searches, the results are then sorted first in descending order by score, then alphabetically, displaying 20 results at a time.