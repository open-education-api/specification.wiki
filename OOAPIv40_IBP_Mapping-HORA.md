# Mapping OOAPI 4.0 to BIV 

## CIA and BIV
CIA (or in Dutch BIV) classifications help institutions to choose proper measures to secure and optimise systems that have been classified. CIA is an acronym for Confidentiality, integrity and availability. More information on CIA/BIV can be found [here](https://nl.wikipedia.org/wiki/BIV-classificatie)

</br>

## Institutions in the lead 
Determining the CIA classification of an OOAPI endpoint is usually done by institutions themselves since they are in the best position to assess impact regarding for instance availability issues. 

</br>

## Classification through matching
This document helps institutions to get a general overview of the objects within the specification and their preliminary CIA classification. The objects and specifically the end points in question are [OOAPI endpoints](https://open-education-api.github.io/specification/v4/docs.html). To make a preliminary CIA classification we have chosen to map the endpoints to [HORA](https://www.wikixl.nl/wiki/hora/index.php/Hoofdpagina). This is done by mapping the OOAPI objects to HORA company objects. These HORA company objects already have a CIA consensus from architects at the educational institutions. 

<br/>

## The OOAPI objects
![OOAPI objects and their relationships in a schema](https://github.com/open-education-api/specification/blob/master/v4/OOAPI_model_v4.png?raw=true)

<br/>

## Description of the objects
|OOAPI object                           |OOAPI endpoint                         | description                    |
|---------------------------------------|---------------------------------------|--------------------------------|
|service                                | "/"                                   | The service additional metadata needed to make the OOAPI fit for this organization.|
|organizations                          | "/organizations"                      | The organizations that are responsible for the execution and recognition of education.|
|organizationRelations                  | "/organizations"                      | The relations between different organizations mainly parent-child relations or indication of root.|
|educations                             | "/programs" "/courses" "/components"  | A genaralization object that is used mainly for aggregating shared information across programs, courses and components.|
|programs                               | "/programs"                           | A coherent set of educational courses, aimed at the realization of competences or objectives in the field of knowledge, insight, attitudes and skills that the person who completes the program must have.|
|programRelations                       | "/programs"                           | The relations between different programs mainly parent-child relations or indicaiton of root.|
|courses                                | "/courses"                           | A coherent set of educational components, aimed at the realization of competences or objectives in the field of knowledge, insight, attitudes and skills that the person who completes the course must have.|
|components                             | "/componenten"                           | Educational components, aimed at the realization of competences or objectives in the field of knowledge, insight, attitudes and skills that the person who completes the component must have.|
|educationOfferings                     | "/offerings"  | A genaralization object that is used mainly for aggregating shared information on the offerings of programs, courses and components. Offerings have a global timeframe, or academicSession, e.g. a period to which students can enroll|
|programOfferings                       | "/offerings"  | An offering of a specific program in a academicSession|
|courseOfferings                        | "/offerings"  | An offering of a specific course in a academicSession|
|componentOfferings                     | "/offerings"  | An offering of a specific component in a academicSession|
|academicSessions                       | "/academicsessions"  | The academic sessions provides information about the different time periods a program, course or component (education) can be offered|
|offeringAssociations                   | "/associations"  | An offeringAssociation provides the information regarding the association between an offering (of type program, course or component) and a person (e.g. students, lecturers, etc).|
|persons                   | "/persons"  | A person that has a relationship with this institution |
|rooms                                  | "/rooms"  | Rooms are part of a building where an activity can take place. Including detail information on the resources available, number of seats, etc. (Updated continuously)
|buildings                              | "/buildings"  | Building that is currently used by the organization. Including all location details.
|newsfeeds                              | "/news-feeds"  | Clustering of news items usually based on a specific topic.
|newsitems                              | "/news-items"  | Text which used to inform readers about events which are considered newsworthy or important. These news items are messages usually clustered in a feed regarding a specific topic.

<br/>

## The HORA objects for education and education support

![HORA company objects and their relationships in a schema](https://github.com/open-education-api/specification/wiki/HORA2_onderwijsobjecten_wiki.png)


## CIA and BIV
CIA (or BIV) is a triad of 
- Confidentiality
- Integrity
- Availability


These three elements of the trias are then classified in 4 different levels:
- H = high
- M = medium,
- L = low,
- P = publicly available  

<br/>

## Overview of OOAPI enpoints and their classification

| Data element                           |                         | Security | Security |
|--------------------------------------------|--------------------------------|-----|-----|
|OOAPI object                           |Maps to HORA object                | HORA CIA*    | HORA BIV
|service                                | x (could be part of Institute: "Instelling" )                                    | LLL | LLL |
|organizations                          | Organization "Organisatie"            | LLL | LLL |
|organizationRelations                  | Organization "Organisatie"            | LLL | LLL |
|educations                             | Study, Program, Minor, Unit of study: "Opleiding, Onderwijsprogramma, Minor, Onderwijseenheid" | LHM | MHL |
|programs                               | Study, Program "Opleiding, Onderwijsprogramma"                           | LHM | MHL |
|programRelations                       | x (could be part of Study, Program, Minor, Unit of study: "Opleiding, Onderwijsprogramma, Minor, Onderwijseenheid")                          | LHM | MHL |
|courses                                | Unit of study "Onderwijseenheid" | PHM | MHP |
|components                             | Learning activity, Test activity "Leeractiviteit, toetsactiviteit"                           | LHM | MHL |
|educationOfferings                     | Exam program, Unit of study implementation, Study activity "Examenprogramma, Onderwijseenheiduitvoering, Onderwijsactiviteit" | LHM | MHL |
|programOfferings                       | Exam program "Examenprogramma"  | LHM | MHL |
|courseOfferings                        | Educational Unit Execution "Onderwijseenheiduitvoering"  | PHM | MHP |
|componentOfferings                     | Educational Activity "Onderwijsactiviteit"  | LMM | MML |
|academicSessions                       | x (could be part of Exam program, Unit of study implementation, Study activity "Examenprogramma, Onderwijseenheiduitvoering, Onderwijsactiviteit")                           | LHM | MHL |
|offeringAssociations                   | Unit of study participation, Study Activity  "Onderwijseenheiddeelname, Deelnemeractiviteit"  | HMM | MMH |
|persons                   | Pariticpant, Employee  "Individu, Deelnemer, Alumus, Medewerker, Contact"  | HHM | MHH |
|rooms                                  | Room: "Ruimte"   | MLM | MLM |
|buildings                              | Building: "Gebouw"  | LMM | MML |
|newsfeeds                              | x (could be cluster of Notification: "Melding")  | LLL | LLL |
|newsitems                              | Melding: "Notification"  | LLL | LLL |

<br/>
<br/>

\* When a OOAPI objects maps to more than one HORA object the CIA classification is based on the highes values of the joint objects, eg if CIA for object one is LLH and for object two is HLL, the combined CIA classification results in HLH

