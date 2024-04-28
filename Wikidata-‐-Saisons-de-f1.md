L'éxtraction des saisons était la plus simple, du fait que la Formule 1 existe depuis 1950, Il existent seulement 75 saisons (une par année), donc j'ai fàcilement extrait les données dont j'avais besoin, qui peut etre séparéée en deux parties:

[Acces à la requette](https://w.wiki/9uZg)

```
SELECT 
  ?season ?seasonLabel ?edition ?date ?driverLabel ?constructorLabel
WHERE {
  ?season wdt:P31 wd:Q108861375;
          wdt:P393 ?edition;
          wdt:P585 ?date.

```

et: 

```
  OPTIONAL {
    ?season p:P1346 ?championshipStatement.
    ?championshipStatement ps:P1346 ?driver;
                                 pq:P642 wd:Q63436479. 
  }

  
  OPTIONAL {
    ?season p:P1346 ?constructorChampionshipStatement.
    ?constructorChampionshipStatement ps:P1346 ?constructor;
                                              pq:P642 wd:Q63436495. 
  }

  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```

### Explication:
La clause "SELECT" indique les noms des colonnes que je voudrais extraire. J'extrait premièrement l'élément "Season", où j'indique le code de la propriété, et j'en profite pour y retirer l'édition (numéro de saison) et la date de début de la saison.

Suite à cela, les deux clauses "OPTIONAL" extraient le conducteur vainqueur à chaque saison, et l'équipe gagnante (qui n'est pas nécessairement l'équipe du pilote gagnant, mais l'équipe dont les deux conducteurs ont fait le plus de points).


Finalement il y'a une ligne pour s'assurer que les résultats soient en anglais et ne se répètent pas
