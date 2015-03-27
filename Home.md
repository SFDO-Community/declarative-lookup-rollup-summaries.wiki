Welcome to the declarative-lookup-rollup-summaries wiki!

(This wiki is a work in progress)

#Installing DLRS

#Creating a New Lookup Rollup Summary

## Lookup Relationship
### Parent Object
Enter the API name of the object in salesforce.com that you want the rollup summary to be stored on
### Child Object
Enter the API name of the object that you want to query and rollup to the Parent Object
### Relationship Field
Enter the API name of the lookup field on the Child Object relating to the Parent Object

### Relationship Criteria (Optional)
If you would like to filter the Child Object records that get summarized enter the SOQL WHERE query here.

e.g. Amount > 200
### Relationship Criteria Fields


## Rollup Details
### Field to Aggregate
### Field to Order By
### Aggregate Operation
### Aggregate Result Field
### Active
### Calculation Mode
### Calculate Job Id

## Text Rollups
### Concatenate Delimiter
