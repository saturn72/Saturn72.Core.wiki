The solution contains the following main sections:

1. **Core libraries** - those libraries responsible to deliver the generic functionality any application requires. 
 * Saturn72.Core - Contains the main core types and is not biased to any application type (console, service, web etc.)
 * Saturn72.Core.Service - Default definition and implementation (interfaces + concretes) of services that perform generic application tasks (user management, logging, event handling etc.) each of which can be easily extended or replaced by your own implementation.
 * Saturn72.Core.Web - The web and webapi connection to saturn72.Core framework
 * Saturn72.Core.Data - all data management related objects and tasks
2. **Common libraries** - The libraries where you place your application logic and contain as runtime entry point for your application. You should develop your application in this folder.
 * Saturn72.App.Common - The default behavior for application loading and management.
3. **SampleApp** - simple basic application delivered with the code demonstrating how to use the framework.
4. **Modules** - application modules. Modules are framework extensions or implementation that are mandatory for application execution see [Modules](Modules) for more details
5. **Plugins** - modules extends your application functionality, but do not block it from running if missing or misconfiged. for more details see [Plugins](Plugins)
6. **_git_submodules** - git submodules used to develop the application. We use sub modules to develop our code base in parralle, and the submodules should be translated to nuget packages after stabilized.
7. **libs** - this folder contains 3rd. party resources that cannot must be placed in the solution. There is predefined _.gitignore_ exclusion rule for the content of this library
