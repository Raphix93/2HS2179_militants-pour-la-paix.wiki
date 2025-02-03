Ce modèle est issu de la transcription sous forme relationnelle du modèle conceptuel de cette étude.

Cette structure sera intégrée à la base de données : [peace_import_manuel.db](https://github.com/Raphix93/2HS2179_militants-pour-la-paix/blob/main/data/peace_import_manuel.db)

***

person(pk_person, name, origin, definition, gender, death_date, source)

pursuit(pk_pursuit, fk_person, fk_occupation, fk_organization, begin_date, end_date, source)

occupation(pk_occupation, name)

organization(pk_organization, fk_geographical_place, name, definition)

birth(pk_birth, date, source, fk_geographical_place, fk_person)

geographical_place(pk_geographical_place, name, definition, geocrss, source)

publication(pk_publication, fk_person, publication_year)

document(pk_document, fk_publication, title, bibliography)

obtainment(pk_obtainment, date, source, fk_person, fk_award)

award(pk_award, definition, source)

