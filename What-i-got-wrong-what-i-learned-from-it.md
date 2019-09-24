# DURING MY PROCESS OF CREATING THIS APPLICATION THESE ARE MY MISTAKES. THIS IS WHAT I WOULD DO DIFFERENTLY. THIS IS WHAT I WOULD CHANGE. THIS IS WHAT I DID CHANGE.
## A series of blog post about my experience of developing this applications: my mistakes and my rectifications of those mistakes.

# Lesson 1:
### Basic Principal
If you are working on a core feature or functionality, you shouldn't expose underlying framework, libraries or other thing that might change in the future to the user of the library add a wrapper around the functionality.
Anyone who has learned DIP (Dependency Injection Principal) knows that higher level dependency shouldn't depend on lower level module, and lower level modules shouldn't depend on high level modules both should depend on abstractions. What all this jargon is saying that both modules orders of dependencies shouldn't depended on one another or know about each other's existence but rather depend on abstractions. What does any of this have to do with exposing functionality?! Well you see when you are working on set of core/framework level code you should expose only abstractions to the user, no actually implementation should be shown to the user. 

### Where did i mess up
I exposed two underlying libraries to the services:
1. **Castle Windsor**: the dependency injection framework we use internally
2. **IConfigurationBuilder**: the configuration builder provided by microsoft.net

### How would i fix it
1. Castle Windsor - Wrap the basic functionality of the DI framework so we can expose our interface that our clients or user bind to 