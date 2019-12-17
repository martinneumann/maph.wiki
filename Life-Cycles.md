**LifeCycleWell**
1) Create/Update Well (Technician, Business, (Any with application form))
	--> **ID**
	--> Name
	--> Image
	--> StatusHistory []
		--> **ID**
		--> Status: "New well"
		--> HasWater: true
		--> Confirmed: true
		--> StatusChangeDate
	--> Location
		--> Longitude
		--> Latitude
	--> FundingInfo
		--> Organisation
		--> OpeningDate
		--> Price
	--> WellType
		--> Name
		--> Parts[]
			--> **BarCode**
			--> Name
			--> Description
		--> Particularity
		--> Depth
	--> Issues []
2.1) Add Status to History if Issue occurs (Any)
	--> **ID**
	--> Description: "Issue reported"
	--> HasWater: true/false
	--> Confirmed: false
	--> StatusChangeDate
2.2) Add Status to History if Issue is Confirmed (Technician, Business)
	--> **ID**
	--> Description: "Issue solved"
	--> HasWater: true/false
	--> Confirmed: true
	--> StatusChangeDate
2.3) Add Status to History if Issue is Solved (Technician, Business)
	--> **ID**
	--> Description: "Issue solved"
	--> HasWater: true/false
	--> Confirmed: true
	--> StatusChangeDate
3) Delete Well (Admin, (Business with application form))
	--> in API for Development


**LifeCycleIssue**
1) Create Issue in Well (Any)
	--> **ID**
	--> Description
	--> CreationDate
	--> Image
	--> Status: "Issue reported"
	--> Open: true
2) Confirmed Issue (Technician, Business)
	--> BrokenParts []
		--> **BarCode**
		--> Name
		--> Description
	--> ConfirmedBy
	--> Status: "Issue confirmed"
3) Solved Issue (Technician, Business)
	--> SolvedDate
	--> RepairedBy
	--> Bill
	--> Status: "Issue solved"
	--> Open: false
4) Delete Issue (Admin, (Business with application form))
	--> in API for Development

**RepairInstructionsLifecycle**
1) Create/ Update RepairInstructions (Business)
	--> **ID**
	--> Description
	--> PartToRepair
		--> **BarCode**
		--> Name
		--> Description
	--> Instructions []
		--> **ID**
		--> Title
		--> Description
		--> Image
2) Delete RepairInstructions (Business)