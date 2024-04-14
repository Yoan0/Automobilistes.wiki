### # Premiers contact
j'ai fait un permier test de requette des automobilistes (en anglais) pour avoir une vue d'ensemble:
```
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?driverName
WHERE {
  ?driver a dbo:FormulaOneRacer ;
          rdfs:label ?driverName .
  FILTER(LANG(?driverName) = "en")
}
```
Je pouvais déjà constater des données manquantes, telles que le pilote Mick Schumacher, ainsi que d'autres informations à nettoyer. Mais le problème principal est survenu lorsque j'ai cherché une fiche [d'un automobiliste au hasard](https://dbpedia.org/page/Lewis_Hamilton) pour illustrer mon exemple, et trouver des données à extraire. Malheureusement, grand nombre d'informations cruciales ne se trouvent pas dans l'infobox, mais sont plutôt 'cachées' dans les commentaires de l'individu, fesant leur extraction impossible.


L'exploration sur dbpedia était catastrophique, leurs systéme ne stock pas le nombres de victoires, ni d'autres données, et leur [table de données](https://dbpedia.org/sparql?default-graph-uri=http%3A%2F%2Fdbpedia.org&query=PREFIX+dbo%3A+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2F%3E%0D%0APREFIX+dbr%3A+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2F%3E%0D%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+dbp%3A+%3Chttp%3A%2F%2Fdbpedia.org%2Fproperty%2F%3E%0D%0A%0D%0ASELECT+%3FdriverName+%28COUNT%28%3Fwin%29+as+%3Fwins%29%0D%0AWHERE+%7B%0D%0A++%3Fdriver+a+dbo%3AFormulaOneRacer+%3B%0D%0A++++++++++rdfs%3Alabel+%3FdriverName+.%0D%0A++FILTER%28LANG%28%3FdriverName%29+%3D+%22en%22%29%0D%0A%0D%0A++OPTIONAL+%7B%0D%0A++++%3Fwin+a+dbo%3AGrandPrix+%3B%0D%0A+++++++++dbo%3Awinner+%3Fdriver+.%0D%0A++%7D%0D%0A%7D%0D%0AGROUP+BY+%3FdriverName%0D%0A&format=text%2Fhtml&timeout=30000&signal_void=on&signal_unconnected=on)

La requette:
```PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dbp: <http://dbpedia.org/property/>

SELECT ?driverName (COUNT(?win) as ?wins)
WHERE {`
  ?driver a dbo:FormulaOneRacer ;
          rdfs:label ?driverName .
  FILTER(LANG(?driverName) = "en")

  OPTIONAL {`
    ?win a dbo:GrandPrix ;
         dbo:winner ?driver .
  }
}
GROUP BY ?driverName
```
