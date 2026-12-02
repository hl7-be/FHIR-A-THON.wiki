## 20261203 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Alexandere Cid Margues
* Alexis Van Zeveren
* Annabel Dompas (partially)
* Anne Nerenhausen 
* Brecht Van Vooren (partially)
* Brian Thieren
* Dominiek Leclerq 
* Etienne Cantineau
* Hans De Keersmaecker
* Ivan Coppieters
* Joeri Holtzem
* Joost Fierens (partially)
* José Costa Teixeira
* Karlien Erauw
* Kris Remory
* Linse Matté
* Marcelo Romero-Cors
* Marie-Alexandra Lambot
* Philippe Baise
* Roel Barelds (partially)
* Tomas Geens
* Toon Keersmaekers
* Vincent Jeunen

#### Excused
* Arne Van Gelder
* Benny Verhamme
* Cédric Louis
* Hanne Vuegen 
* Jean-Michel Polfliet
* Karen Jutten
* Loïc Carlier
* Maxime Caucheteur
* Maximilien Dheygere
* Morgane de Coen
* Laurens Sebrechts
* Quinten Spillemaeckers
* Steven Van den Berghe 
* Tak Hoo Chak
* Tim Bogaert
* Tom Andries
* Veerle Michiels
* Werner De Mulder
* Yurrit Avonds

#### Agenda
* Presentation of business documentation of careset LifeStyle
* Resolution of issues on Allergy careset
* BeEncounter & BeEpisodeOfCare: all ok for publication
* BeCareTeam/Plan: update before moving to publication - repo
* FHIR profile on BeScoreResult: review as some issues needed to be resolved


#### Minutes
* Discussing issue on the build of Care Team: https://github.com/hl7-be/patient-care/issues/50 and 48 - WG agrees and status moved to resolved
* Presentation of business documentation of careset LifeStyle: see BusDoc here https://github.com/hl7-be/patient-dossier/issues/37
    * logical model: https://build.fhir.org/ig/hl7-be/lifestyle/branches/lifestyle/en/StructureDefinition-BeModelLifestyle.html
    * profile here: https://build.fhir.org/ig/hl7-be/lifestyle/branches/lifestyle/en/StructureDefinition-be-observation-lifestyle.html
    * discussion on links with medication (abuse) and addictions & problem: so therefore clear guidance on the use of this careset will be necessary

* Starting resolution on allergy issues
* https://github.com/hl7-be/allergy/issues/134: how to update a resource in the vault
    * clear guidance is needed on this before the end of 2026
    * link with issue https://github.com/hl7-be/allergy/issues/114

* https://github.com/hl7-be/allergy/issues/101: 

#### Next meeting date: Thursday 11 December 9AM - 1 hour

#### Agenda next meeting: 
* Continuation of resolution of issues on Allergy careset - https://github.com/hl7-be/allergy/issues
* feedback after presentation of BusDoc on careset Lifestyle: 26 Nov by Alexandre - repo: patient-dossier 
* fixes on BeProblem to discuss : see https://github.com/hl7-be/core-clinical/issues/199
* BeCareTeam/Plan: repo patient-care update 
* update on BeEncounter and BeEpisodeOfCare (in core-clinical) & BeCareTeam/Plan: FHIR profile moved to main? publication date ETA ?
* Resolution of new issues in patient-dossier and in core-clinical
* update on BeGoal: will RIZIV-INAMI include this ?