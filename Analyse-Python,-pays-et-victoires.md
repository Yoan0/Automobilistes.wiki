Pour répondre à ma première question:

# Est que les conducteurs provenant de pays plus riches, ont un avantage?
ou plutôt, quelle est la corrélation entre le niveau de richesse d'un pays et le succès des pilotes provenant de ce pays en Formule 1 ?


J'ai importer ma base de données sql sur un notebook python, spécifiquement les victoires et les nationalités.
j'ai ensuite regoupé toutes les victoires par pays:
 ````query = """
SELECT
    Nationality AS Nationality,
    SUM(Wins) AS Total_Wins
FROM
    Driver
GROUP BY
    Nationality
ORDER BY
    Total_Wins DESC;
"""
````



J'ai ensuite regroupé cette liste avec une liste csv de chaque pays, et son pib par habitant [Source](https://databank.worldbank.org/reports.aspx?source=2&series=NY.GDP.PCAP.PP.CD&country=)

![image](https://github.com/user-attachments/assets/ba029ce5-1554-46cd-a712-3d38c93d475a)

J'ai finalement plotté les données ensemble:

![Capture d'écran 2024-09-01 140027](https://github.com/user-attachments/assets/0fe5c972-f5ff-4067-ba08-7475f81b088c)




Même si on peut voire une légère tendance de correlation linéaire, positive, celle si reste très dispersée, ce qui se confirme avec le coefficient de corrélation (corr=0.17)


Donc non, on ne peut pas conclure que la richesse d'un pays influence la quantité de victoires; il existe d'autres variables comme la culture automobiliste, l’inégalité dans le pays, etc.
Il faut aussi noter que le PIB par habitant n'est pas un facteur déterminant pour la comparaison.