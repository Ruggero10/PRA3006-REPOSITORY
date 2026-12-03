# PRA3006-REPOSITORY

My "Programming in the life sciences" repository on GitHub

Possible research questions:

1) What are the genes involved in the pathogenesis of type 1 diabetes that are targets of autoimmune attacks? 
(and possible molecular structures that would be able to bind the targets' bonding sites from the major histocompatibility complex proteins?)

2) What are the genes that are shared in the pathogenesis of type 1 diabetes and celiac disease?

By searching "celiac disease" on Wikidata and then going down to the "genetic association" section you can find all the genes involved in the celiac disease.

By searching "type-1 diabetes" on Wikidata and then going down to the "genetic association" section you can find all the genes involved in type-1 diabetes mellitus.

I tried to write a more specific query on the Wikidata Query Service, not only to find the genes involved in type-1 diabetes mellitus, but also to find the genes that only encode for proteins that are autoantigens in order to find the targets of the autoimmune attacks. However, I could not get any result with this query:

SELECT ?gene ?geneLabel ?protein ?proteinLabel
WHERE
{
  ?gene wdt:P2293 wd:Q124407;
        wdt:P688 ?protein.
  ?protein wdt:P31 wd:Q4072475.
    SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],mul,en". }
}

At this point, I tried to write a less specific query, without the autoantigens detail:

SELECT ?gene ?geneLabel ?protein ?proteinLabel
WHERE
{
  ?gene wdt:P2293 wd:Q124407;
        wdt:P688 ?protein.
    SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],mul,en". }
}

With this query I managed to obtain 41 results.


I created a simple SPARQL query to obtain the genes involved in Celiac disease:

SELECT ?gene ?geneLabel 
WHERE
{
  VALUES ?disease {wd:Q11088}
  ?gene wdt:P2293 ?disease;
    SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],mul,en". }
}

I created a simple SPARQL query to obtain the genes involved in type-1 diabetes mellitus:

SELECT ?gene ?geneLabel 
WHERE
{
  VALUES ?disease {wd:Q124407}
  ?gene wdt:P2293 ?disease;
    SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],mul,en". }
}


I then tried to create a SPARQL query to get only the genes that are shared between the two diseases:

SELECT ?gene ?geneLabel 
WHERE
{
  ?gene wdt:P2293 wd:Q11088,
        wd:Q124407   
    SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],mul,en". }
}

However, there are too few results. This makes the research question less interesting.

I then tried to search for a more interesting question.

Which genes are involved in the pathogenesis of type 1 diabetes mellitus and are also shared with other autoimmune diseases (specifying which ones)?

I therefore tried to create a SPARQL query to obtain the genes that are involved in type 1 diabetes mellitus, but that are also associated with other autoimmune diseases:

SELECT DISTINCT ?gene ?geneLabel ?disease ?diseaseLabel
WHERE
{
  ?gene wdt:P2293 wd:Q124407.
  
  {?disease wdt:P279* wd:Q8084905.}
  UNION
  {?disease wdt:P31/wdt:P279* wd:Q8084905.}
  
  ?gene wdt:P2293 ?disease.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en,it". }
}
ORDER BY ?geneLabel ?diseaseLabel
LIMIT 1000

By using this query I got 64 results.

SPARQL endpoint: Wikidata Query Service 
https://query.wikidata.org/

final link: https://ruggero10.github.io/PRA3006-REPOSITORY/

