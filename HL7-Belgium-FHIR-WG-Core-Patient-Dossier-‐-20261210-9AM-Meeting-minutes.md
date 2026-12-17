## 20261210 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Alexis Van Zeveren
* Anne Nerenhausen 
* Dominiek Leclerq 
* Etienne Cantineau
* Hans De Keersmaecker
* Ivan Coppieters
* José Costa Teixeira
* Karlien Erauw
* Kris Remory
* Kristof Gentens
* Marcelo Romero-Cors 
* Marie-Alexandra Lambot
* Maxime Caucheteur
* Morgane de Coen
* Philippe Baise
* Roel Barelds (2nd half)
* Steven Van den Berghe 
* Tomas Geens
* Toon Keersmaekers
* Vincent Jeunen
* Veerle Michiels
* Werner De Mulder

#### Excused
* Alexandere Cid Margues
* Annabel Dompas
* Arne Van Gelder
* Benny Verhamme
* Brecht Van Vooren
* Brian Thieren
* Cédric Louis
* Hanne Vuegen 
* Jean-Michel Polfliet
* Joeri Holtzem
* Joost Fierens
* Karen Jutten
* Linse Matté 
* Loïc Carlier
* Maximilien Dheygere
* Laurens Sebrechts
* Quinten Spillemaeckers
* Tak Hoo Chak
* Tim Bogaert
* Tom Andries
* Yurrit Avonds

#### Agenda
* Presentation of business documentation of careset LifeStyle
* Resolution of issues on Allergy careset
* BeEncounter & BeEpisodeOfCare: all ok for publication
* BeCareTeam/Plan: update before moving to publication - repo
* FHIR profile on BeScoreResult: review as some issues needed to be resolved


#### Minutes
* Issue on core raised by Flanders/Vitalink: https://github.com/hl7-be/core/issues/163: change from error to warning - concern is that incorrect RIZIV-INAMI numbers still can be used. Flanders needs to check this on a business level. Anyway, having an error is never a good idea.

* Looking for final feedback on business documentation of careset LifeStyle: see BusDoc here https://github.com/hl7-be/patient-dossier/issues/37
    * logical model: https://build.fhir.org/ig/hl7-be/lifestyle/branches/lifestyle/en/StructureDefinition-BeModelLifestyle.html
    * profile here: https://build.fhir.org/ig/hl7-be/lifestyle/branches/lifestyle/en/StructureDefinition-be-observation-lifestyle.html
    * clarifying that vaping is included in tobacco

* Resolution on allergy issues
* https://github.com/hl7-be/allergy/issues/110: regarding valueset that has substances that are related to medication while we stated that for medication related allergies have to use cti-extended or ATC - to discuss with SAM on 14 Dec - discussion & decision to be continued

#### Next meeting date: Thursday 17 December 9AM - 2 hours

#### Agenda next meeting: 
* Issues 110 & 114 by Hans: to be continued & to start with https://github.com/hl7-be/allergy/issues/114
* data of republishing: dependency on BeRelatedPerson - normally mid January
* Continuation of resolution of issues on Allergy careset - https://github.com/hl7-be/allergy/issues
* fixes on BeProblem to discuss : see https://github.com/hl7-be/core-clinical/issues/199
* Resolution of new issues in patient-dossier and in core-clinical
* update on BeGoal: will RIZIV-INAMI include this ?