20261208 11AM HL7 Belgium WG Medication
### Attendees
-	Annemieke Vergauwe 
-	Anne Nerenhausen
-	Dominiek Leclercq 
-	Dries Vanstappen 
-	Etienne Cantineau 
-	Hans De Keersmaecker
-	Hendrik Janssen 
-	Jan Lenie
-	Jordi Van Pottelbergh
-	José Costa Teixeira
-	Karlien Erauw
-	Karl Noben
-	Koen Brouwers 
-	Lakhdar Mouzaoui 
-	Maxime Caucheteur
-	Laurent Brancart
-	Roel Barelds
-	Ruben Walraevens 
-	Veerle Michiels

### Excused
-	Bart Rondou
-	Brecht Van Vooren 
-	Emmanuelle Karagianis
-	Jasper Matheussen
-	Jean-Michel Polfliet
-	Jens Penny
-	Loic Carlier
-	Marcelo Romero 
-	Maxime Daive
-	Philippe Baise
-	Stephane Bouillon
-	Thomas Van Langendonck
-	Tom Andries
-	Werner De Mulder
-	Yurrit Avonds

### Minutes
- Discussing https://github.com/hl7-be/medication/issues/332 on the UCUM codesystem and valueset https://hl7.org/fhir/R4/valueset-ucum-units.html - does Belgium wants to create a valueset to restrain the options for the user ? There seems no need for a separate valueset, UCUM list will be used - issue can be closed

- Discussing https://github.com/hl7-be/medication/issues/360: http has to be modified to https, medicationline will be modified into medicationline-id, it can be closed afterwards

- Discussing https://github.com/hl7-be/terminology/issues/65: awaiting for feedback from SAM, meeting on 14 Dec

- Discussing https://github.com/hl7-be/medication/issues/349, artifactDate and artifactVersion are no longer allowed on all resources. We need a Belgian extension. Proposal:
     - artifact-version (1..1) is replaced by a Belgian extension BeExtBusinessVersion (string, context MedicationStatement), same cardinality and meaning: the business version, as opposed to the technical version in meta.versionId.
     - artifact-date (0..1) is removed: its meaning, the business-relevant recorded date, is the mandatory recordedDate already in the profile; the logical model already notes the redundancy.
WG agrees on a Belgian extension on artifact-version and to remove artifact-date - it will be published within medication within a core canonical to move              afterwards to move it to core

- https://github.com/hl7-be/medication/issues/345 on identifier

------
- Discussing https://github.com/hl7-be/medication/issues/366



- Discussing https://github.com/hl7-be/medication/issues/377 that was here https://github.com/vidis-riziv-inami/VIDIS-TG1-Be.MedicationLine-Be.MedicationRequest/issues/12



 

- Discussing issue https://github.com/hl7-be/medication/issues/346

### Next meeting date: Tuesday 15/22 December 11AM - moving to biweekly meetings 

### Agenda next meeting
- update on issue 332
- resolution of open issues: closing & updating 
- update on VMP group instead of CTI-extended 
- updates on business rules by VIDIS team linked to issues 335, 336, 327

