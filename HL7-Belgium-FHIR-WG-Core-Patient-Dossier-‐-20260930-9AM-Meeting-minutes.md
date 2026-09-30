## 20260930 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Anne Nerenhausen
* Benny Verhamme
* Brian Thieren
* Cédric Louis
* Dominiek Leclerq 
* Etienne Cantineau
* Hanne Vuegen
* Jean-Michel Polfliet
* Joost Fierens
* José Costa Teixeira
* Karen Jutten
* Kris Remory
* Karlien Erauw
* Marcelo Romero-Cors
* Marie-Alexandra Lambot
* Roel Barelds
* Steven Van den Berghe 
* Tak Hoo Chak
* Tomas Geens
* Vincent Jeunen
* Werner De Mulder
* Yurrit Avonds

#### Excused
* Alexis Van Zeveren
* Annabel Dompas
* Charlotte Henderickx
* Eve Kaiser
* Ivan Coppieters
* Jan Pannecoeck
* Maximilien Dheygere
* Morgane de Coen
* Laurens Sebrechts
* Loïc Carlier
* Nick Hermans
* Philippe Baise
* Quinten Spillemaeckers
* Tim Bogaert
* Tom Andries
* Veerle Michiels

#### Agenda
* Resolution of issues, start work on BeScoreResult, continuation of work on BeClinicalDocument, BeEpisodeOfCare, CareTeam and CarePlan

#### Minutes
* Discussing feedback on BeScoreResult 
     * Busdoc was presented last time and available  in NL and FR here: https://github.com/hl7-be/patient-dossier/issues/22: this has links to the BelRAI scoring
     * this careset was triggered by the collaboration agreement b/w eHealth and Belrai for which priorities have been set higher recently. The scope & use case(s) have to be clarified before the business documentation can be validated, which is necessary to proceed with the FHIR profiling

* Discussing new issues 25 and 26 on CareTeam on PractionerRole and BeRelatedPerson: RIZIV-INAMI will modify the business documentation (Vincent)
     * will have an impact on the business documentation, see here: https://github.com/hl7-be/patient-dossier/issues/18: not updated yet
     * RIZIV-INAMI will modify the business documentation & also follow up on issue https://github.com/hl7-be/patient-dossier/issues/19

* Looking into the logical model and FHIR IG of BeEpisodeOfCare 
     * business documentation is available here: https://github.com/hl7-be/core-clinical/issues/139 , version 0.8
     * build failed due to issue with recorded date which is now in place, there is also a CreationDate (which should be added in core; create an extension with canonical url of core), but we don't want to confuse with the history of the problem (and not duplicate info)
there is a branch in patient dossier & in core clinical, it will be in core clinical 

* CareTeam: updated busdoc (BusDoc here: https://github.com/hl7-be/patient-dossier/issues/18)
     * last week's discussion on Participant role, which needs a valueset - work on valueset is ongoing (also link with Alivia)

* Looking into the logical model and FHIR IG of BeEncounter
     * RIZIV-INAMI still needs to validate this internally before we can discuss this in this WG (available here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/encounter/en/StructureDefinition-be-encounter.html) (Vincent): there is an issue with the valueset ServiceType for which databases within the federal administrations, which will take up some time (4 weeks)

#### Next meeting date: 16 September 9AM
#### Agenda next meeting: 
* update on CareTeam: decision & valuesets on participant role ? by RIZIV
* update on Episode of Care (in core-clinical): is build ok now ? 
* discuss way of working forward with the Allergy careset 
* update on BeEncounter (in core-clinical): is build ok now ? 


* updated business documentation of **BeScoreResult** by RIZIV-INAMI (Cedric L): has been put on hold - no ETA, not immediately

* **BeClinicalReport**: highest priority - review incoming issues & moved to publicatio: to be confirmed
* **Episode of Care**: continu to look into logical model & FHIR IG
     * highest priority - see here: https://github.com/hl7-be/core-clinical/issues/139 : availability of logical model & FHIR IG in patient-dossier repo?

lower priorities
* BeEncounter: review of issues after business documentation by RIZIV/INAMI (Vincent Jeunen) on 15 July, here available https://github.com/hl7-be/core-clinical/issues/146- presentation of logical model & FHIR IG
* Resolution of new issues in patient-dossier and in core-clinical
* Status on Allergy: https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG - to plan as from mid August
