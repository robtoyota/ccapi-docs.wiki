Entities represent how our data is stored, and how it is accessed, and how it is outputted. 

They are our primary data model classes (eg `Item`), and they define what properties an entity has (database columns), and what its relationships are to other entities. 

# Components
## Columns/Properties
An entity is a data model class, so it contains property variables. Most entities also represent a database table, so we define the class properties as SQLAlchemy `Columns`, so that SQLAlchemy can populate them with values from the table.

## Relationships
An entity can automatically populate a property variable with values from related entities by defining [[SQLAlchemy Relationships|Relationships]]. For example, `Item` has a relationship with `Option`.

## API Fields

## API Methods

# Output the Entity
The populated instance of an Entity can be converted to a `dict` for output, via the inherited [[api_output()|API Output]] method. It will loop through the `api_fields` dict, and output the values that the Entity instance contains. This method will also execute and output the response from `APIMethods`. The method parameter [[output_map: dict|Output Map]] will allow you to specify which APIFields to output, and pass params to the APIMethods.

