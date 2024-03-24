### Transcription du modèle conceptuel sous forme relationnelle

--------------

Person: (
pk_Driver, fk_Name, fk_Birthplace, Age, fk_Num_World_Championships, fk_Wins, Active_Years, Salary, Familiy_in_sport, fk_Team
)


Teams: (
pk_Team, Name, Age, fk_Championships, fk_Wins, fk_Drivers_pursuit, fk_Nationality
)



Season: (
pk_Season, year, World_Champion, Constructor_Champion
)

Race: (
pk_Race, Winner, DNF, fk_Location, Date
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



cambie en season, year y saque debut y finale,
y creo que ta
