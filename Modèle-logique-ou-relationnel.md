Ce modèle est issu de la transcription sous forme relationnelle du modèle conceptuel de cette étude.



person(pk_person, name, origin, definition, gender, death_date, sources, fk_birth)

pursuit(pk_pursuit, fk_person, fk_occupation, fk_organization, begin_date, end_date, sources)

occupation(pk_occupation, name, definition)

membership(pk_membership, beginning_date, end_date, sources, fk_person, fk_person)

organization(pk_organization, fk_geographical_place, name, definition)

birth(pk_birth, date, sources, fk_geographical_place, fk_person)

geographical_place(pk_geographical_place, name, definition, longitude, latitude)

publication(pk_publication, fk_person, publication_year)

document(pk_document, fk_publication, title, bibliography)

obtainment(pk_obtainment, date, sources, fk_person, fk_award)

award(pk_award, fk_obtainment, definition, sources)

