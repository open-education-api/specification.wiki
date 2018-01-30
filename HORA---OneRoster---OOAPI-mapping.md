Om zicht te krijgen op de BIV classificering van de OOAPI endpoints is er gekozen om gebruik te maken van de kennis die reeds voorhanden is binnen de HORA. Om dit mogelijk te maken is er een vergelijking gemaakt tussen de OOAPI en de HORA bedrfijsobjecten. Vervolgens kan de BIV classificatie van het HORA object ook worden toegepast op het OOAPI endpoint.


| Gegeven / HORA                           | In specificatie                             |                   |                         | Sec |
|------------------------------------------|---------------------------------------------|-------------------|-------------------------|-----|
| HORA                                     | LIS/CPS                                     | OneRoster         | OOAPI                   | BIV |
| Leergroep                                | organization / membership                   | class/enrollment  | CourseGoups?            | MHO |
| Minor                                    | organization / onderdeel van CourseOffering | class/enrollment  | CourseGroups            | MHO |
| Organisatie (onderdeel)                  | organization                                | school            | Faculties               | LLL |
| Onderwijseenheid                         | CourseOffering                              | Class             | Courses                 | MHO |
| Onderwijsprogramma                       | organization / onderdeel van CourseOffering | orgs/enrollment   | EducationalPlans        | MHL |
| Opleiding                                | onderdeel van CourseOffering                | orgs              | EducationalDepartments  | MHO |
| Lesgroep                                 | organization / membership                   | class/enrollment  | CourseGroups?           | MHO |
| Deelnemer                                | person                                      | person            | Persons                 | MHH |
| Leermateriaal                            | x                                           | x                 | x                       |     |
| Leeractiviteit                           | eventueel onderdeel van CourseSection       | course            | x                       |     |
| Leeractiviteitevent                      | x                                           | x                 | x                       |     |
| Context                                  | membership + person                         | user + enrollment | Persons + CourseGroups? | MHH |
| Groepen                                  | membership                                  | enrollment        | CourseGroups?           | MHO |
| Nieuwsfeeds                              | x                                           | x                 | NewsFeeds               | LLO |
| LA-rapportage                            | x                                           | x                 | x                       |     |
| Beoordelaar / Medewerker                 | person                                      | user + role       | Persons                 | MHH |
| Toetsresultaat                           | learning outcome                            | line item         | TestResults             | LHM |
| Tijdstip toetsactiviteit                 | x                                           | x                 | x                       |     |
| Beoordeelde werkstukken / Werkproduct    | x                                           | x                 | x                       |     |
| Resultaat                                | learning outcome                            | result            | CourseResults           | LHM |
| Toetsmateriaal                           | x                                           | x                 | x                       |     |
| Inschrijving                             | enrollment                                  | enrollment        | Persons + CourseGroups? | MHH |
| Beoordeelde documenten                   | x                                           | x                 | x                       |     |
| Diploma / Waardedocument                 | x                                           | x                 | x                       |     |
| Cijferlijst                              | learning outcome                            | result            | CourseResults           | LHM |
| Studievoortgang                          | x                                           | x                 | x                       |     |
| Tentamenresultaten                       | learning outcome                            | line item         | TestResults             | LHM |
| Cursusinformatie                         | CourseOffering                              | course            | Courses                 | MHO |
| Evenement                                | x                                           | x                 | NewsItems               | LLO |
| Inzetplanning                            | x                                           | x                 | x                       |     |
| Beschikbaarheid ruimtes en voorzieningen | x                                           | x                 | Rooms                   | MLM |
| Reserveringen ruimtes en voorzieningen   | x                                           | x                 | Rooms                   | MLM |
| Gebouw                                   | x                                           | x                 | Buildings               | MML |
| Datum en tijd van toetsen                | x                                           | x                 | x                       |     |
| Beschikbaarheid medewerkers              | x                                           | x                 | x                       |     |
| Rooster                                  | x                                           | x                 | Schedules               | HML |
| Bedrijfsgegevens                         | x                                           | x                 | x                       |     |
| Stage/afstudeerorganisatie               | x                                           | x                 | x                       |     |
| Stage/afstudeeropdracht                  | x                                           | x                 | x                       |     |
| Stagecontracten                          | x                                           | x                 | x                       |     |
| Portfolio                                | x                                           | x                 | x                       |     |
| Content / Onderwijsmateriaal             | x                                           | x                 | x                       |     |
| Leermateriaal                            | x                                           | x                 | x                       |     |
| Metadatering leermateriaal               | x                                           | x                 | x                       |     |
| Zoekquery                                | x                                           | x                 | x                       |     |
| URL-resultaatset                         | x                                           | x                 | x                       |     |
| Beoordeelde portfolio's                  | x                                           | x                 | x                       |     |
| Voortgang                                | x                                           | line items        | x                       |     |
| Leeractiviteit-events                    | x                                           | x                 | x                       |     |
| Learning analytics rapportage            | x                                           | x                 | x                       |     |
| Credits                                  | CourseOffering                              | result            | Courses                 | MHO |
| Agenda                                   | x                                           | x                 | x                       |     |
| Voice                                    | x                                           | x                 | x                       |     |
| Nieuws-item                              | x                                           | x                 | NewsItems               | LLO |
| Video-conference                         | x                                           | x                 | x                       |     |
| Metadatering video                       | x                                           | x                 | x                       |     |
| 2d en 3d vormen en animaties             | x                                           | x                 | x                       |     |
| Video                                    | x                                           | x                 | x                       |     |
|                                          |                                             |                   |                         |     |
|                                          | webservice binding                          | json binding      | json binding            |     |