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
* FHIR profile on Be Score Result can start, decided by FHIR validation team on 1 Oct - not on belrai scoreresult
* https://github.com/hl7-be/patient-care/issues/42

#### Minutes
* https://github.com/hl7-be/patient-care/issues/42
* Discussing feedback on BeScoreResult 
     * Busdoc was presented month ago in NL and FR here: https://github.com/hl7-be/patient-dossier/issues/22: the document has been divised in 2 documents, with 2 tables of elements to make a clear distinction 
     * this careset was triggered by the collaboration agreement b/w eHealth and Belrai for which priorities have been set higher recently. The scope & use case(s) have to be clarified before the business documentation can be validated, which is necessary to proceed with the FHIR profiling
     * there was a meeting b/w RIZIV and Belrai on the implications of this profile, but it is not clear yet where the caresets will be stored ; architecture should not have an impact on the profiling
     * to be discussed in the FHIR validation team whether to proceed with the FHIR profiling

* Discussing CareTeam on PractionerRole and BeRelatedPerson: RIZIV-INAMI has modified the business documentation (Vincent)
     * https://github.com/hl7-be/patient-dossier/issues/18
     * a valueset has been put together: available here ; a lot of Snomed codes are missing so we question if this valueset has to be added to the FHIR profile ; is using the Snomed GPS codes an option ?
     * will have an impact on the business documentation, see here: https://github.com/hl7-be/patient-dossier/issues/18: not updated yet
     * RIZIV-INAMI will modify the business documentation & also follow up on issue https://github.com/hl7-be/patient-dossier/issues/19
     * updates on issues 25 & 26: update in BusDoc is necessary
* Why is not BeGoal included in the discussion with BeCareTeam and BeCarePlan

* Looking into the logical model and FHIR IG of BeEpisodeOfCare 
     * business documentation is available here: https://github.com/hl7-be/core-clinical/issues/139 , version 0.9
     * profile is available here: https://build.fhir.org/ig/hl7-be/patient-dossier/branches/episode-of-care/en/StructureDefinition-be-episode-of-care.html 
     * there is an extension for recordedDate added
     * WG agrees to move forward with publication

#### Next meeting date: 14 October 9AM

#### Agenda next meeting: 
* update on CareTeam & CarePlan: publication date ETA ?
* update on BeGoal: will RIZIV-INAMI include this ?
* update on Episode of Care (in patient-dossier): publication date ETA ?
* Resolution of new issues in patient-dossier and in core-clinical
* discuss way of working forward with the Allergy careset - https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG - to plan as from mid August
* update on BeEncounter (in core-clinical): is build ok now ? need to look into the logical model and FHIR IG of BeEncounter
     * RIZIV-INAMI still needs to validate this internally before we can discuss this in this WG (available here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/encounter/en/StructureDefinition-be-encounter.html) (Vincent): there is an issue with the valueset ServiceType for which databases within the federal administrations, which will take up some time (4 weeks)

* updated business documentation of **BeScoreResult** by RIZIV-INAMI (Cedric L): has been put on hold - no ETA, not immediately

* **BeClinicalReport**: highest priority - published ? 
* BeEncounter: review of issues after business documentation by RIZIV/INAMI (Vincent Jeunen) on 15 July, here available https://github.com/hl7-be/core-clinical/issues/146- presentation of logical model & FHIR IG
