**User Roles**
1. Admin --> Login
2. Business (Organisations, Well Builder Company) --> Login
3. Technician --> Login
4. Any --> no Login

**LifeCycleWell**
1. Create/Update Well (Technician, Business, (Any with application form))
	* **ID**
	* Name
	* Image
	* StatusHistory []
		* **ID**
		* Description: "New well"
		* HasWater: true
		* Confirmed: true
		* StatusChangedDate
	* Location
		* Longitude
		* Latitude
	* FundingInfo
		* Organisation
		* OpeningDate
		* Price
	* WellType
		* Name
		* Parts[]
			* **BarCode**
			* Name
			* Description
		* Particularity
		* Depth
2. Add Status to History if Issue occurs (Any)
	* **ID**
	* Description: "Issue reported"
	* HasWater: true/false
	* Confirmed: false
	* StatusChangeDate
3. Add Status to History if Issue is Confirmed (Technician, Business)
	* **ID**
	* Description: "Issue solved"
	* HasWater: true/false
	* Confirmed: true
	* StatusChangeDate
4. Add Status to History if Issue is Solved (Technician, Business)
	* **ID**
	* Description: "Issue solved"
	* HasWater: true/false
	* Confirmed: true
	* StatusChangeDate
5. Delete Well (Admin, (Business with application form))
	* in API for Development


**LifeCycleIssue**
1. Create Issue in Well (Any)
	* **ID**
        * WellID
	* Description
	* CreationDate
	* Image
	* Status: "Issue reported"
	* Open: true
2. Confirmed Issue (Technician, Business)
	* BrokenParts []
		* **BarCode**
		* Name
		* Description
	* ConfirmedBy
	* Status: "Issue confirmed"
3. Solved Issue (Technician, Business)
	* SolvedDate
	* RepairedBy
	* Bill
	* Status: "Issue solved"
	* Open: false
4. Delete Issue (Admin, (Business with application form))
	* in API for Development

**RepairInstructionsLifecycle**
1. Create/ Update RepairInstructions (Business)
	* **ID**
	* Description
	* PartToRepair
		* **BarCode**
		* Name
		* Description
	* Instructions []
		* **ID**
		* Title
		* Description
		* Image
2. Delete RepairInstructions (Business)