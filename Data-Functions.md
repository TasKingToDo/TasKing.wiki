Here are some various functions we will use to assist in queries and other important calls to and from the database for the application.\
*Functions are subject to change as development work progresses*

### Get Function
- get_field_value(collection_name, doc_id, field_name): returns the value(s) of a field when supplied with the collection name, document ID, and field. 

### Set Function
- update_field(collection_name, doc_id, field_name, new_value): Changes the firestore database value when given the collection name, document ID, field, and the value to change. Will return an error if data types do not match what is allowed for that field on the database.

* data functions have been consolidated into two umbrella functions rather than one for each field.* 