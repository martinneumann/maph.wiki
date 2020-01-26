# Businessplan

The Well\<is\>Well project supports the self-administration of water projects in countries with difficult access to clean drinking water. It is a well management system that allows the maintenance of wells to be organised in a self-managed way.

The application will be an open source application so that a community can be created where everyone can develop the application further.

The goal is to strengthen a self-managed and continuous supply of drinking water in developing countries, so that access to clean drinking water can be taken for granted.

Vision Statement
For people without access to clean drinking water via wells, we offer a transparent well management system to enable the public maintenance of drinking water wells to be self-managed. A special feature is the establishment of a worldwide network for self-help.
We are stackoverflow for wells.

# Founder

The application was initiated as part of a study project. The first prototype was created from it, which is being further developed by two developers from this project as a gGmbH and brought to UNICEF. The developers are students in the master program Applied Computer Science. They bring along knowledge in programming as well as from the economy.

# Legal Form

Since the company is not profit-oriented, the legal form
"gemeinnützige GmbH" (gGmbH) was elected. That brings focusing advantages:

* Limited liability
* Tax advantages
* Minimum capital contribution of EUR 25 000

# Product

UNICEF has appointed so-called well committees on site for the self-managed maintenance of the wells. These committees are formed by the villagers and have the task of maintaining the wells. The committees are an important element in ensuring a constant supply of drinking water, as there must be responsible persons and technicians on site to maintain the wells. If there are no responsible persons in a village with wells, it was found that the wells decay very quickly after construction and access to drinking water is no longer possible. The special thing about this project is that the management of the wells is made transparent.

Every villager can find wells with the help of the application and report errors immediately. The technician is informed and can locate the well and correct the fault on site with the help of instructions. If parts need to be ordered, they can be ordered immediately from the warehouse or from the well builder via the application. The NGO's see the condition of the wells and can collect donations for defective wells if reinvestment in components is necessary.
Donors can also channel their donations directly into projects or components. A special feature of the application is that it creates a transparent network of people responsible for the continuous supply of drinking water and guarantees constant access to clean drinking water in the villages.

