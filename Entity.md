

- SQLAlchemy Columns
- SQLAlchemy Relationships
  - Lazy loading
  - Joined (eagre) loading
  - Dynamic loading
- APIField
- APIMethod
- Output (done)
  - output_map

## Output the Entity
The populated instance of an Entity can be converted to a `dict` for output, via the inherited [[api_output()|API Output]] method. It will loop through the `api_fields` dict, and output the values that the Entity instance contains. This method will also execute and output the response from `APIMethods`. The method parameter [[output_map: dict|Output Map]] will allow you to specify which APIFields to output, and pass params to the APIMethods.

