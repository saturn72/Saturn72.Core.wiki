The solution contains 4 main sections:

1. **Core libraries** - those libraries responsible to deliver the genric functionality any application requires. 

 * Saturn72.Core - Contains the main core types and is not biased to any application type (console, service, web etc.)
 * Saturn72.Core.Service - Default definition and imlementation (interfaces + concretes) of services that perform generic application tasks (user management, logging, event handling etc.) each of which can be easily extended or replaced by your own implementation.
 * Saturn72.Core.Web - The web and webapi connection to saturn72.Core framework
 * Saturn72.Core.Data - all data management related objects and tasks
2. **Common libraries** - The libraries where you place your applicaiton logic and contain as runtime entry point for your application
 * Saturn72.App.Common - The default behavior for application loading and management.
 * 

