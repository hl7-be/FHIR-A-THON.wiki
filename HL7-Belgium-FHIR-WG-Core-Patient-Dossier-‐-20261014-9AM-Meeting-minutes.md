## 20261014 9AM HL7 Belgium WG Core/Patient Dossier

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
* Resolution of issues, start work on BeScoreResult, continuation of work on BeClinicalDocument, BeEpisodeOfCare, CareTeam and CarePlan
* FHIR profile on BeScoreResult can start, decided by FHIR validation team on 1 Oct - not on belrai scoreresult
* https://github.com/hl7-be/patient-care/issues/42

#### Minutes
* Discussing issue https://github.com/hl7-be/patient-care/issues/42 : need feedback from business & check by Vitalink

* Discussing feedback on BeScoreResult 
     * Busdoc was presented month ago in NL and FR here: https://github.com/hl7-be/core-clinical/issues/158 (repo not ok, transfering to core-clinical, https://github.com/hl7-be/patient-dossier/issues/22: the document has been divised in 2 documents, with 2 tables of elements to make a clear distinction b/w ScoreResult
     * the Belrai careset awaits input from Belrai so the FHIR profiling is on hold
     * BeScoreResult careset : old scoreresult profile needs to be aligned with recent Busdoc
     * profile is here: https://build.fhir.org/ig/hl7-be/core-clinical/en/StructureDefinition-be-scoreresult.html
     * some issues need to be resolved

* Why is not BeGoal included in the discussion with BeCareTeam and BeCarePlan

* Looking into the logical model and FHIR IG of BeEncounter
     * business documentation is available here: https://github.com/hl7-be/core-clinical/issues/139 , version 0.9
     * model is available here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/encounter/en/StructureDefinition-BeModelEncounter.html
     * profile is available here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/encounter/en/StructureDefinition-be-encounter.htm

#### Next meeting date: 21 October 9AM

#### Agenda next meeting: 
* CareTeam: update on issue https://github.com/hl7-be/patient-care/issues/42
* update on BeEncounter (in core-clinical): feedback on model & FHIR profile
  * update on BeGoal: will RIZIV-INAMI include this ?
* update on Episode of Care (in patient-dossier): publication date ETA ?
* Resolution of new issues in patient-dossier and in core-clinical
* discuss way of working forward with the Allergy careset - https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG - to plan as from mid August
