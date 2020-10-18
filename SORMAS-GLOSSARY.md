ENTITY: CASE

1.	Case ID:
The case identification number is unique for each case. It is system generated and should not be used in any abbreviated form. This number cannot be edited by the user.

2.	EPID Number:
A unique number to identify cases of a specific disease. It is automatically generated, but it can be edited according to the regulations/nomenclature of the local health department.

3.	Date of report:
The earliest date that the case was made known to a public health authority (e.g. hospital, local health department, clinician etc.)

4.	Date of report:
The earliest date that the case was made known to a public health authority (e.g. hospital, local health department, clinician etc.)
5.	Reporting user:
User account that registered the case in SORMAS

6.	Reporting user:
User account that registered the case in SORMAS

7.	Classifying user:
User account that classified the case from “not yet classified” to any other classification

8.	Case classification:
Classification assigned to a case

9.	Date of classification:
Date a case was classified to any other category apart from the default “Not yet classified”

10.	Investigation status:
Information on the investigation status (the activity of the public health officer): pending/done/discarded investigation

11.	Investigation date:
Start date of an investigation

12.	Disease:
Type of disease (working diagnosis) of a case

13.	Outcome of case:
Status of the case at the end of the clinical course: recovered or deceased.

14.	Case origin:
Place where a case was identified. Either port of entry (ground crossing or air port or sea port) or in-country (e.g. hospital, home, school, care home)

15.	Region:
Region in the country where a case was identified (this might not be the region of residence of the person as documented/captured under “case person”).

16.	District:
District within a region where a case was identified (this might not be the district of residence of the person as documented/captured under “case person”).

17.	Community:
Community within a region where the case was identified (this might not be the community of residence of the person as documented/captured under “case person”).

18.	Health facility:
Health facility within the community where a case was identified. Where available, select name of medical care facility from the drop-down menu

19.	Report GPS latitude/longitude/accuracy in metres:
Place where the case was reported. Using a mobile device, the fields are filled automatically or it can be entered manually with information from any GPS device

20.	Quarantine (place of quarantine):
A place (home, designated facility, etc.) where persons who were exposed to a contagious disease are kept separated from the general population under restricted movement to see if they become sick within the incubation period of the disease in question). 

21.	Name of responsible surveillance officer:
A public health officer at the district level who has been assigned the responsibility/task of following-up on a case.

22.	Name of responsible clinician:
The name of a clinician in charge of a case

23.	General comment:
Any additional information or remark related to the case.

24.	Archive:
Refers to old cases that are not necessary for the daily work (e.g. recovered cases) that have been stored away from the user interface of the system. Thus, archived cases are not loaded by default to the user interface of the system, and this is important in order not to slow down system’s processing speed. Should the user wants to see archived cases in the case directory, a click on the case directory will open a pull-down menu next to “active cases”. The may now select “archived cases” or “all cases”.

25.	Delete:
“Soft delete”. Cases are deleted from the statistics/export/view of the user but they are still maintained in the data base and tacked as “deleted”.  These cases can technically be removed. Only cases created by error should be deleted. Otherwise never delete a case!!

26.	Discard:
If you made a change and you decide not to save the changes, click discard.

27.	Save:
Clicking on this change will save any changes made



ENTITY: CASE
ITEM	ITEM DESCRIPTION
Case ID	The case identification number is unique for each case. It is system generated and should not be used in any abbreviated form. This number cannot be edited by the user.
EPID Number	A unique number to identify cases of a specific disease. It is automatically generated, but it can be edited according to the regulations/nomenclature of the local health department.
Date of report	The earliest date that the case was made known to a public health authority (e.g. hospital, local health department, clinician etc.)
Reporting user	User account that registered the case in SORMAS
Classifying user	User account that classified the case from “not yet classified” to any other classification
Case classification: 	Classification assigned to a case 
Date of classification	Date a case was classified to any other category apart from the default “Not yet classified”
Investigation status	Information on the investigation status (the activity of the public health officer): pending/done/discarded investigation
Investigation date	Start date of an investigation
Disease	 Type of disease (working diagnosis) of a case
Outcome of case 	Status of the case at the end of the clinical course: recovered or deceased.
Case origin	place where a case was identified. Either port of entry (ground crossing or air port or sea port) or in-country (e.g. hospital, home, school, care home)
Region	Region in the country where a case was identified (this might not be the region of residence of the person as documented/captured under “case person”).
District	District within a region where a case was identified (this might not be the district of residence of the person as documented/captured under “case person”).
Community	Community within a region where the case was identified (this might not be the community of residence of the person as documented/captured under “case person”).
Health facility	Health facility within the community where a case was identified. Where available, select name of medical care facility from the drop-down menu
Report GPS latitude/longitude/accuracy in m	Place where the case was reported. Using a mobile device, the fields are filled automatically or it can be entered manually with information from any GPS device
Quarantine (place of quarantine)	A place (home, designated facility, etc.) where persons who were exposed to a contagious disease are kept separated from the general population under restricted movement to see if they become sick within the incubation period of the disease in question). 
Name of responsible surveillance officer	A public health officer at the district level who has been assigned the responsibility/task of following-up on a case. 
Name of responsible clinician	The name of a clinician in charge of a case
General comment	 Any additional information or remark related to the case. 
Archive	 Refers to old cases that are not necessary for the daily work (e.g. recovered cases) that have been stored away from the user interface of the system. Thus, archived cases are not loaded by default to the user interface of the system, and this is important in order not to slow down system’s processing speed. Should the user wants to see archived cases in the case directory, a click on the case directory will open a pull-down menu next to “active cases”. The may now select “archived cases” or “all cases”. 
Delete	“Soft delete”. Cases are deleted from the statistics/export/view of the user but they are still maintained in the data base and tacked as “deleted”.  These cases can technically be removed. Only cases created by error should be deleted. Otherwise never delete a case!!
Discard	If you made a change and you decide not to save the changes, click discard. 
Save	Any change made will be saved. 

