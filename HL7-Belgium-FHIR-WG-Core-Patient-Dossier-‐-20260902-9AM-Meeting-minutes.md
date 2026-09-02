## 20260902 9AM HL7 Belgium WG Core/Patient Dossier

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
* RIZIV-INAMI is presenting the busdoc on BeScoreResult (Cedric), busdoc in NL and FR are available here: https://github.com/hl7-be/patient-dossier/issues/22: this has links to the BelRAI scoring

* Discussing new issues 25 and 26 on CareTeam on PractionerRole and BeRelatedPerson: RIZIV-INAMI will modify the business documentation
     * will have an impact on the business documentation, see here: https://github.com/hl7-be/patient-dossier/issues/18
     * RIZIV-INAMI will modify the business documentation & also follow up on issue https://github.com/hl7-be/patient-dossier/issues/19

* Updates on BeClinicalDocument 
     * business documentation, available here: https://github.com/hl7-be/patient-dossier/issues/17
     * logical model, see here: https://build.fhir.org/ig/hl7-be/patient-dossier/branches/clinical-report/en/StructureDefinition-BeModelClinicalReport.html
     * changes have been made as discussed last week and in issue https://github.com/hl7-be/patient-dossier/issues/23
     * no other remarks so this can be prepared towards publication

* Looking into the logical model and FHIR IG of BeEpisodeOfCare 
     * business documentation is available here: https://github.com/hl7-be/core-clinical/issues/139 , version 0.8
     * build failed due to issue with recorded date which is now in place, there is also a CreationDate (which should be added in core; create an extension with canonical url of core), but we don't want to confuse with the history of the problem (and not duplicate info)

* Looking into the logical model and FHIR IG of BeEncounter
     * RIZIV-INAMI still needs to validate this internally before we can discuss this in this WG (available here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/encounter/en/StructureDefinition-be-encounter.html)

#### Next meeting date: X September 9AM
#### Agenda next meeting: 
* Presentation of business documentation of **BeScoreResult** by RIZIV-INAMI (Cedric L) -

* **BeClinicalReport**: highest priority - review incoming issues & moved to publicatio: to be confirmed
* **Episode of Care**: continu to look into logical model & FHIR IG
     * highest priority - see here: https://github.com/hl7-be/core-clinical/issues/139 : availability of logical model & FHIR IG in patient-dossier repo ?
* CareTeam: updated busdoc  (BusDoc here: https://github.com/hl7-be/patient-dossier/issues/18)
lower priorities
* BeEncounter: review of issues after business documentation by RIZIV/INAMI (Vincent Jeunen) on 15 July, here available https://github.com/hl7-be/core-clinical/issues/146- presentation of logical model & FHIR IG
* Resolution of open issues : https://github.com/hl7-be/patient-dossier/issues/ 19, 20, 21...
* Status of publication of Child report (foreseen for 21 August) : confirmed ?
* Status on Allergy: https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG - to plan as from mid August
