## Galveston

For SLC, retrofit cost is given as a table with "guid" "cost" as it is without any calculation
For Galveston, cost table is given (but need to adjust for the inflation), then based on the foundation type (bsmt_typ) updated in the new galveston inventory, and the foot_sq column we can calculate the cost.

bsmt_typ 
0: not identified and can be assumed slab on grade (1ft from the ground)
1: slab on grade (1ft from the ground)
2: crawlspace (5ft from the ground)
3: Pile (10ft from the ground)

Retrofit Cost Analysis Implementation Design:

Inputs: Retrofit Strategy, Building Inventory, Retrofit Cost Table (optional)
Use "retrofit strategy" as keyword to implement different method for calculating
Output: A table with "guid", "cost" (maybe a field for total cost as well)

## SLC

* the retrofit cost for each building has pre calculate already and recorded in the input table
** not every buildings has the cost
* the output retrofit cost will only need to have two columns, 'guid' and 'retrofit_cost'
* the output should only have the rows that only exists in the retrofit strategy table
* to do this, the inner join between the input building inventory and retrofit strategy needed
* after inner join, if the cost is missing, give the 'NA' value
* the input inventory table was provided as static csv table
* retrofit strategy table is from data service
* Create a script
* there are two output files, one for csv table that has 'guid' and 'retrofit_cost' column, other is json file that has total cost