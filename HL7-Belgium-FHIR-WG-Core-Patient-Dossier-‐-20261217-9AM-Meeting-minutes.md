## 20261217 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Alexis Van Zeveren
* Anne Nerenhausen 
* Benny Verhamme
* Dominiek Leclerq 
* Hans De Keersmaecker
* Ivan Coppieters
* Joost Fierens
* José Costa Teixeira
* Karlien Erauw
* Kris Remory
* Kristof Gentens
* Marcelo Romero-Cors 
* Marie-Alexandra Lambot
* Maxime Caucheteur
* Morgane de Coen
* Roel Barelds (1st half)
* Steven Van den Berghe 
* Toon Keersmaekers
* Veerle Michiels
* Werner De Mulder

#### Excused
* Alexandere Cid Margues
* Annabel Dompas
* Arne Van Gelder
* Brecht Van Vooren
* Brian Thieren
* Cédric Louis
* Etienne Cantineau
* Hanne Vuegen 
* Jean-Michel Polfliet
* Joeri Holtzem
* Karen Jutten
* Linse Matté 
* Loïc Carlier
* Maximilien Dheygere
* Laurens Sebrechts
* Philippe Baise
* Quinten Spillemaeckers
* Tak Hoo Chak
* Tim Bogaert
* Tom Andries
* Tomas Geens
* Vincent Jeunen
* Yurrit Avonds

#### Agenda
* Presentation of business documentation of careset LifeStyle
* Resolution of issues on Allergy careset
* BeEncounter & BeEpisodeOfCare: all ok for publication
* BeCareTeam/Plan: update before moving to publication - repo
* FHIR profile on BeScoreResult: review as some issues needed to be resolved


#### Minutes
* Discussing issue on core raised by Flanders/Vitalink: https://github.com/hl7-be/core/issues/163: change from error to warning - concern is that incorrect RIZIV-INAMI numbers still can be used. Flanders needs to check this on a business level. Anyway, having an error is never a good idea. If we make it a warning instead of an error is risky as well. 

* Looking for final feedback on business documentation of careset LifeStyle: see BusDoc here https://github.com/hl7-be/patient-dossier/issues/37
    * logical model: https://build.fhir.org/ig/hl7-be/lifestyle/branches/lifestyle/en/StructureDefinition-BeModelLifestyle.html
    * profile here: https://build.fhir.org/ig/hl7-be/lifestyle/branches/lifestyle/en/StructureDefinition-be-observation-lifestyle.html
    * clarifying that vaping is included in tobacco

* Resolution on allergy issues
* https://github.com/hl7-be/allergy/issues/110: regarding valueset that has substances that are related to medication while we stated that for medication related allergies have to use cti-extended or ATC - to discuss with SAM on 14 Dec - discussion & decision to be continued

#### Next meeting date: Thursday 18 December 9AM - 2 hours

#### Agenda next meeting: 
* Issues 110 & 114 by Hans: to be continued & to start with https://github.com/hl7-be/allergy/issues/114
* data of republishing: dependency on BeRelatedPerson - normally mid January
* Continuation of resolution of issues on Allergy careset - https://github.com/hl7-be/allergy/issues
* fixes on BeProblem to discuss : see https://github.com/hl7-be/core-clinical/issues/199
* Resolution of new issues in patient-dossier and in core-clinical
* update on BeGoal: will RIZIV-INAMI include this ?