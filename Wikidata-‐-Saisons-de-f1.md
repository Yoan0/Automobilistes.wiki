L'éxtraction des saisons était la plus simple, du fait que la Formule 1 existe depuis 1950, Il existent seulement 75 saisons (une par année), donc j'ai fàcilement extrait les données dont j'avais besoin d'un seul coup:

```
SELECT 
  ?season ?seasonLabel 
  ?edition 
  ?date 
  ?driverLabel 
  ?constructorLabel
WHERE {
  ?season wdt:P31 wd:Q108861375; # Instance of Formula 1 season
          wdt:P393 ?edition; # Edition number
          wdt:P585 ?date. # Point in time

  # Fetching driver champions
  OPTIONAL {
    ?season p:P1346 ?championshipStatement.
    ?championshipStatement ps:P1346 ?driver;
                                 pq:P642 wd:Q63436479. # Qualifier for driver champion
  }

  # Fetching constructor champions
  OPTIONAL {
    ?season p:P1346 ?constructorChampionshipStatement.
    ?constructorChampionshipStatement ps:P1346 ?constructor;
                                              pq:P642 wd:Q63436495. # Qualifier for constructor champion
  }

  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```