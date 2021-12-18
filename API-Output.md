`api_output()` is a method that Entity classes inherit, which generates a dict to represent the populated entity in an API response. So if a client sends a `GET` request for the entity `Item`, the response would be `Item.api_output()`. The output can be controlled with the [[output_map: dict|Output Map]] parameter.


***


## Specifying what fields can be returned
This method reads from the entity instance's `api_fields: dict` variable (if it exists), and outputs each of the `APIFields` that the dict contains.

## Allowing a class to output its fields
`api_output()` is a method inherited from the class `entities.mixins.api_output`. The `Entity` base class inherits this mixin, but any class can have its `api_fields` dict outputted, not just entities.