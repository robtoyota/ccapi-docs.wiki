Entity relationships are the simple idea that database entities can have **relationships** to other entities in the database, such as `Item` being related to `Option`, and that you can access the related entities via a property of the entity, like `Item.options`.

# Example
This is a simple set of classes, to store an Item (eg "Pizza"), its Options (eg "Sauce", "Crust", "Toppings"), and each of the Option's OptionValues (eg for toppings: "Pineapple", "Anchovies", "Black Olives").

```python
class Item():
	__tablename__ = "item"  # Give the database table a name

	# Columns
	id = Column(Integer)
	item_name = Column(String)

	# Relationships
	options = relationship(
		"Option", 
		lazy="dynamic",  # Return this option as a Query object, not a list of Entities
		order_by="option_name"
	)
	
class Option():
	__tablename__ = "option"

	# Columns
	id = Column(Integer)
	item_id = Column(Integer, ForeignKey("item.id"))
	option_name = Column(String)

	# Relationships
	option_values = relationship(  # Define the "child" option values
		"OptionValue",
		lazy="joined",  # Pull this relationship from the database by default
		primaryjoin="OptionValue.option_id==Option.id"  # Specify the join condition, because no FK on OptionValue
	)
	parent_item = relationship(  # back-reference the "parent" item
		"Item",
		lazy="lazy",  # Don't pull this relationship from the database by default
		uselist=False,  # Return's a single entity, one-to-one, not a list
	)

class OptionValue():
	__tablename__ = "option_value"

	# Columns
	id = Column(Integer)
	option_id = Column(Integer)  # ForeignKey would normally be specified, but this is an example for primaryjoin use

	# No relationships, this is just a simple entity
```

# Defining a relationship
A relationship is defined with the SQLAlchemy `relationship()` function. The first argument is a **string** with the name of the related class, followed by kwargs for the options of the relationship, some of which are described in sections below. The class name must be a string, rather than the actual imported class, to avoid circular imports.

The simplest way of instructing SQLAlchemy how to identify which database rows are related to the parent entity, is to define a `ForeignKey` when defining a Column. However, for advanced cases where a ForeignKey is not applicable to a relationship, the `primaryjoin` parameter of the `relationship()` function allows you to hard code the relationship instructions.

# Relationship options
When defining the `relationship()`, you can pass optional kwargs for different options. This is a list of a few of the common options used in the project:

- `uselist: bool`: By default the relationship property will return a list of related entities, unless this is set to False.
In the example code, `Item.options` will return a list of `Options`, but `Option.item` will return only a single Item. If the relationship for `Option.item` did have `uselist=True`, then accessing the Option's Item would need to be done via `Option.item[0]`.

- `order_by: str`: Specify the class name and property to order by use when returning the relationships. For example you could order by a column for the name, or a date, or a sort_order. The value must be a string, to avoid circular references. You can specify multiple columns to order by, using the list format (in a string): `options = relationship("Option", order_by="[Option.option_name, Option.id]")`.

- `lazy: str = "lazy"`: Set the default loading method (see the Loading Methods section).

- `primaryjoin: str`: Use a string to specify the logic to identify the related entity rows. Typically this is not needed if there is a basic `ForeignKey` specified. However, this can be used for more advanced relationships, or for relationships with multiple ForeignKeys to the same table, or to get around some joining error messages thrown by SQLAlchemy.

- `secondary: str` and `secondaryjoin: str`: Sometimes a relationship has an **association table** as a secondary table. For example we have a `User` and an `Event` entity, but we can't relate them directly, so we use `Invite` as a `secondary` association table to connect them. The `secondaryjoin` and `primaryjoin` kwargs can be used as expected, if the association table does not have ForeignKeys defined.

# Loading Methods
SQLAlchemy can populate an entity's relationship properties with the values from the database using a few different methods. These are the primary methods we use in this project, but SQLAlchemy does have additional methods available.

For more information, see the section on Why Loading Methods and Strategies Are Important.

- **Lazy**: The entity will only populate its relationship property from the database when the property is first accessed. It does not pre-load data from the initial query for the entity.

- **Eager (Joined)**: The relationship will be loaded from the database as part of the initial query for the entity. It pulls all of the relationship data at once. 

- **Dynamic**: The relationship will return a Query object, rather than a query result of populated entities. This allows you to build on the query to add filters, etc, and then executed separately. 
  
  The variable names for dynamic relationships are prefixed with `q_`. 

  This is a sub-type of Lazy loading, because this Query object can only be accessed and executed after the initial query for the entity has populated the entity.

