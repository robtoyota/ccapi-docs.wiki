Entities represent how our data is stored, and how it is accessed, and how it is outputted. 

They are our primary data model classes (eg `Item`), and they define what properties an entity has (database columns), and what its relationships are to other entities. 

- SQLAlchemy Columns
- [[SQLAlchemy Relationships|Relationships]]
  - Lazy loading
  - Joined (eagre) loading
  - Dynamic loading
- APIField
- APIMethod
- Output (done)
  - output_map

## Output the Entity
The populated instance of an Entity can be converted to a `dict` for output, via the inherited [[api_output()|API Output]] method. It will loop through the `api_fields` dict, and output the values that the Entity instance contains. This method will also execute and output the response from `APIMethods`. The method parameter [[output_map: dict|Output Map]] will allow you to specify which APIFields to output, and pass params to the APIMethods.

