Conducteurs de f1:


  SELECT DISTINCT 
      ?f1_Driver 
      ?driverLabel 
      ?race_starts 
  WHERE {
      ?f1_Driver wdt:P106 wd:Q10841764 .
      ?f1_Driver wdt:P1350 ?race_starts .
      ?f1_Driver wdt:P54 ?sports_team .
  
    SERVICE wikibase:label { 
        bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en" .
        ?f1_Driver rdfs:label ?driverLabel .
    }
}



Voici le code SPARQL pour avoir la liste des pilotes de Formule 1 dans la base de données. J'ai Quand-même dû faire quelques sacrifices de données pour l'obtenir car la base de données contenait certains pilotes sans équipe ou qui n'avaient jamais vraiment participé à la F1. J'ai filtré pour n'avoir que les pilotes avec une équipe associée à eux. Malheureusement, certains pilotes connus comme Alberto Ascari ne sont pas inclus a cause du manque de données dans Wikidata. Mais je préfere avoir une database plus courte et detaillé que longue mais avec des données manquantes