### Transcription du modèle conceptuel sous forme relationnelle

--------------

Person: (
pk_Driver, Name, Wins, BirthYear, Nationality, fk_Num_World_Championships, fk Team_pursuit
)


Teams: (
pk_Team, Name, Wins, Nationality, fk_Championships, fk_Drivers_pursuit
)


Season: (
pk_Season, Year, Length, World_Champion, Constructor_Champion
)


Race: (
pk_Race, Race Name, Winner, Date, fk_Location
)


Geographical Place: (
pk_Place, Country, Continent
)


Pursuit: (
pk_Pursuit, Driver, Team, Date_Beginning, Date End
)