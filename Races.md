


SELECT 
  ?race ?raceLabel (YEAR(?date) AS ?year) ?winner ?winnerLabel
WHERE {
  ?race wdt:P361 ?season; 
        wdt:P585 ?date.
  ?season wdt:P31 wd:Q108861375.

  OPTIONAL {
    ?race p:P1346 ?winnerStatement.
    ?winnerStatement ps:P1346 ?winner.
    ?winner wdt:P106 wd:Q10841764.  # Filter for racing drivers
  }

  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
