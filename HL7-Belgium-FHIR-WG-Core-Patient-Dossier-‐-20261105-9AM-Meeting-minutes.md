## 20261029 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Anne Nerenhausen 
* Arne Van Gelder
* Benny Verhamme
* Brian Thieren
* Dominiek Leclerq 
* Etienne Cantineau
* Hans De Keersmaecker
* Ivan Coppieters
* Joost Fierens
* José Costa Teixeira
* Karlien Erauw
* Kris Remory
* Loïc Carlier

* Marcelo Romero-Cors
* Marie-Alexandra Lambot
* Philippe Baise
* Roel Barelds
* Steven Van den Berghe 
* Tak Hoo Chak
* Tomas Geens
* Veerle Michiels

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
* Quinten Spillemaeckers
* Tim Bogaert
* Tom Andries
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
     * diagnosis (in Episode of Care): pre-adopt 5R element as extension or using the BE extension, WG decides to use the BE extension - is applica
     * discussing issue https://github.com/hl7-be/core-clinical/issues/173: extension has to be on condition
     * Encounter has a reference to Episode of Care, which is not so urgent to publish but it is ready for publication ; we discuss to move to publication without need to implement. Therefore we have to remove the MustSupport for EpisodeOfCare in BeEncounter. 
     * references in BeEncounter to BeEpisodeOfCare: discussing possibility to add status "experimental" which is not possible. Adding maturity would mean if we add maturity in every resource which would mean a republication of all resources, which is not an option. We will add a textual warning "as per the Belgian eHealth roadmap it is not meant to be implemented" and move to publication. 
     * BeEncounter: BeObservation has been changed to BeClinicalObservation
     * BeEncounter: reference to BeCareTeam and BeCarePlan has been changed
--> plan: publication of BeEncounter (more urgent as used in eBirth), BeEpisodeOfCare (not so urgent), BeCareTeam and BeCarePlan will go together
     * final review of BeEncounter: WG agrees 


* BeCareTeam & BeCarePlan: publication is not urgent, date will be decided later
     * When will BeGoal included in the work with BeCareTeam and BeCarePlan? This is not urgent, there is a link with Born in Belgium, for which integration for mid 2027: RIZIV will start working on BusDoc, ETA TBC
     * valueset for PractionerRole has been worked on by RIZIV-INAMI and was checked with NRC regarding Snomed CT: issue 18 on github/patient-dossier
     * BeGoal: will RIZIV-INAMI include this? it is on the roadmap but BusDoc are not ready, very similar to the int'l profile

#### Next meeting date: 5 November 9AM

#### Agenda next meeting: 
* CareTeam: update on issue https://github.com/hl7-be/patient-dossier/issues/18
* update on BeEncounter (in core-clinical): feedback on model & FHIR profile
* update on BeGoal: will RIZIV-INAMI include this ?
* update on Episode of Care (in patient-dossier): publication date ETA ?
* Resolution of new issues in patient-dossier and in core-clinical
* discuss way of working forward with the Allergy careset - https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG - to plan as from mid August
