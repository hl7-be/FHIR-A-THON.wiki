## 20261029 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Anne Nerenhausen - NOT
* Arne Van Gelder
* Benny Verhamme
* Brian Thieren
* Dominiek Leclerq 
* Etienne Cantineau
* Ivan Coppieters
* Joost Fierens
* José Costa Teixeira
* Karlien Erauw
* Kris Remory
* Marcelo Romero-Cors
* Marie-Alexandra Lambot
* Philippe Baise
* Roel Barelds
* Steven Van den Berghe 
* Tak Hoo Chak
* Tomas Geens
* Vincent Jeunen

#### Excused
* Alexis Van Zeveren
* Annabel Dompas
* Cédric Louis
* Hanne Vuegen
* Jean-Michel Polfliet
* Karen Jutten
* Maximilien Dheygere
* Morgane de Coen
* Laurens Sebrechts
* Loïc Carlier
* Quinten Spillemaeckers
* Tim Bogaert
* Tom Andries
* Veerle Michiels
* Werner De Mulder
* Yurrit Avonds

#### Agenda
* BeCareTeam/Plan: update 
* FHIR profile on BeScoreResult: review as some issues needed to be resolved
* BeEncounter: feedback on logical model & FHIR profile
* Resolution of issues

#### Minutes
* Review logical model and FHIR IG of BeEncounter
     * business documentation is available here: https://github.com/hl7-be/core-clinical/issues/139 , version 0.9
     * model is available here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/encounter/en/StructureDefinition-BeModelEncounter.html
     * profile is available here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/encounter/en/StructureDefinition-be-encounter.html
     * it is dependent on CareTeam & BeEpisodeOfCare, therefor looking into BeEpisodeOfCare
     * diagnosis: pre-adopt 5R element as extension or using the BE extension
     * discussing issue https://github.com/hl7-be/core-clinical/issues/173: extension has to be on condition
     * before merging: refers to BeEpisodeOfCare, BeCareTeam; BeObservation needs to be changed to BeClinicalObservation
--> publication of BeEncounter, BeEpisodeOfCare, BeCareTeam and BeCarePlan will go together

* BeEncounter (in core-clinical): feedback on model & FHIR profile

* BeCareTeam & BeCarePlan: publication is not urgent, date wil lbe decided later
     * When will BeGoal included in the work with BeCareTeam and BeCarePlan? This is not urgent, there is a link with Born in Belgium, for which integration for mid 2027: RIZIV will start working on BusDoc, ETA TBC

* Discussing feedback on BeScoreResult 
     * Busdoc was presented month ago in NL and FR here: https://github.com/hl7-be/core-clinical/issues/158 (repo not ok, transfering to core-clinical, https://github.com/hl7-be/patient-dossier/issues/22: the document has been divised in 2 documents, with 2 tables of elements to make a clear distinction b/w ScoreResult
     * BeScoreResult careset : old scoreresult profile needs to be aligned with recent Busdoc
     * profile is here: https://build.fhir.org/ig/hl7-be/core-clinical/en/StructureDefinition-be-scoreresult.html
     * issues identified last week were resolved to be aligned with BusDoc: identifier is 0-many and mandatory, recordedDate has been added with the BE extension, recorder is mandatory and Be extension,  bodySite: binding was added, and topography, mustSupport, , component added)
     * merge into the main branch
     * publication date to be decided, it can go to WGSE
#### Next meeting date: X November 9AM

#### Agenda next meeting: 
* CareTeam: update on issue https://github.com/hl7-be/patient-care/issues/42
* update on BeEncounter (in core-clinical): feedback on model & FHIR profile
* update on BeGoal: will RIZIV-INAMI include this ?
* update on Episode of Care (in patient-dossier): publication date ETA ?
* Resolution of new issues in patient-dossier and in core-clinical
* discuss way of working forward with the Allergy careset - https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG - to plan as from mid August
