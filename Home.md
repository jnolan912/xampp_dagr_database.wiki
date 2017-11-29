# Changes to the Database
## Document
* Change type of GUID to varchar
* Create a new column called ID. It should be an unsigned BIGINT with the checkbox for A_I checked

## Categories
* Mark Category_ID as primary key
* Check A_I for category_id
* set name to char with length 128 instead of text
* set name as unique