# Why Loading Methods and Strategies Are Important
When SQLAlchemy queries the database to populate an entity, it retrieves the entity's Column values automatically; but when it comes to populating the relationships, there are a few different ways that SQLAlchemy can use to get the data. Picking the appropriate method is very important to performance.

The default way that SQLAlchemy populates an entity is the **Lazy** method (described in the Loading Methods section). This means that it will emit a database query to populate the relationship on demand, which can quickly degrade performance. For example looping through all of an Item's Options to access their option_values, like this: `[o.option_values for o in Item.options]`, would emit one query to get the options, but then also each individual Option would emit a query to get its OptionValues, so the number of queries just increased for every single Option.

The alternative is to change the relationship's default method to the **Eager** method (described in the Loading Methods section). That way all of the relationship data can be returned as part of the original query for the entity. The downside is that the relationship data will always be returned from the database, which can degrade performance. If all you need is `Item.item_name`, then it is a waste to make the database find and return all the data for `Item.options` to take up space in memory.

You can define the default loading strategy when defining the `relationship()` with the `lazy` option parameter. The default is `lazy`, so you only need to set the value if Lazy is not appropriate. 

A Query can directly override the relationship's default loading strategy using `options()`. So if you are writing a Query, and know that the entity will (or will not) need a relationship loaded, you can optimize the query by overriding the defaults.

*SQLAlchemy has additional information and loading strategies in their [Loading Relationships](https://docs.sqlalchemy.org/en/14/orm/loading_relationships.html) article.*

# Naming Conventions
- Variable names should be the name of the entity class, and either singular or plural, based on whether it is a `*-to-one` relationship or a `*-to-many` relationship (see the Relationship Types section). For example the property name for `Option` to access its list of `OptionValue`, was named `option_values` (plural).

- When naming ForeignKey columns, try to give them the name of the table, with an `_id` suffix. For example Option's FK to Item was named `item_id`. 

	- You can add a descriptive prefix to the table name, if it makes sense, such as `favorite_item_id`.
	- You will need to add a prefix if there are are two ForeignKey columns referencing the same table. For example a table containing the best and worst item, could have the two columns be named `best_item_id` and `worst_item_id`.

- Variable names for Dynamically loaded relationships (ie: they contain a Query, not entities) should be prefixed with `q_`.

# Relationship types and terms
There are a few common terms used to describe how a relationship is intended to work. These terms do not change the way that a relationship is defined or how it functions (other than the `uselist` option), but they help conceptualize how to use related entities in your code. The examples below refer to the example code at the top of this article.

### Directional
- **One way / Two way**: A relationship between two entities can either be defined in just one of the entities, or in both entities. The relationship between Option and OptionValue is a one way relationship (`Option.option_values`), but Item and Option is a two way relationship, because both `Item.options` and `Option.parent_item` are defined.

### Relationship Types
When thinking of a relationship between two entities, it helps to think of them as "sides". For example in the `Item`<->`Option` relationship, there is an Item side and Option side. Relationship types explain whether one side of the relationship can have multiple related database rows, or only one related row.

Because there are two sides, there are two points of view, so it's important to indicate which side you're referring to when talking about relationship types, and also that the relationship types are mirrored depending on your point of view. For example you could say either than Item has a one-to-many relationship to Option, or that Option has a many-to-one relationship to Item.

- **One-to-Many**: This means that one side of the relationship will entities. Most relationships you see will be this type. For example, the **one** `Item.options` relationship can return **many** options.

- **Many-to-One**: This is the same as One-to-Many, just mirrored from the other side of the relationship. For example in the case of `Options.parent_item` there can be **many** Options that have the same **one** Item in their parent_item. **Note:** Because this is a `...-to-one`, the `relationship()` should have `uselist=False`.

- **Many-to-Many**: This means that both sides of the relationship could have multiple related rows. For example `User` and `Event` is a many-to-many relationship: one user can attend many events, and one event can have many users attend, so both sides of the relationship return many rows.

- **One-to-One**: This means that when the "parent" entity relates to the "child" entity, it only returns one database row. For example, there is a relationship between `User` and `Contact`, which is one-to-one. A User can only have one related Contact, and that Contact can only be for one User. **Note:** Because this is a `...-to-one`, the `relationship()` should have `uselist=False`.
