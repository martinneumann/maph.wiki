# User stories logbook

### Done

- [x] Users can see wells on a map
- [x] Users can search for wells in their vicinity
- [x] Users can see a list of all wells
- [x] User can create/update/delete wells
- [x] Users can report wells
- [x] Technicians can update a well's issue status: confirm issues, solve them
- [x] Mock for user roles exists

### Future features

- [ ] wells display a status history: what was repaired, when, and what was the cost
- [ ] Technicians can change the well status in a more detailed manner
- [ ] Governments can find statistics about water coverage in their area
- [ ] Part predictive maintenance is shown for all well parts
- [ ] Detailed user roles for general user (no login needed), administrator (CRUD wells etc.) and technicians (can solve well issues) exist


The following table logs the status of the user stories in detail.

Table 1: Overview status of the project

| Story-ID | User Story | Status                                     |
|----------|------------|--------------------------------------------|
|1         | Users can find wells using a map     |done|
|1.1|As an application user, I can see wells on a map as icons so I can find a well‘s location. Else I won‘t be able to find it.	|done|
|1.2|As an application user, I can enter my own location so that I can find my position in the map. Else iI won‘t be able to find my own location as fast as possible.|done|
|1.3|As an application user, I need to be able to find wells close to locations like towns or villages I enter into the application so I can find wells near to those locations.|done|		
|2         |Users can see the status and further information of a well|done|
|2.1|As a user, I want to see the status of the wells in the map with color coded icons so I can identify a well‘s status easily. Else it will be hard to find out a well‘s status.|done|
|2.2|As a user, I want to be able to report a malfunction (or anything wrong with a well) in the application so that the public is informed about the well‘s status. Else a (confirmed) report would take a long time.	|done|
|2.3|As a technician, I need to be able to change a well‘s status according to its functionality so that users can be informed about the well‘s status. Else users don't know when a well is broken or working again.	|done|
|2.4|As a user, I want to see the water‘s price of a well so I can plan my expenses. Else I might not have enough money to pay my water.	|done|
|2.5|As a user, I want to see the well‘s responsible party. Else I do not know which person to contact when I have questions about the well.	|done|
|2.6|As a user, I want to see the well‘s specification (company, …) to get information who installed the well and to see where my donations went. Else there would be less transparency in the app.	|done|	
|3         |Users can see a well's maintenance history|open|
|3.1|As a user, I want to see a well‘s history (creation, maintenance) with dates and what was done. Else the process would not be transparent. The history should also contain information about when users changed the information so I can verify the completeness and veracity of the information.	|done|
|3.2|As a technician, I need to be able to add maintenance protocols to the history. Else I won‘t be able to enter a new maintenance protocol for transparency.	|done|
|3.3|As a technician, I need to be able to enter maintenance task information, parts, responsible company, responsible committee, costs, effort, receipts, funding information so users can get informed about the project. Else the process would not be transparent.	|done|
|3.4|As a general user, I want to be able to export the information in a report sheet so I can use it as a proof of the well‘s status. Else I could not use the information in official uses.	|done|
|4         |Users can create, update or delete wells in the map|done|
|4.1|As a technician, I want to update the status of well like from construction to fine. Else users don‘t know if well is repaired.	|done|
|4.2|As NGO member or technician, I want to add a new well. Else Users don‘t know about new well.	|done|
|4.3|As a technician, I want to delete a well if damaged is to high for repairing else Users don‘t know if well can‘t used.	|done|
|4.4|As a user, I want to update status of well if local user recongize an issue. Else technician or NGO needs longer to repair this issue.	|done|
|5         |Users can order/issue maintenance tasks|in progress|
|5.1|As a technician, I want to order spart parts for repairing. Else well can‘t repair and it is not usable.	|open|
|5.2|As a NGO member, I want to order spart parts for local technician. Else technician have to wait longer to get spart parts.	|open|
|5.3        |As a user, I want to report an issue from well. Else technician knows issue later because technician checks the well in longer time intervals.|done|
|5.4         |As a technician, I can change status of maintenance task form open to progress and/or done. Users can‘t see status of progress.|done|
|5.5        |As a user, I want to see status of maintenance task. Else I don‘t know status of task.|open|
|6|Users can find out what is out of order at the well.|in progress|
|6.1|As a techincian and well user I need a tutorial how to find out what is out of order at the well. Else I am not able to repair the well.|in progress|
|6.2|As a well user I need a address where I can report what is defective. Else I cannot use the well because the technician cannot repair the well due to the fact that nobody knows what is wrong with the well.|open|
|6.3|As a well user I need a address where I can report what was defective and what I have done to get the well working. Else the technician do not know what issues the well had in the past. relates to malfunction report|open|
|6.4|As a technician I need a help function (chat) when I cannot find out with the tutorial what is wrong with the well.|open|
|7|Users can receive information about how to repair a well|done|
|7.1|As a technician I need a manual of the well, where I can find the location of the well parts and a description what kind of part it is for example a partnumber. Else I am not able to find the replacement part in the well and cannot order and replace the correct replacement part.> relates to story order defective parts.|done|
|7.2|As a technician I need a step by step description how to replace a defective well part. Else I am not able to change the defective part and get the well working.|done|
|8|Users can report well malfunction|done|
|8.1|As a user I want to report the malfunction of a well to the responsive. Else it could take some time until I can use it again.	|done|
|8.2|As a user I want to give specific information about the broken parts of the well. Else a maintenance could need longer than necessary.	|done|
|9|Users can receive data about the drinking water coverage	|open|
|10|Well financial information is available in the application|in progress|
|10.1|As a general user, I want to be able to see a well‘s financial information in a specific page of the application. Financial information includes funding, maintenance costs and who was responsible for each transaction, whether credits were granted and what the status of each credit is. Else, the process of maintaining a well would not be transparent and might cause corruption or inefficient use of community funds.|in progress|
|10.2|As a government official, I want to be able to add financial information to a well. I need to be able to add receipts, plans, credit information and contact information about benefactors as well as banks and receiving parties, such as drilling companies. Else I would not be able to track the financial state of a project.|done|
|10.3|As a member of a water committee, I want to be able to provide comprehensive information about the well for the population that includes return of investment figures that concern the price of the water and maintenance costs so that users can understand the water cost. Else well users might be confused about water costs.This can be done in a table or list of processes that took place during financiation and sales.|done|
|10.4|As a member of a water committee, I want the application to track water sales as well as earnings from each day so that users can see that funds get used for maintenance. Financial information about water sales and amount of water in the well need to coincide. Else people might lose trust in the water committee.|done|
|10.5|As a general user, I want the app to ensure that financial information provided is trustful. In case it is not, I want to be able to verify it and be able to report wrong information to an authority and export a report of all information and receipts as well as responsible people that added that information. Financial information input should have a detailed history about changes made so that I can track it and verify it. Else there would be no way for me to check on the veracity of the information.|done|

Four possible status are defined. 

- <span style="background-color:lightgrey"/>open
	- is set when the story needs to be work.
- <span style="background-color:lime"/>done
	- is set when the story is ready and merged into the master-branch
- <span style="background-color:red"/>error
	- is set when the story 
- <span style="background-color:yellow"/>in progress
	- is set when the story is in work