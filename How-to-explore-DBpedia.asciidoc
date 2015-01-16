_To explore DBpedia_, for our case, find similar technologies to what we already know of, one needs the following links (e.g. we know a software called CloudCompare):

* http://en.wikipedia.org/wiki/CloudCompare (the corresponding wikipedia page)
* http://dbpedia.org/page/CloudCompare (the corresponding triple page)
* http://mappings.dbpedia.org/server/ontology/classes (all classes of DBpedia ontology)
* http://dbpedia.org/sparql﻿ (to run a SPARQL query e.g. example below to discover more)

_one SPARQL query example_: # object is from type #Software and combine it with objects from type #Work:

'''javascript
PREFIX dbpedia0: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>

SELECT ?Tool 
WHERE
 {
  { 
    ?Tool a dbpedia0:Software .
    ?Tool dbpprop:genre ?genre .
  }
  UNION 
    { 
    ?Tool a dbpedia0:Work .
    ?Tool dbpprop:genre ?genre .
    }
   FILTER( regex (str(?genre),'Visualization' )) .    
}
'''

lablablab....
