# [Common] Technology Stack
## DevOps will be used to manage all development resources including
1. Code repository
1. CI/CD pipelines
1. Backlog management
1. Scrum boards

## Azure
Azure Cloud resources will be used to host the solution.
- Azure Web Application Service to host web and API applications
- Azure SQL Server Database
----
# [Front-end] Technology Stack
The front-end web application will be a ReactJS + TypeScript Single Page Application (SPA).  The SPA will be deployed in an Azure Application Service.

- __ReactJS + TypeScript__
To build web components
- __DevExtreme DataGrid__
Third party [DataGrid](https://js.devexpress.com/Overview/DataGrid/)
- __webpack__
To compile all resources into a final bundle for deployment.
- __Unit testing__
[Jest](https://jestjs.io/docs/en/tutorial-react)
[Enzyme](https://enzymejs.github.io/enzyme/)
- __Mocking__
[Jest](https://jestjs.io/docs/en/tutorial-react)
----
# [Back-end] Technology Stack
The back-end API will be a .NET Core application providing RESTful endpoints to be called by the SPA.  The application will use the Entity Framework's code first approach for managing all domain objects that will be stored in an Azure SQL database.  The back-end application will be deployed to an Azure Application Service.

- __.NET Core__
To create RESTful endpoints to be access by the SPA
- __Entity Framework__
To manage persistent domain objects
- __SQL Server__
To store all application data
- __Unit testing__
MSTest
- __Mocking__
TBC
- __Swagger__
Used to document API
Used by front-end developers for integration
Used to configure Azure API Management