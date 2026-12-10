## 20261212 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Alexandere Cid Margues
* Alexis Van Zeveren
* Anne Nerenhausen 
* Brecht Van Vooren
* Brian Thieren
* Dominiek Leclerq 
* Etienne Cantineau
* Hans De Keersmaecker
* Joeri Holtzem
* José Costa Teixeira
* Karlien Erauw
* Kris Remory
* Linse Matté
* Marcelo Romero-Cors
* Marie-Alexandra Lambot
* Roel Barelds 
* Steven Van den Berghe 
* Toon Keersmaekers
* Vincent Jeunen
* Veerle Michiels
* Werner De Mulder
* Yurrit Avonds

#### Excused
* Annabel Dompas
* Arne Van Gelder
* Benny Verhamme
* Cédric Louis
* Hanne Vuegen 
* Ivan Coppieters
* Jean-Michel Polfliet
* Joost Fierens
* Karen Jutten
* Loïc Carlier
* Maxime Caucheteur
* Maximilien Dheygere
* Morgane de Coen
* Laurens Sebrechts
* Philippe Baise
* Quinten Spillemaeckers
* Tak Hoo Chak
* Tim Bogaert
* Tom Andries
* Tomas Geens

#### Agenda
* Presentation of business documentation of careset LifeStyle
* Resolution of issues on Allergy careset
* BeEncounter & BeEpisodeOfCare: all ok for publication
* BeCareTeam/Plan: update before moving to publication - repo
* FHIR profile on BeScoreResult: review as some issues needed to be resolved


#### Minutes
* Presentation of business documentation of careset LifeStyle: see BusDoc here https://github.com/hl7-be/patient-dossier/issues/37
    * logical model: https://build.fhir.org/ig/hl7-be/lifestyle/branches/lifestyle/en/StructureDefinition-BeModelLifestyle.html
    * profile here: https://build.fhir.org/ig/hl7-be/lifestyle/branches/lifestyle/en/StructureDefinition-be-observation-lifestyle.html
    * clarifying that vaping is included in tobacco

* Starting resolution on allergy issues
* https://github.com/hl7-be/allergy/issues/133: need for pre-publication of BeRelatedPerson with the updated valueset for RelationshipType 
    * there is no official valueset provided by RIZIV-INAMI, an unofficial will be made available
    * BeRelatedPerson has to be added to core: see Busdoc here, name of Related person is missing and has to be added (as it is mandatory for EHDS), goal was to keep it simple and have only patient and relationship. Do we need recorder and recorderdate ? We agree to go forward decide to only include patient and relationship
    * https://github.com/hl7-be/core/pull/172/changes: valueset has to be updated

* https://github.com/hl7-be/allergy/issues/136: the identifier is on the profile but not in the BusDoc - to be done by RIZIV-INAMI
* https://github.com/hl7-be/allergy/issues/135: how to deal with historically registered allergies that are in free text (no structure, no Snomed) 
* https://github.com/hl7-be/allergy/issues/129: here it was confirmed that there are 2 ways to add free text - intervault and Toon will check it out
* https://github.com/hl7-be/allergy/issues/123: to be analysed by RIZIV BeSafeShare 
* https://github.com/hl7-be/allergy/issues/121: transversal business rules for all caresets will be created by RIZIV, also to add in IG by josé
* https://github.com/hl7-be/allergy/issues/116: discussed
* https://github.com/hl7-be/allergy/issues/111



#### Next meeting date: Thursday 11 December 9AM - 1 hour

#### Agenda next meeting: 
* Issues 110 & 114 by Hans
* data of republication: dependency on BeRelatedPerson
* Continuation of resolution of issues on Allergy careset - https://github.com/hl7-be/allergy/issues
* feedback after presentation of BusDoc on careset Lifestyle: 26 Nov by Alexandre - repo: patient-dossier 
* fixes on BeProblem to discuss : see https://github.com/hl7-be/core-clinical/issues/199
* BeCareTeam/Plan: repo patient-care update 
* update on BeEncounter and BeEpisodeOfCare (in core-clinical) & BeCareTeam/Plan: FHIR profile moved to main? publication date ETA ?
* Resolution of new issues in patient-dossier and in core-clinical
* update on BeGoal: will RIZIV-INAMI include this ?