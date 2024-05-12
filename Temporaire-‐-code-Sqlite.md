Pour avoir la colonne "Wins" dans Drivers, j'ai fait un compteur, qui compte la quantité de fois que chaque conducteur aparait comme "winner" dans chaque course (table Race). et affiche se numero dans wins:
```
UPDATE Driver
SET Wins = (
    SELECT COUNT(*) 
    FROM Race 
    WHERE Race.Winner = Driver.Driver
);
```