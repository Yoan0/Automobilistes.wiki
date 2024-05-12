Dans cette requête, je voulais extraire toutes (ou le plus possible) les courses de Formule 1 depuis le début. Pour cela, j'ai d'abord cherché [une course au hasard](https://www.wikidata.org/wiki/Q106317441), et j'ai initialement voulu utiliser la propriété "instance of:.." "formula one grand prix" qui me semblait la plus logique. Donc, j'ai fait la requête suivante:

```
SELECT ?race ?raceLabel ?year
WHERE {
  ?race wdt:P31 wd:Q11924610;
        wdt:P582 ?endTime.
  BIND(YEAR(?endTime) AS ?year)
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```
Mais cela ne me donnait que les courses entre 2021 et 2024. Après avoir enquêté, je me suis rendu compte que avant 2021, les courses n'avaient pas comme "instance of" "Formula one grand prix". Donc, j'ai dû changer ma manière de chercher. J'ai vu que toutes les courses depuis le début ont la propriété "part of" et, associée à cette propriété, le championnat dans lequel cette course s'est réalisée. Donc, comme j'avais déjà cherché les championnats de F1 dans une requête précédente, j'ai fait le code suivant:
```
SELECT 
  ?race ?raceLabel (YEAR(?date) AS ?year)
WHERE {
  ?race wdt:P361 ?season; 
        wdt:P585 ?date.
  ?season wdt:P31 wd:Q108861375.

  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}


```
Qui prendra toutes les courses associées à tous les championnats. Et pour s'assurer que les résultats fassent sens, les dates (année) de chaque course doivent également correspondre à leurs courses respectives.

J'ai ensuite ajouté une clause pour avoir les code des pays de chaque course, et voila la requette complète:
```
SELECT 
  ?race ?raceLabel (YEAR(?date) AS ?year) ?winner ?winnerLabel ?country
WHERE {
  ?race wdt:P361 ?season; 
        wdt:P585 ?date.
  ?season wdt:P31 wd:Q108861375.

  OPTIONAL {
    ?race p:P1346 ?winnerStatement.
    ?winnerStatement ps:P1346 ?winner.
  }

  ?race wdt:P17 ?country.

  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```
