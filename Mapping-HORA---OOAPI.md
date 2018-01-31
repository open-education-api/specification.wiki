Om zicht te krijgen op de BIV classificering van de OOAPI endpoints is er gekozen om gebruik te maken van de kennis die reeds voorhanden is binnen de HORA. Om dit mogelijk te maken is er een vergelijking gemaakt tussen de OOAPI en de HORA bedrfijsobjecten. Vervolgens kan de BIV classificatie van het HORA object ook worden toegepast op het OOAPI endpoint.


De BIV classificering is altijd drie-delig
Beschikbaarheid
Integriteit
Vertrouwelijkheid

De legenda voor de BIV classificering is:
H = hoog,
M = midden,
L = laag,
O = openbaar  

| Gegeven   / HORA                           |                         | Security |
|--------------------------------------------|-------------------------|-----|
| HORA                                       | OOAPI                   | BIV |
| [Leergroep](https://www.wikixl.nl/wiki/hora/index.php/Leergroep)                                 | x            | MHO |
| [Minor](https://www.wikixl.nl/wiki/hora/index.php/Minor)                                      | [CourseGroups](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/course-groups)            | MHO |
| [Organisatie (onderdeel)](https://www.wikixl.nl/wiki/hora/index.php/Organisatieonderdeel)                  | [Faculties](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/faculties)               | LLL |
| [Onderwijseenheid](https://www.wikixl.nl/wiki/hora/index.php/Onderwijseenheid)                           | [Courses](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/courses)                 | MHO |
| [Onderwijsprogramma](https://www.wikixl.nl/wiki/hora/index.php/Onderwijsprogramma)                         | [EducationalPlans](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/educational-plans)        | MHL |
| [Opleiding](https://www.wikixl.nl/wiki/hora/index.php/Opleiding)                                  | [EducationalDepartments](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/educational-departments)  | MHO |
| [Lesgroep](https://www.wikixl.nl/wiki/hora/index.php/Lesgroep)                                   | x           | MHO |
| [Deelnemer](https://www.wikixl.nl/wiki/hora/index.php/Deelnemer)                                  | [Persons](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/persons)                 | MHH |
| [Leermateriaal](https://www.wikixl.nl/wiki/hora/index.php/Leermateriaal)                              | x                       |     |
| [Leeractiviteit](https://www.wikixl.nl/wiki/hora/index.php/Leeractiviteit)                             | x                       |     |
| *Nieuwsfeeds*                                | [NewsFeeds](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/news-feeds)               | LLO |
| [Beoordelaar   / Medewerker](https://www.wikixl.nl/wiki/hora/index.php/Medewerker)                 | [Persons](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/persons)                 | MHH |
| [Toetsresultaat](https://www.wikixl.nl/wiki/hora/index.php/Toetsresultaat)                             | [TestResults](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/test-results)             | LHM |
| [Toetsactiviteit](https://www.wikixl.nl/wiki/hora/index.php/Toetsactiviteit)                 | x                       |     |
| [Beoordeelde   werkstukken / Werkproduct](https://www.wikixl.nl/wiki/hora/index.php/Werkproduct)    | x                       |     |
| [Onderwijseenheidresultaat](https://www.wikixl.nl/wiki/hora/index.php/Onderwijseenheidresultaat)                                  | [CourseResults](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/course-results)           | LHM |
| [Toetsmateriaal](https://www.wikixl.nl/wiki/hora/index.php/Toetsmateriaal)                             | x                       |     |
| [Inschrijving](https://www.wikixl.nl/wiki/hora/index.php/Inschrijving)                               | Persons + CourseGroups? | MHH |
| *Cijferlijst*                                | [CourseResults](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/course-results)           | LHM |
| [Toetsresultaten](https://www.wikixl.nl/wiki/hora/index.php/Toetsresultaat)                         | [TestResults](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/test-results)             | LHM |
| Evenement                                  | [NewsItems](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/news-items)               | LLO |
| [Inzetplanning](https://www.wikixl.nl/wiki/hora/index.php/Inzetplanning)                              | x                       |     |
| [Ruimte](https://www.wikixl.nl/wiki/hora/index.php/Ruimte) | [Rooms](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/rooms)                   | MLM |
| [Voorwerp](https://www.wikixl.nl/wiki/hora/index.php/Voorwerp)   | [Rooms](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/rooms)                   | MLM |
| [Gebouw](https://www.wikixl.nl/wiki/hora/index.php/Gebouw)                                     | [Buildings](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/buildings)               | MML |
| [Toetsactiviteit](https://www.wikixl.nl/wiki/hora/index.php/Toetsactiviteit)              | x                       |     |
| Beschikbaarheid   medewerkers              | x                       |     |
| [Rooster](https://www.wikixl.nl/wiki/hora/index.php/Rooster)                                    | [Schedules](https://rawgit.com/open-education-api/specification/v2/docs.html#tag/schedules)               | HML |
| Bedrijfsgegevens                           | x                       |     |
| [Stage/afstudeerorganisatie](https://www.wikixl.nl/wiki/hora/index.php/Stage/afstudeerorganisatie)                 | x                       |     |
| [Stage/afstudeeropdracht](https://www.wikixl.nl/wiki/hora/index.php/Stage/afstudeeropdracht)                    | x                       |     |
| [Stage/afstudeeractiviteit}(https://www.wikixl.nl/wiki/hora/index.php/Stage/afstudeeractiviteit)                            | x                       |     |
| Portfolio                                  | x                       |     |
| [Content / Onderwijsmateriaal](https://www.wikixl.nl/wiki/hora/index.php/Onderwijsmateriaal)               | x                       |     |
| [Leermateriaal](https://www.wikixl.nl/wiki/hora/index.php/Leermateriaal)                              | x                       |     |
| Metadatering   leermateriaal               | x                       |     |
| Zoekquery                                  | x                       |     |
| URL-resultaatset                           | x                       |     |
| Beoordeelde   portfolio's                  | x                       |     |
| Voortgang                                  | x                       |     |
| Leeractiviteit-events                      | x                       |     |
| *Learning analytics rapportage*            | x                       |     |
| Credits                                    | Courses                 | MHO |
| Agenda                                     | x                       |     |
| Voice                                      | x                       |     |
| Nieuws-item                                | NewsItems               | LLO |
| Video-conference                           | x                       |     |
| *Metadatering video*                       | x                       |     |
| *2d en 3d   vormen en animaties*           | x                       |     |
| Video                                      | x                       |     |