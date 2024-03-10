### transcription du modèle conceptuel sous forme relationnelle

/


/


Conducteur(pk_Conducteur, fk_Nom_complet, Nationalité/es, fk_Ecuries(équipe), fK_Championnats_remportées, Victoires, Années_actif, salaire_actuel, Famille_dans_le_sport, Années_de_vie)


Ecuries(pk_ecurie, année_active, Championnats_e, Victoires_e)


Saisons de f1(pk_Saison, Durée_saison, courses_n0 , Vainceur)


Pursuit(fk_conducteur, fk_ecurie)