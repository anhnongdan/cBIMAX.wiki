+ For day period, Piwik calculate visits and unique visitor as normal with Log Aggregator.
+ For other period, like Range, as Setting won't allow calculation for Unique Visitor, Piwik will just calcualte Visit and sum up all the subperiods' number.

+ For cBimax, visit and visit length for day can't be calculated as such. 
=> So these metrics must be queried with LogAggregator and update to the DataTable.


![screenshot from 2017-08-15 15-36-07](https://user-images.githubusercontent.com/9796214/29308335-b84335ee-81cf-11e7-933b-4fd407b73f08.png)
![screenshot from 2017-08-15 15-36-23](https://user-images.githubusercontent.com/9796214/29308334-b841eb8a-81cf-11e7-851e-6f3f7a91edd3.png)
![screenshot from 2017-08-15 15-36-43](https://user-images.githubusercontent.com/9796214/29308333-b8415940-81cf-11e7-9e9d-e89d8f469527.png)


***
For visit-base plugin, pay attention that the action is just sum of log_visit.total_action. So It's a clear dividing of the plugins that use only log_visit and the other use log_link_visit_action and log_action.
=> Only Action?

