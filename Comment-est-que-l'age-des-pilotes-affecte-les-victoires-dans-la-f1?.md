Pour déterminer l'impacte de l'age sur les conducteurs, j'ai tout d’abord importé ma base de données sqlite, sur python. Spécifiquement, les Colonnes Driver, Name, et birtyear de la table des conducteurs, et les colonnes Year, et Winner de la table Race.

Avec ces données j'ai crée une query, qui prendra le code de chaque conducteur (Driver.Driver), et pour chaque une des victoires dans la table Race, avec le même code, elle calculera l’age du conducteur au moment de la victoire (Driver.BirtYear - Race.Year), et l'indiquera dans une nouvelle ligne de la liste crée. Finalement, les codes sont remplacées par le vrai nom du pilote.

 
![Capture d'écran 2024-09-03 134041](https://github.com/user-attachments/assets/52985626-16d6-48a2-81a9-197a1d752457)

On peut voire dans le graphe, que, comme pour tous les autres sports, l'age à un effect sur la performance des pilotes, 29 ans étant la mode, ou l'age de majeure performance des athlètes.


Il y'a aussi certains cas spécifiques, comme celui de Max Verstappen, qui montrait du talent dés ça jeunesse, et a gagné dans l'anée d'entrée à la f1.

Ou le cas de Luigi Fagioli, qui à remporté ça derniére course à l'age de 53 ans.