### Transcription du modèle conceptuel sous forme relationnelle




Conducteur(pk_conducteur, fk_complete_name, nationalite, fk_ecuries, fK_championships, victoires, active_years, salaire_actuel, famille_dans_le_sport, Age)


ecuries(pk_ecurie, active_years_e, championships_e, victoires_e)


Saisons de f1(pk_saison, season_lenght, courses_n0 , winner)


Pursuit(fk_conducteur, fk_ecurie)