## Première inspection
Je suis rentré dans le site wikidata [d'un automobiliste au hasard ](https://www.wikidata.org/wiki/Q2239218) pour trouver les n° de proprietés dont j'avais besoin (nombre de victoires, lieux de naissance, ocupation, etc) ainsi que pour trouver le code wikidata des pilotes (wd:Q10841764)

## Requettes:
j'ai ensuite fait une première requete pour filtrer les conducteurs de f1, avec un filtre qui netoye les données (il inclus que les conducteurs avec plus d'une course de f1 dans leurs carrières):
```SELECT DISTINCT ?item ?itemLabel WHERE {
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE]", "en". }
  {
    SELECT DISTINCT ?item WHERE {
      ?item p:P106 ?statement0.
      ?statement0 (ps:P106/(wdt:P279*)) wd:Q10841764.
      ?item p:P1350 ?statement1.
      ?statement1 (psv:P1350/wikibase:quantityAmount) ?numericQuantity.
      FILTER(?numericQuantity > "1"^^xsd:decimal)
    }
  }
 }
```

J'ai ensuite ajouté les autres colonnes nécessaires pour completer la base de données:

### Victoires:
```
SELECT DISTINCT ?item ?itemLabel ?wins WHERE {
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE]", "en". }
  {
    SELECT DISTINCT ?item WHERE {
      ?item p:P106 ?statement0.
      ?statement0 (ps:P106/(wdt:P279*)) wd:Q10841764.
      ?item p:P1350 ?statement1.
      ?statement1 (psv:P1350/wikibase:quantityAmount) ?numericQuantity.
      FILTER(?numericQuantity > "1"^^xsd:decimal)
    }
  }
  OPTIONAL {
    ?item p:P1355 ?winss.
    ?winss ps:P1355 ?wins.
   }
}
```

### Datte de naissance:


Pour celle ci, j'ai du faire une première demande appelée "Birthdate" qui extrait la datte complète de chaque pilote, en suite, dans la ligne SELECT, j'ai ajouté un filtre: "(SUBSTR(STR(?dateOfBirth), 1, 4)" ou "STR..." transforme le format de la datte extraite en STRING, et "SUBSTR... 1,4" soustrait les dattes pour garder les 4 premiers caractères, donc l'année de naissance.  

```
SELECT DISTINCT ?item ?itemLabel (SUBSTR(STR(?Birthdate), 1, 4) AS ?birthYear) WHERE {
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE]", "en". }
  {
    SELECT DISTINCT ?item WHERE {
      ?item p:P106 ?statement0.
      ?statement0 (ps:P106/(wdt:P279*)) wd:Q10841764.
      ?item p:P1350 ?statement1.
      ?statement1 (psv:P1350/wikibase:quantityAmount) ?numericQuantity.
      FILTER(?numericQuantity > "1"^^xsd:decimal)
    }
  }
 
 OPTIONAL {
    ?item wdt:P569 ?Birthdate.
   }
}

```

### Nationalité:
Pour extraire la nationalité, j'ai crée une clause OPTIONAL, qui prends la propriété P27 de wikidata, je filtre ensuite pour avoir que les résultats en anglais. Pour éviter que les conducteurs qui ont plusieurs nationalités apparaissent deux fois, je regroupe les résultats (GROUP BY..), et dans la ligne SELECT, je prends un sample de ce groupe, donc dans le cas de plusieurs nationalités, le système en prendra une aux hasard
```
SELECT ?item ?itemLabel (SAMPLE(?nationalityLabel) AS ?nationality) WHERE {
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE]", "en". }
  {
    SELECT DISTINCT ?item WHERE {
      ?item p:P106 ?statement0.
      ?statement0 (ps:P106/(wdt:P279*)) wd:Q10841764.
      ?item p:P1350 ?statement1.
      ?statement1 (psv:P1350/wikibase:quantityAmount) ?numericQuantity.
      FILTER(?numericQuantity > "1"^^xsd:decimal)
    }
  }
  OPTIONAL {
    ?item wdt:P27 ?nationality.
    SERVICE wikibase:label {
      bd:serviceParam wikibase:language "en".
      ?nationality rdfs:label ?nationalityLabel.
    }
  }
}
GROUP BY ?item ?itemLabel
```





















Requete SPARQL: https://w.wiki/AhVv
### Tous ensempble:
```
SELECT DISTINCT ?item ?itemLabel ?wins ?birthYear (SAMPLE(?nationalityLabel) AS ?nationality) WHERE {
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE]", "en". }

  {
    SELECT DISTINCT ?item WHERE {
      ?item p:P106 ?statement0.
      ?statement0 (ps:P106/(wdt:P279*)) wd:Q10841764.
      ?item p:P1350 ?statement1.
      ?statement1 (psv:P1350/wikibase:quantityAmount) ?numericQuantity.
      FILTER(?numericQuantity > "1"^^xsd:decimal)
    }
  }

  OPTIONAL {
    ?item p:P1355 ?winss.
    ?winss ps:P1355 ?wins.
  }
  
  OPTIONAL {
    ?item wdt:P569 ?Birthdate.
  }
  BIND(IF(BOUND(?Birthdate), SUBSTR(STR(?Birthdate), 1, 4), "Unknown") AS ?birthYear)

  OPTIONAL {
    ?item wdt:P27 ?nationality.
    SERVICE wikibase:label {
      bd:serviceParam wikibase:language "en".
      ?nationality rdfs:label ?nationalityLabel.
    }
  }
}
GROUP BY ?item ?itemLabel ?wins ?birthYear
```