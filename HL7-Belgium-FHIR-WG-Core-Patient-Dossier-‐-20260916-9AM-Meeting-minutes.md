## 20260916 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Alexis Van Zeveren
* Benny Verhamme
* Brian Thieren
* Cédric Louis
* Etienne Cantineau
* Ivan Coppieters
* Joost Fierens
* José Costa Teixeira
* Kris Remory
* Karlien Erauw
* Marcelo Romero-Cors
* Roel Barelds
* Steven Van den Berghe 
* Tomas Geens
* Vincent Jeunen
* Werner De Mulder
* Yurrit Avonds

#### Excused
* Annabel Dompas
* Anne Nerenhausen
* Charlotte Henderickx
* Dominiek Leclerq 
* Eve Kaiser
* Hanne Vuegen
* Jan Pannecoeck
* Jean-Michel Polfliet
* Marie-Alexandra Lambot
* Maximilien Dheygere
* Morgane de Coen
* Laurens Sebrechts
* Loïc Carlier
* Nick Hermans
* Philippe Baise
* Quinten Spillemaeckers
* Tim Bogaert
* Tak Hoo Chak
* Tom Andries
* Veerle Michiels

#### Agenda
* Resolution of issues, start work on BeScoreResult, continuation of work on BeClinicalDocument, BeEpisodeOfCare, CareTeam and CarePlan

#### Minutes
* RIZIV-INAMI is presenting the busdoc on BeScoreResult (Cedric), busdoc in NL and FR are available here: https://github.com/hl7-be/patient-dossier/issues/22: 
     * this has links to the BelRAI scoring
     * identifier is mandatory, technical reason for a careset, no link to BelRAI
     * changes will be made to the busdoc following the WG discussions of today

* Updates on BeClinicalDocument: all OK so move to publication (in WGSE tomorrow) - ETA: 16 October release
     * business documentation, available here: https://github.com/hl7-be/patient-dossier/issues/17
     * logical model, see here: https://build.fhir.org/ig/hl7-be/patient-dossier/branches/clinical-report/en/StructureDefinition-BeModelClinicalReport.html
     * changes have been made as discussed last week and in issue https://github.com/hl7-be/patient-dossier/issues/23

* Discussing new issues 25 and 26 on CareTeam on PractionerRole and BeRelatedPerson: RIZIV-INAMI will modify the business documentation
     * will have an impact on the business documentation, see here: https://github.com/hl7-be/patient-dossier/issues/18
     * RIZIV-INAMI will modify the business documentation & also follow up on issue https://github.com/hl7-be/patient-dossier/issues/19


* Looking into the logical model and FHIR IG of BeEpisodeOfCare 
     * business documentation is available here: https://github.com/hl7-be/core-clinical/issues/139 , version 0.8
     * build failed due to issue with recorded date which is now in place, there is also a CreationDate (which should be added in core; create an extension with canonical url of core), but we don't want to confuse with the history of the problem (and not duplicate info)

* CareTeam: updated busdoc (BusDoc here: https://github.com/hl7-be/patient-dossier/issues/18)
     * last week's discussion on Participant role, which needs a valueset - update on 16 Sep (also link with Alivia)

* Looking into the logical model and FHIR IG of BeEncounter
     * RIZIV-INAMI still needs to validate this internally before we can discuss this in this WG (available here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/encounter/en/StructureDefinition-be-encounter.html)

#### Next meeting date: 16 September 9AM
#### Agenda next meeting: 
* updated business documentation of **BeScoreResult** by RIZIV-INAMI (Cedric L) - presentation of FHIR IG
* update on CareTeam: decision & valuesets on participant role ? by RIZIV
* update on Episode of Care (in core-clinical): is build ok now ? 
* update on BeEncounter (in core-clinical): is build ok now ? 

* **BeClinicalReport**: highest priority - review incoming issues & moved to publicatio: to be confirmed
* **Episode of Care**: continu to look into logical model & FHIR IG
     * highest priority - see here: https://github.com/hl7-be/core-clinical/issues/139 : availability of logical model & FHIR IG in patient-dossier repo ?

lower priorities
* BeEncounter: review of issues after business documentation by RIZIV/INAMI (Vincent Jeunen) on 15 July, here available https://github.com/hl7-be/core-clinical/issues/146- presentation of logical model & FHIR IG
* Resolution of new issues in patient-dossier and in core-clinical
* Status on Allergy: https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG - to plan as from mid August
