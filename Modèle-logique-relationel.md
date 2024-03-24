### Transcription du modèle conceptuel sous forme relationnelle

--------------

Person: (
pk_Driver, Name, fk_surname, fk_Birthplace, Age, fk_Num_World_Championships, fk_Wins, Active_Years, Familiy_in_sport, fk_Team
)


Teams: (
pk_Team, Name, Age, fk_Championships, fk_Wins, fk_Drivers_pursuit, fk_Nationality
)



Season: (
pk_Season, Season Debut, Season Finale, World_Champion, Constructor_Champion, Year
)

Race: (
pk_Race, Winner, fk_Location, Date
)


Geographical Place: (
pk_Place, Country, Continent, City
)


Appelation : (
pk_appelation, fk_Name, Nickname, Language
)


Pursuit: (
pk_Pursuit, Date_Beginning, Date End, ??????
)