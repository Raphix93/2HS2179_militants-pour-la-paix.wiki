Ce modèle est issu de la transcription sous forme relationnelle du modèle conceptuel de cette étude.



person(pk_person, name, origin, definition, gender, death_date, fk_birth)

pursuit(pk_pursuit, fk_person, fk_occupation, fk_organisation, begin_date, end_date)

occupation(pk_occupation, name, definition)

organization(pk_organization, fk_membership, fk_geographical_place, name, definition)

birth(pk_birth, date, sources, fk_geographical_place)

geographical_place(pk_geographical_place, name, definition, longitude, latitude, fk_geographical_place_type)

publication(pk_publication, fk_person, bibliography, publication_year)

award(pk_award, fk_person, definition, date)

