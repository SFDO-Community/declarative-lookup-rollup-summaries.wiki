# How do I optimize DLRS? I am running into Apex CPU Limits or other performance issues!

DLRS gives you many options for controlling how it runs. It can run in realtime synchronously from a DLRS Trigger, your own Trigger, or Process Builder. It can also be run asynchronously with it's [Scheduled Incremental Mode or Scheduled Full Calculate Mode](https://github.com/afawcett/declarative-lookup-rollup-summaries/wiki/What-you-need-to-know-about-Scheduling-Rollups). Additionally you can use Process Builder and a Scheduled Action with a delay such as `0 Hours from now` which will happen typically within a few minutes. 

Strongly consider whether you need DLRS to run in realtime or not.  Also consider whether you want to deploy the DLRS trigger or call the DLRS Trigger Handler from your own trigger framework. Consider calling `dlrs.RollupService.triggerHandler()` directly. 

# How do you get OR to work in the Relationship Criteria?
Make sure to wrap the query with parenthesis:

`(CRITERIA1 OR Criteria2)`

related issue [#138](https://github.com/afawcett/declarative-lookup-rollup-summaries/issues/138)

# How do I know if my scheduled Calculation Mode is working?

* Make sure your trigger is deployed and you can manually run your summary with the Calculate button 
* Make sure you see the Related List: Lookup Rollup Summary Schedule Items at the bottom of your Summary
* Go and manually edit a child record's Relationship Field or any Relationship Criteria field and save the record
* Now you should see a record listed in the Lookup Rollup Summary Schedule Items list
* Let your schedule run
* Check Recent Lookup Rollup Summary Logs
* Check Setup > Jobs > Scheduled Jobs & Apex Jobs

