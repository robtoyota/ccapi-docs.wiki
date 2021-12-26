The `output_map` is a dict that is passed to the [[api_output()|API Output]] Entity method, to specify which [[APIFields|API Field]]/[[APIMethods|API Method]] the method should return. It also allows for parameters to be passed to APIMethods for execution.

# Example
Demonstration of how to pass instructions through the `output_map`. This Item entity can return its own values, as well as the Options associated with it. Item has a method to return the Options, filtered to only return free Options (no additional cost).

This output_map will request only the Item name, and its free Options.

*Note: In the actual project, the OptionValues are where the additional costs are stored, not Option.*

### Entity Class

```
class Item(Entity):
  name = Column()
  description = Column()
  q_options = relationship("Option", lazy="dynamic")
  
  api_fields = {
    'name': APIField(),
    'description': APIField(),
    'options': APIField()
  }

  # Return the Options for this Item
  def options(self, free_options: bool = None):
    # Determine if this function should only return Options with no cost
    if free_options is True:
      # Apply a filter to the `self.options` query, to check the additional_price value
      query = self.q_options\
        .filter(
          text("option.additional_price=:val")\
          .options({'val': True})
        )
    else:
      query = self.q_options
    return query

class Option(Entity):
  name = Column()
  additional_price = Column()

  api_fields = {
    'name': APIField(),
    'additional_price': APIField(),
  }
```

### Call the api_output of the class
Only return the Item's name, and its associated *free* options. Since the Options are free, there's no need to return the additional_cost.

```
# Retrieve the Item
item = Item()  # Pretend the Item is populated

# Output using output_map
item.api_output(
  output_map={
    'name': True,
    'description': False,
    'options': {
      'params': {
        'free_options': True,
      },
      'name': True,
      'additional_cost': False,
    }
  }
)
```