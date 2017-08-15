+ For day period, Piwik calculate visits and unique visitor as normal with Log Aggregator.
+ For other period, like Range, as Setting won't allow calculation for Unique Visitor, Piwik will just calcualte Visit and sum up all the subperiods' number.

+ For cBimax, visit and visit length for day can't be calculated as such. 
=> So these metrics must be queried with LogAggregator and update to the DataTable.