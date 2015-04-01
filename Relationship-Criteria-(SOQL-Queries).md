(This page is under construction)

#Date Literals
Date literals can be used but are tricky, because as time advances the trigger will not know to re-evaluate the rollup unless the child record changes.

You can read about [SOQL Date and Date Literal formats](http://www.salesforce.com/us/developer/docs/officetoolkit/Content/sforce_api_calls_soql_select_dateformats.htm).

## Examples:
* `Invoice_Date__c = LAST_N_DAYS:365`
* `Invoice_Date__c = THIS_YEAR`
* `Invoice_Date__c = THIS_QUARTER`
