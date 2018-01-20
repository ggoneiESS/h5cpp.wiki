As per [Strunck & White](https://en.wikipedia.org/wiki/The_Elements_of_Style), and many other sources of good advice on style, things should be concise. For doxy, I would suggest the following:

Phrases to avoid:
* "a function for ...". It is obviously a function. We already know this.
* "a reference to ..." when talking about a parameter. It probably has an **&** in there, so we know it's a reference. Unless it is somehow not obvious, no need to say this.
* "for obvious reasons" or anything else about "obvious" for that matter. If it is obvious, there is no need to mention it. If it is less than obvious, claiming that it is will likely just infuriate the reader.