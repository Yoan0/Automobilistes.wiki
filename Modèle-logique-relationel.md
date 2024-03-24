### Transcription du modèle conceptuel sous forme relationnelle

--------------

Person: (
pk_Driver, fk_Name, fk_Birthplace, pk_Age, fk_Num_World_Championships, fk_Wins, pk_Active_Years, pk_Salary, pk_Familiy_in_sport, fk_Team
)


Teams: (
pk_Team, pk_Name, pk_Age, fk_Championships, fk_Wins, fk_Drivers, fk_Nationality
)



Season: (
pk_Season, fk_Season_Debut, fk_Season_Finale, pk_World_Champion, pk_Constructor_Champion
)

Race: (
pk_Race, pk_Winner, pk_Crashes, pk_Engine_Failures, fk_Location, pk_Date
)


Geographical Place: (
pk_Place, pk_Country, pk_Continent, pk_City
)


Appelation : (
pk_appelation, fk_Name, pk_Nickname, pk_Language
)


Pursuit: (
pk_Pursuit, pk_Date Beginning, pk_Date End, ??????
)