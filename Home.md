Welcome to the Event-Manager wiki!

**Disclaimer:** This Wiki is very much still a work in progress

**EventManager** (commonly abbreviated to _EM_) is a Dotnet Core plugin which basically introduces an event-bus layer, and useful methods to interact with the said layer. The goal of this library is that of communicating multiple applications that are using it through this event-bus. This bus is nothing more than an abstraction over normal HTTP requests, this means that there is no need for a dedicated event broker application, and also that this same bus can be used to connect an application using EM with an endpoint that is not using it.  

You can see the official documentation of the library here: <https://cecropia.github.io/Event-Manager/>