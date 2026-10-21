## 20261021 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Anne Nerenhausen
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
* Resolution of issues
* FHIR profile on BeScoreResult: review as some issues needed to be resolved
* careteam update from RIZIV-INAMI on https://github.com/hl7-be/patient-care/issues/42
* BeEncounter: feedback on logical model & FHIR profile

#### Minutes
* [Discussing issue https://github.com/hl7-be/patient-care/issues/42](https://github.com/hl7-be/patient-dossier/issues/28) : publication is not urgent so it has been postponed

* Discussing feedback on BeScoreResult 
     * Busdoc was presented month ago in NL and FR here: https://github.com/hl7-be/core-clinical/issues/158 (repo not ok, transfering to core-clinical, https://github.com/hl7-be/patient-dossier/issues/22: the document has been divised in 2 documents, with 2 tables of elements to make a clear distinction b/w ScoreResult
     * the Belrai careset awaits input from Belrai so the FHIR profiling is on hold
     * BeScoreResult careset : old scoreresult profile needs to be aligned with recent Busdoc
     * profile is here: https://build.fhir.org/ig/hl7-be/core-clinical/en/StructureDefinition-be-scoreresult.html
     * some issues need to be resolved

* When will BeGoal included in the work with BeCareTeam and BeCarePlan? This is not urgent, there is a link with Born in Belgium, for which integration for mid 2027

* Looking into the logical model and FHIR IG of BeEncounter
     * business documentation is available here: https://github.com/hl7-be/core-clinical/issues/139 , version 0.9
     * model is available here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/encounter/en/StructureDefinition-BeModelEncounter.html
     * profile is available here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/encounter/en/StructureDefinition-be-encounter.htm

#### Next meeting date: X November 9AM

#### Agenda next meeting: 
* CareTeam: update on issue https://github.com/hl7-be/patient-care/issues/42
* update on BeEncounter (in core-clinical): feedback on model & FHIR profile
* update on BeGoal: will RIZIV-INAMI include this ?
* update on Episode of Care (in patient-dossier): publication date ETA ?
* Resolution of new issues in patient-dossier and in core-clinical
* discuss way of working forward with the Allergy careset - https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG - to plan as from mid August
