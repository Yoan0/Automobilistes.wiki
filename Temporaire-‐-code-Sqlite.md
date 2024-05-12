Pour avoir la colonne "Wins" dans Drivers, j'ai fait un compteur, qui compte la quantité de fois que chaque conducteur aparait comme "winner" dans chaque course (table Race). et affiche se numero dans wins:
```
UPDATE Driver
SET Wins = (
    SELECT COUNT(*) 
    FROM Race 
    WHERE Race.Winner = Driver.Driver
);
```


pays: a metre apart aprés:
```
SELECT DISTINCT ?countryLabel ?country ?continentLabel
WHERE {
  ?race wdt:P361 ?season; 
        wdt:P585 ?date.
  ?season wdt:P31 wd:Q108861375.

  ?race wdt:P17 ?country.
  ?country wdt:P30 ?continent.

  FILTER EXISTS { ?race wdt:P17 ?country }

  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```