## 20260708 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Anne Nerenhausen
* Etienne Cantineau
* Ivan Coppieters
* José Costa Teixeira
* Karlien Erauw
* Kris Remory
* Marcelo Romero-Cors
* Marie-Alexandra Lambot
* Tak Hoo Chak
* Tim Bogaert
* Vincent Jeunen

#### Excused
* Annabel Dompas
* Benny Verhamme
* Brian Thieren
* Cédric Louis
* Charlotte Henderickx
* Dominiek Leclerq
* Eve Kaiser
* Hanne Vuegen
* Jan Pannecoeck
* Jean-Michel Polfliet
* Joost Fierens
* Laurens Sebrechts
* Loïc Carlier
* Morgane de Coen
* Nick Hermans
* Philippe Baise
* Quinten Spillemaeckers
* Roel Barelds
* Steven Van den Berghe 
* Tom Andries
* Tomas Geens
* Veerle Michiels
* Werner De Mulder
* Yurrit Avonds

#### Agenda
* Presentation of business documentation of CarePlan by RIZIV-INAMI
* Presentation of business documentation of Encounter by RIZIV-INAMI
* Presentation of FHIR IG of BeClinicalReport and Episode of Care by HL7 Belgium
* Resolution of open issues

#### Minutes
* Child report: 3 open issues 
     * there are functional discussions and meetings ongoing 
     * publication is planned for 21 August
     * will be discussed on FHIR validation meeting on 9 July

* Business documentation of **CareTeam** and **CarePlan** by RIZIV-INAMI
     * updated versions after last week's meeting available here: https://github.com/hl7-be/patient-dossier/issues/18
     * careteam busdoc was presented last week
     * careplan busdoc is presented by RIZIV/INAMI: category needs to be adapted to 0 to many (instead of 0 to 1), also in careteam
     * presenting the FHIR logical model and IG for careplan: see here https://build.fhir.org/ig/hl7-be/patient-dossier/branches/careplan-team/en/StructureDefinition-be-care-plan.html and here https://build.fhir.org/ig/hl7-be/patient-dossier/branches/careplan-team/en/StructureDefinition-be-model-care-plan.html
     * presenting the FHIR logical model and IG for careteam: see here https://build.fhir.org/ig/hl7-be/patient-dossier/branches/careplan-team/en/StructureDefinition-be-care-team.html and here https://build.fhir.org/ig/hl7-be/patient-dossier/branches/careplan-team/en/StructureDefinition-be-model-care-team.html
     * these 2 profiles will be merged to main branch

* Availability of the business documentation of **Encounter** by RIZIV-INAMI
     * available here: https://github.com/hl7-be/core-clinical/issues/146
     * will be presented on 15 July 

* **BeClinicalReport**: highest priority - review of incoming issues after today's presentation - present logical model & FHIR IG
     * business documentation available here: https://github.com/hl7-be/patient-dossier/issues/17

* Episode of Care: when can FHIR IG be presented ?
     *  business documentation available here: https://github.com/hl7-be/core-clinical/issues/139

#### Next meeting date : 15 July 9AM
#### Next meeting schedule: one meeting on 15 July and afterwards as from 19 August
#### Agenda next meeting: 
* Resolution of open issues : https://github.com/hl7-be/patient-dossier/issues/19
* Discuss progress on Child report 
* BeClinicalReport: highest priority - review of incoming issues after today's presentation - present logical model & FHIR IG
* CareTeam: presentation of business documentation by RIZIV/INAMI (Vincent Jeunen)
* CarePlan: review of issues
* Episode of Care: see here: https://github.com/hl7-be/core-clinical/issues/139
* Status on Allergy: https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG - to tackle as from mid August
* BeEncounter: presentation of business documentation by RIZIV/INAMI (Vincent Jeunen)