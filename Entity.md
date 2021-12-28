Entities represent how our data is stored, and how it is accessed, and how it is outputted. 

They are our primary data model classes (eg `Item`), and they define what properties an entity has (database columns), and what its relationships are to other entities. 

# Components
### Columns/Properties
An entity is a data model class, so it contains property variables. Most entities also represent a database table, so we define the class properties as SQLAlchemy `Columns`, so that SQLAlchemy can populate them with values from the table.

### Relationships
An entity can automatically populate a property variable with values from related entities by defining [[SQLAlchemy Relationships|Relationships]]. For example, `Item` has a relationship with `Option`.

### API Fields
In order to allow the API to interact with the entity (for input/output, like GET, POST, or PATCH), you must define an `api_fields` dict that lists what properties/functions can be interacted with, and what the rules are for the interactions.

The *key* of the dict is the name of the class property (eg the SQLAlchemy Column for input/output), or the name of the **API Method** (described below). The *value* of the dict is an `APIField()` instance, defined with the rules for the API interactions.

### API Methods
An [[API Method]] is any method in the class that is decorated as an `@APIField.api_method()`. Typically the function is used to return a filtered list of related entities, or to output a calculation. These API Methods can be executed by regular Python code, and are not solely used for API Output. 

If the API Method has parameters that need to be populated when using [[API Output]] to return data to the client, the [[Output Map]] can be used to pass the kwargs to the method.

# Output the Entity
The populated instance of an Entity can be converted to a `dict` for output, via the inherited [[api_output()|API Output]] method. It will loop through the `api_fields` dict, and output the values that the Entity instance contains. This method will also execute and output the response from `APIMethods`. The method parameter [[output_map: dict|Output Map]] will allow you to specify which APIFields to output, and pass params to the APIMethods.

