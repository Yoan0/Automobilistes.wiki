Pour avoir la quantité de championnats remportés par chaque conducteur et par chaque équipe, j'ai dû créer une nouvelle colonne avec la valeur par défaut "0" dans les tables des conducteurs et des équipes. J'ai ensuite exécuté une requête qui compte dans la table "Seasons" toutes les fois où le nom du conducteur ou de l'équipe apparaît, et affiche ce nombre dans la colonne "Championships" de chaque conducteur ou équipe.
 

## Code conducteurs:
````
UPDATE Driver
SET Championships = (
    SELECT COUNT(*)
    FROM Season
    WHERE Season.World_Champion = Driver.Name
);
````

## Code équipes:
````
UPDATE Teams
SET Championships = (
    SELECT COUNT(*)
    FROM Season
    WHERE Season.Constructor_Champion = Teams.Name
);
````