ENTITY: CASE PERSON
ITEM	ITEM DESCRIPTION
Present condition	The  condition of a person at the time she/he becomes a case: There are 3 possibilities viz. alive, dead, and buried.
Alive	Case is alive irrespective of clinical condition
Date of Death	Case has been certified clinically dead
Cause of death	What caused the death of the person: epidemic disease: COVID-19 or other epidemic disease /other causes excluding epidemic diseases [accident, other disease]. When the cause of death is in a case with established COVID-19 infection COVID-19, then this case will count among the fatalities of COVID-19. If another epidemic disease (e.g. Lassa fever) or other causes of death (road accident) are selected, the case will not count to calculate the case fatality rate (CFR). 
Buried	Status and type of burial
Responsible disease	Specify the epidemic disease that caused the death
National health number	Social security number of case-person. For countries that use social security number, the number uniquely identifies the person. Duplicate detection in SORMAS uses this number in addition to the date of birth and the name of the case-person. 
National health number	Social security number of case-person. For countries that use social security number, the number uniquely identifies the person. Duplicate detection in SORMAS uses this number in addition to the date of birth and the name of the case-person. 
Hospitalisation	The current and the previous hospitalizations 
Hospital name	The name of the hospital where the case is currently located. This information is entered when creating or editing the case data. 
Symptoms	Collection of all the symptoms presented by the case
ENTITY: CONTACT
ITEM	ITEM DESCRIPTION
Contact ID	The contact  identification number is unique for each contact. It is system generated and linked to at least one case.
Disease	Type of disease to which a contact has been exposed
Contact Classification	Depending of the status of case and contact investigations, a contact could have 3 classifications viz. confirmed contact; unconfirmed contact; and not a contact
Contact Status	The status of a contact is one of three possibilities viz. active contact (still under observation in quarantine); converted contact (contact has developed disease of interest and has been classified as a case); and dropped contact (contact freed upon completion of quarantine without developing signs and/or symptoms of disease in question or contact freed from quarantine because investigations reveal that there was no exposure.
Sex	Male or Female. It may be unknown depending on eg. source and adequacy of contact information.
Age	Age in completed years for persons 1 year and older; completed months for infants; and completed days for neonates.
District	District within a region where a contact was identified (this might not be the district of residence of the person as documented/captured under “contact person”).
City	City within a district where a contact was identified (this might not be the district of residence of the person as documented/captured under “contact person”).
Address	Address of usual residence of contact
Postal code	Postal code of usual residence of contact
Telephone number	Active telephone number by which contact can be reached during and after quarantine
Responsible contact officer	A public health officer at the district level who has been assigned the responsibility/task of following-up on a contact. 
Report Date	The earliest date that the contact was made known to a public health authority (e.g. hospital, local health department, clinician etc.)
Contact Date	The earliest known date of exposure of a contact to a case.
Contact reference date 	This refers to either contact's "report date" or "contact date" as appropriate.
Type of contact	The mode/manner of exposure of a contact to a case (ie.  source case). These include the follwing modes of exposures to the source case: direct physical contact, manipulation of clothes or other objects of source case, being in the same room or house, touching or coming into contact of body fluids of source case, in close proximity (1m) of source case.
Place of Quarantine	A place (home, designated facility, etc.) where persons who were exposed to a contagious disease are kept separated from the general population under restricted movement to see if they become sick within the incubation period of the disease in question). 
Muliple types of contact	A contact that has been exposed in more than one of the known modes/manners of exposure
Follow up status	The state of follow up of a contact. Possibilities include: under follow up (ongoing), completed, canceled, lost to follow up, no follow up.
Follow up until	The last date for which a contact needs to be followed up reference to the last known date of exposure
Active Contact	 
Converted to Case	A contact that develops the disease in question whiles under follow up is reclassified as a case (converted to case).
Dropped	A contact that has been freed upon completion of quarantine without developing signs and/or symptoms of disease in question or contact freed from quarantine because investigations reveal that there was no exposure
Number of visits	Number of visits paid to a contact in quarantine (ideally, these should be daily for the determined period of quarantine).
Pending tasks	Number of tasks that are yet to be executed by person(s) responsible.
Reporting user	The user account reporting on a contact
Source case	A case by which a contact got exposed. A contact is linked to the case ID of its source case.

