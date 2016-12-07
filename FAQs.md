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

# How do I install this app?

