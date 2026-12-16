20261216 9AM HL7 Belgium WG Medication                             
### Attendees
-	Annemieke Vergauwe 
-	Anne Nerenhausen
-	Brecht Van Vooren
-	Dominiek Leclercq 
-	Dries Vanstappen 
-	Emmanuelle Karagianis
-	Hendrik Janssen 
-	Jan Lenie
-	Jens Penny
-	Jordi Van Pottelbergh
-	José Costa Teixeira
-	Karlien Erauw
-	Karl Noben
-	Morgane de Coen
-	Roel Barelds
-	Ruben Walraevens 
-	Veerle Michiels
-	Werner De Mulder

### Excused
-	Bart Rondou
-	Etienne Cantineau 
-	Hans De Keersmaecker
-	Jasper Matheussen
-	Jean-Michel Polfliet
-	Koen Brouwers 
-	Lakhdar Mouzaoui 
-	Laurent Brancart
-	Maxime Caucheteur 
-	Marcelo Romero 
-	Maxime Daive
-	Philippe Baise
-	Stephane Bouillon
-	Thomas Van Langendonck
-	Tom Andries
-	Yurrit Avonds

### Minutes
- Discussing issue https://github.com/hl7-be/medication/issues/366:
     - we can agree to add MedicationType as extension to the medication prescription
     - the codesystem will indicate whether the medication.code is used (AMPM, VMPgroup, CTIextended, CNK...)
     - business documentation will have to be updated

- Discussing https://github.com/hl7-be/medication/issues/360: http has to be modified to https, medicationline will be modified into medicationline-id, it can be closed afterwards

- Discussing https://github.com/hl7-be/terminology/issues/65: awaiting for feedback from SAM, meeting on 14 Dec

- Discussing https://github.com/hl7-be/medication/issues/349, artifactDate and artifactVersion are no longer allowed on all resources. We need a Belgian extension. Proposal:
     - artifact-version (1..1) is replaced by a Belgian extension BeExtBusinessVersion (string, context MedicationStatement), same cardinality and meaning: the business version, as opposed to the technical version in meta.versionId.
     - artifact-date (0..1) is removed: its meaning, the business-relevant recorded date, is the mandatory recordedDate already in the profile; the logical model already notes the redundancy.
WG agrees on a Belgian extension on artifact-version and to remove artifact-date - it will be published within medication within a core canonical to move              afterwards to move it to core

- https://github.com/hl7-be/medication/issues/345 on identifier

- Discussing https://github.com/hl7-be/medication/issues/369 : clarification provided & closing issue


### Next meeting date: Tuesday 5 January 11AM - moving to biweekly meetings 

### Agenda next meeting
- update on meeting with SAM & VIDIS identifier
- resolution of open issues: closing & updating 
- update on VMP group instead of CTI-extended 
- updates on business rules by VIDIS team linked to issues 335, 336, 327

