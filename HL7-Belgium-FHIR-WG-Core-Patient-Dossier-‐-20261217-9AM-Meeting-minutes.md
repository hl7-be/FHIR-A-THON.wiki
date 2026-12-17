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
* Discussing issue on core raised by Flanders/Vitalink: https://github.com/hl7-be/core/issues/163: change from error to warning - concern is that incorrect RIZIV-INAMI numbers still can be used. Flanders needs to check this on a business level. Anyway, having an error is never a good idea. If we make it a warning instead of an error is risky as well. We do the merge on the pull request to fix the invariants, as such it stays as an error

_* Resolution on allergy issues_
* Discussing issue on edit/delete HCP https://github.com/hl7-be/allergy/issues/114 : there might be multiple possibilities, this doesn't seem to be blocking for the implementation of the Allergy careset by the HCP
* https://github.com/hl7-be/allergy/issues/121: awaiting input from Snomed on FHIR group
* https://github.com/hl7-be/allergy/issues/101: are the valuesets final within the Allergy IG 
     * we cannot guarantee that the SNOMED-SAM mapping will exist (following meeting with SAM). We can ask for it. but the problem with mapping is not creating, it is maintaining.
     * suggestion is to add "SAM Substances" valueset or "EMA Substances" valueset (better) to the possibilities. This overlaps with SNOMED but not a 1:1 way, and EMA substances is the master source and is available anyway
     * UZ Brussels has pointed out that they have worked intensively on the allergy careset. We should have a look into the details of their implementation with NRC

* https://github.com/hl7-be/allergy/issues/110: regarding valueset that has substances that are related to medication while we stated that for medication related allergies have to use cti-extended or ATC - to discuss with NRC on 17 

* https://github.com/hl7-be/allergy/issues/135 which has a pull request https://github.com/hl7-be/allergy/pull/139 

#### Next meeting date: Thursday 7 January 9AM

#### Agenda next meeting: 
* Issues 110 & 114 by Hans: to be continued & to start with https://github.com/hl7-be/allergy/issues/114
* data of republishing: dependency on BeRelatedPerson - normally mid January
* Continuation of resolution of issues on Allergy careset - https://github.com/hl7-be/allergy/issues
* fixes on BeProblem to discuss : see https://github.com/hl7-be/core-clinical/issues/199
* Resolution of new issues in patient-dossier and in core-clinical
* update on BeGoal: will RIZIV-INAMI include this ?