Ethiopia was initially chosen as the region because UNICEF water projects were implemented there. 
Unicef provides an overview of which regions have access to water by region.
On the basis of this [overview](https://data.unicef.org/resources/progress-drinking-water-sanitation-hygiene-2019/), a selection of the regions in which the app is to be distributed can be selected. The regions that have already implemented a certain amount of access to the water are interesting.

According to Unicef, the following regions have safely access to water (2017):
- Ethiopia 11%  
- Uganda 7%
- Nigeria 20%
(In per cent of the population)

After our reasearch I guess we have to choose the region by selecting a NGO.
One project from Unicef is located in Ethiopia, it is called the Water, Sanitation & Hygiene [(WASH)](https://www.unicef.org/ethiopia/water-sanitation-and-hygiene-wash) Country Programme.

One important point is to expande and maintenance the water system. This means all wells, boreholes and sanitary facilities should function reliably in the long term. UNICEF therefore trains water committees within the communities, which also regularly check the quality of the water. [see here for further information](https://www.unicef.de/informieren/projekte/afrika-2244/aethiopien-19270/wasserversorgung/9876)

Our application addresses the members of the water committees. Due to this fact we should choose a NGO which suport this concept.

The application was developed with the help of user stories. The state of development can be tracked through the implementation of the user stories. The status is logged over 
[User Stories Overview](https://github.com/martinneumann/maph/wiki/user-stories-overview).

For a realistic application, tests in the villages and contact to the water committees are needed. Together with the water committees, the application should receive support such as videos or picture galleries for repair solutions.

An accounting system can be implemented in perspective. The wells could be maintained with the income. In addition, the donation of a contribution promotes the acceptance and appreciation of the wells.

The prediction of the repair of well parts is possible with the help of AI.

When a well is in usage, it breaks and needs maintenance.
At the beginning, the app provides a maintenance plan for each type of well. The upcoming maintenances can be seen in the issue history, the responsible technicians get appointments for each maintenance. If a well needs maintenance besides the normal plan, users and admins can report issues for wells inside the app.

After the app has launched these normal maintenance plans will help to collect data about the issues of each well types and more. The collected data are used as input for a machine learning model. The longer the app is in usage, the more data it collects and the better the model can predict maintenances. When the prediction reaches a specific degree of correctness it can replace the normal maintenance plans.

The data collected are:

* construction year
The older the well the more often it needs maintenance.
* well type
Each well type has different issues that tend to appear more often.
* payment type
Wells without payment tend to be broken more often than wells with payment (Maybe because maintenance needs payment).
* gps position & height
According to the position of the well, additional information (region / population / weather ) can be gathered. Depending on the population, the amount of usage can be predicted, when a well is used more often, it needs an earlier maintenance. The weather in the region also has to be taken into account (groundwater percolates beause of dry phases or bad weather can damage the well).
* (water quality)

[Source](https://medium.com/brdata/data-science-applied-to-predictive-maintenance-water-pumps-in-tanzania-a9aed503edcf)

# Customers

The customers are donation projects for well construction in developing countries, the government in developing countries and non-governmental organization NGOs, especially UNICEF.

A distribution and testing of the application will initially take place through UNICEF and through people who accompany projects in Ethiopia within the framework of a voluntary social year.

# Competitive Analysis

The application has no comparable competitor.

# Channel

NGOs that build wells in developing countries and promote self-reliant maintenance are the main addressees for the distribution of the  Well\<is\>Well application. Feedback is obtained directly on site, first from the water committees and later from the villagers.

# Marketing

One marketing strategy could be cooperation with water companies like St. Leonhards [5]. They sell living water in organic shops. In order to draw attention to the necessity that access to clean water cannot be taken for granted, donations could be made for each purchase of a bottle.

Most NGO's projects for construction and maintenance fountains intends that local population shall pay the costs. Several concepts based on vision that the costs for maintenance are compensated by the profits from the sale of drinking water [6].

# Financing

The financing is shown in detail in the Financing table. All costs incurred are listed there. The  Well\<is\>Well company does not have any calculations of turnover and profits, as the company is a non-profit enterprise. The goal is to provide a constant access to clean water in developing countries. The company is financed by support programs and donations, which are collected by donation projects or development policy organs of the United Nations such as UNICEF. Living costs, liquidity and investments are considered.

The cost of living is estimated at 1629.00 euros per month and employee. The data is based on the structure of private household consumption expenditure according to the 2017 household type of the Federal Statistical Office. [4] This includes private consumption expenditure such as food, beverages and tobacco, clothing and shoes, housing, energy, housing maintenance, health, etc.
To calculate wage costs, insurance and taxes are added to the cost of living. This results in a total gross salary of 2770.77 euros per month. Unforeseen events such as illness are covered by the daily sickness benefit insurance.

To determine liquidity, the personnel costs for two employees, rental costs and incidental expenses for a 30 square meter office in Berlin are considered. The maintenance of the office and bookkeeping is also covered by the developers.

Investment costs include the office equipment and hardware and software.

In total, the investment of the office in the first year will cost more than 11000 Euros. Added to this are the total monthly costs of 77576.40 Euros plus the costs of founding the office, which results in a capital requirement of 114876.40 Euros in the first year.

# Risk Analysis

There are risks in the establishment of the application in the villages. The water committees must see the application as a support for their work. Furthermore, the creation of a network is only possible if everyone participates. NGOs, well constructors, water committee members, donors and villagers must see an added value in the use of the application. To this end, it is planned that development workers accompany the well committees on site. The development of the application in detail is to be arranged together with the well committees, so that the identification of the application by the co-determination is given.

In the first few years, the costs could pose a risk. If NGOs have no donations left for application, the application will not be financeable. Then own funds can be applied for. In this way  Well\<is\>Well could support UNICEF as an independent company.


# Sources

1. [Living costs](https://www.destatis.de/DE/Themen/Gesellschaft-Umwelt/Einkommen-Konsum-Lebensbedingungen/Konsumausgaben-Lebenshaltungskosten/Tabellen/privater-konsum-haushaltstyp-lwr.html?view=main)
2. [Netto-Brutto-Calculator](https://www.rechner.pro/netto-brutto-rechner/)
3. [Insurances](https://www.cosmosdirekt.de/lebenssituation/selbststaendigkeit/)
4. [Legal Form](https://www.fuer-gruender.de/wissen/existenzgruendung-planen/recht-und-steuern/rechtsform/ggmbh/)
5. [St.Leonhards](https://www.st-leonhards-quellen.de/)
6. [municipal cooperation](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=2ahUKEwjpneiI6-HlAhWS6aQKHcY9BJIQFjAAegQIBBAC&url=https%3A%2F%2Fskew.engagement-global.de%2Fpublikationen-archiv.html%3Ffile%3Dfiles%2F2_Mediathek%2FMediathek_Microsites%2FSKEW%2FPublikationen%2FPublikationen_Archiv%2FSchriftenreihe_Material%2Fskew_material_nr40_kommunale_dreieckspartnerschaften_modellprojekt.pdf&usg=AOvVaw2dTMHEBAB5aft4f3Cx2GXt)