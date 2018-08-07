We are currently in the process of changing the structure of the LiveCode stackfile that comprises the source file for the DiADeM app.

What a developer might normally think of a 'project' for piece of work that is made up of:
* source code
* code libraries
* binary assets such as images

...in LiveCode is usually contained inside a single binary file (a 'stackfile').

So the changing of structure that we are making to the DiADeM stackfile is to externalise all the code into separate text files leaving the stackfile only containing (or almost only) containing binary content. This means that the DiADeM app will now work well with version control systems such as git and github.
