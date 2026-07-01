## 20260701 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Annabel Dompas
* Anne Nerenhausen
* Benny Verhamme
* Brian Thieren
* Dominiek Leclerq
* Etienne Cantineau
* Hanne Vuegen
* Jean-Michel Polfliet
* José Costa Teixeira
* Karlien Erauw
* Kris Remory
* Loïc Carlier
* Morgane de Coen
* Tak Hoo Chak
* Tim Bogaert
* Vincent Jeunen
* Yurrit Avonds

#### Excused
* Cédric Louis
* Charlotte Henderickx
* Eve Kaiser
* Jan Pannecoeck
* Joost Fierens
* Laurens Sebrechts
* Marcelo Romero-Cors
* Marie-Alexandra Lambot
* Nick Hermans
* Philippe Baise
* Quinten Spillemaeckers
* Roel Barelds
* Steven Van den Berghe 
* Tom Andries
* Tomas Geens
* Veerle Michiels
* Werner De Mulder

#### Agenda
* Presentation of business documentation of CareTeam and CarePlan by RIZIV-INAMI
* Presentation of business documentation of Encounter by RIZIV-INAMI
* Presentation of business documentation of Episode of Care by RIZIV-INAMI
* Looking at open issues
* Presentation of FHIR IG of BeClinicalReport

#### Minutes
* Presentation of business documentation of CareTeam and CarePlan by RIZIV-INAMI
     * available here: https://github.com/hl7-be/patient-dossier/issues/18
     * looking at the careteam definition of FHIR R4 int'l: https://hl7.org/fhir/R4/careteam.html
     * discussing the elements
     * 
* Presentation of business documentation of Encounter by RIZIV-INAMI
     * available here: https://github.com/hl7-be/core-clinical/issues/146

* BeDocument: is very generic (flemish version of child report is based on this), status of when the business documentation will be available  - ETA: TBC
     * under BeDocument there will be Clinical report as a type of document
     * **BeClinicalReport**: business documentation is ready and is presented by RIZIV/INAMI (Tom Andries) in the meeting: see NL and FR version in https://github.com/hl7-be/patient-dossier/issues/17
     * please raise your comments in the issue 17

* Device: no remarks/issue on business documentation, version 1.0 is the most recent one
     * FHIR IG of BeDevice is here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/master/en/StructureDefinition-be-device.html 
     * FHIR IG of BeDeviceUseStatement is here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/master/en/StructureDefinition-be-device-use-statement.html
     * validated by this WG, move towards publication following the process (WGSE - MB/BC): publication foreseen of end of Sep

* Episode of Care: no remarks/issue on business documentation, version 0.8 is the most recent one
     * FHIR IG is here: https://github.com/hl7-be/core-clinical/issues/139
     * validated by this WG, move towards publication following the process (WGSE - MB/BC): publication foreseen of end of Sep

* Status on Allergy: https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG
     * clean-up of issues has been done in May
     * meetings ongoing to move to resolution of issues
     * most probably in September

* Which other caresets are in the pipeline ?
     * CarePlan and CareTeam: generic profiles & business documentation is being worked on by RIZIV/INAMI: need to be aligned with current existing profiles - presentation on 1 July

#### Next meeting date : 1 July 9AM
#### Agenda next meeting: 
* BeClinicalReport: review of incoming issues after today's presentation - present logical model & FHIR IG
* Status on Allergy: https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG
* CarePlan and CareTeam: generic - presentation of business documentation by RIZIV/INAMI (Vincent Jeunen)
* status of BeEncounter