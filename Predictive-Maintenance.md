## General maintenance

When a well is in usage, it breaks and needs maintenance.
At the beginning, the app provides a maintenance plan for each type of well. The upcoming maintenances can be seen in the issue history, the responsible technicians get appointments for each maintenance. If a well needs maintenance besides the normal plan, users and admins can report issues for wells inside the app.

## Collecting data to get a predictive maintenance

After the app has launched these normal maintenance plans will help to collect data about the issues of each well types and more. The collected data are used as input for a machine learning model. The longer the app is in usage, the more data it collects and the better the model can predict maintenances. When the prediction reaches a specific degree of correctness it can replace the normal maintenance plans.

## The data collected are:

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