### Exceptions
When doing some write operations, you get exceptions about failure to decrement ref counter. This is extremely ambiguous when using the library, as no context exists to explain why this happens. We really need to ensure that we follow the following policy:
1) If any called function can throw, have a catch clause and the rethrow with nested, including another exception which provides information about this context.
2) If some operation is peformed only with C API directly, then throw nested with the extracted HDF5 error stack.
3) If neither of these is true, i.e. first instance of possible error and without HDF API access, then throw simple exception.

### Code documentation
As per [Strunck & White](https://en.wikipedia.org/wiki/The_Elements_of_Style), and many other sources of good advice on style, things should be concise. For doxy, I would suggest the following:

Phrases to avoid:
* "a function for ..." when describing a function. We can already see that it is a function.
* "a reference to ..." when describing a parameter. It probably has an **&** in there, so we know it's a reference.
* "for obvious reasons" or anything else with "obvious" for that matter. If something is truly obvious, there is no need to mention it at all. If something is less than obvious, claiming that it is will likely just infuriate the reader.

Things that are ok:
* passive voice is absolutely fine to use. If it sounds good, use it.