ENTITY: EVENT
ITEM	ITEM DESCRIPTION
	An event can have the following status
Signal	Information/notes on COVID -19 (Informationen/Hinweise zu COVID-19)
Event	Event in relation to COVID-19 (Ereignis in Zusammenhang mit COVID-19)
Screening	Laboratory investigation for SARS-CoV-2 in a defined group of individuals (Probennahme und Untersuchung auf SARS-CoV-2  bei einer definierten Personengruppe)
Cluster	Joint occurrence of more than one case or of more cases than expected (Gemeinsames Auftreten von mehr als einem Fall bzw. Von mehr Fällen als erwartet)
Dropped	Signal/event/cluster has no relation to COVID-19  (Signal/Ereignis/Cluster nicht in Zusammenhang mit COVID-19)
General Attributes of an "event"	Date on which an event is starts
	Date on which an event ends 
	Can have participants
	Can have cases
	Can have contacts
	Participants can be converted to cases
	Contacts can be converted to cases
Specific Attributes of an event	Can have one case
	has the description of the event/incident 
	has a location
	can be converted to cluster
Special case “Household quarantine”	Management of  the quarantine in a household with more than one member 
Place	If type of place is “home/household”, then all event participants are defined as contacts to the first case in the event if the case is in household quarantine. 
Follow-up period	the follow-up time needs to be extended based on onset of the symptoms of the most recent case in the household. This should happen when an event participant is converted to a case (the second, third,  … case if event, but no the first).
Speciifiic attributes of "Screening"	Screening has participants 
	List of participants can be imported and exported
	Participants have samples and laboratory results
	There is  a location where the screening takes place
Specific attributes of a "signal"	more than one signal from different sources is possible
	from the public/police, by phone/E-mail or individual persons, social media, newsb, twitter analysis, algorithms (web crawler, mathematical models etc.)
	a signal can have a reporting person
	a signal has the description of the incident/notes/rumour/analysis results etc. 
	signal can be related to a group of cases,  to a  single case, to a reported situation
	a signal can be converted to event, or dropped if not found relevant
Specific Attributes of a "Cluster"	A cluster can have cases, contacts and participants
	A cluster has at least two cases
	Can be a nosocomial (health facility-acquired) cluster 
	Cluster can be created based on a case
	Cases can be add to an existing cluster
	Should be possible to search for existing events to prevent double entry
	Each cluster is composed of two elements
	A group of cases/contacts/participants with individual information
	Metadata on the cluster: disease, time, place, setting (Infektionsumfeld), description of situation, measures taken
	Clusters can be combined to a “regional” outbreak at state/national level.
Specific Attributes of "Dropped"	The signal/event/cluster is not COVID-19 related, therefore the file is closed.



ENTITY: SAMPLE
ITEM	ITEM DESCRIPTION
Lab Sample ID	A unique laboratory identification number for a sample of a given case. The lab sample ID is linked to the EPID Number of the associated case.
EPID NUMBER	A unique number to identify cases of a specific disease. It is automatically generated, but it can be edited according to the regulations/nomenclature of the local health department.
Associated Case	The case to whom the sample belongs/taken from.
Associated Contact	A contact resulting from the case whose sample is  under consideration
Associated event participant	A participant of an event in relation to COVID-19
Disease	A suspected disease for which a sample is taken for laboratory investigation.
District 	A district within a region where a sample of a case or contact is taken (this might not be the district of residence of the person as documented/captured under "case person" or “contact person”).
Sent/Dispatched status	The state of whether or not a taken sample has left the site/place from which it was taken; enroute  to a relevant laboratory (usually assessed as 'yes' or 'no').
Date sent	The date on which a laboratory sample leaves the site/place from which was taken 
Receive status	The state of whether or not a sent laboratory sample has been received by the responsible officer (usually assessed as 'yes' or 'no').
Receiving lab	The name of the laboratory that has received a given sample
Date received	The date on which a designated laboratory receives a given sample for laboratory investigation.
Type of sample	The specific body specimen of a case or contact that is taken (as a sample) for laboratory investigation. Eg. the types of samples for COVID-19 include: Nasal swap, throat swap, nasopharngeal swap, sputum, and blood.
Specimen condition	This is relates to quality and quantity (appropriateness) of the sample presented to  a laboratory. It is assessed as 'adequate' or 'inadequate' based on set criteria that are specific to a given  disease.
Purpose of sample	An indication/statement of whether or not a sample is intended for testing in a laboratory within a given jurisdiction (internal /in-house testing) or outside the said jurisdiction (external testings). This may be informed by the availabilty of laboratory service or the need for test validation.
Final Lab result	The outcome of testing of a laboratory sample. Possible outcomes include: positive, negative, pending, indeterminate.



