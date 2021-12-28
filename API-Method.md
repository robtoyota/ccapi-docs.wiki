An API Method is any method in an [[Entity]] class, that is intended to be outputted from the API. The method is decorated with `APIField.api_method()`, and the decorator function accepts parameters with instructions for how to output the function. Often API Methods are used to filter a relationship, or perform a calculation.

The purpose of decorating API Methods, is so that the [[API Output]] has meta instructions for outputting the values, and so that an [[output_map]] can be applied to any entities being returned from the method.

# Input parameters
By default, the api_method decorator will *optionally* pass kwargs named [[Output Map|output_map]], execute_method, and return_query, into the method, if the kwargs exist in the method signature. These kwargs can give hints to the method about the expected output, if necessary.

Any other kwargs that the method needs are also accepted. Treat this like a normal function.

# Output values
If the method returns a Query result, then return the Query rather than the result, and allow the `api_method()` decorator to execute the query. This is what the `execute_method` parameter is for. It defaults to outputting `all`, but could also do `first` or `one`.

If the output of the function is an entity, or list of entities, (for example when entities have already been prefetched, and a new query is not necessary) then simply return the entities, not the [[API Output]] of the entities.