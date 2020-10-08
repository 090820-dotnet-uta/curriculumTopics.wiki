# Project 2
## September 8, 2020 Arlington .NET / Mark Moore

# Angular single-page application

## ASP.NET Core REST service
* client-side validation
* error handling on requests to APIs
* deployed to Azure App Service
* follow standard HTTP uniform interface (except hypermedia).
* architecture with separation of concerns between domain/business logic, data access, and API; repository pattern
* deployed to Azure App Service
* server-side validation
* support filtering or pagination on at least one resource
* logging
* (+5)implement hypermedia, or, implement an API Description Language, e.g. using Swashbuckle
* (optional: implement a custom filter, health check, or middleware, e.g. exception-handling middleware)

## Entity Framework Core
* DB should be on the cloud
* all DB/network access should be async

## Azure Pipelines
* CI pipelines
* * Unit tests
* * SonarCloud
* * * Code coverage at least 50% for API, at least 50% for Angular app
* * * Reliability/Security/Maintainability scored at least B
* (optional: deploy in release definition or separate job instead of in build job, and use health checks)
* must have some calls to an external API, or integration with some other service
* (+5)authentication and authorization with Auth0 or Okta

## Scrum processes
* * Project board to track user stories across team.
* * Daily Team Standup

## Design proposal includes:
* MVP (minimum viable product)
* potential stretch goals, extra features
* the data model (how many tables, relationship complexity) must be at least as complicated as p1.
* basic user interaction model
* user stories (what inputs/interactions can the user make) 
* must be at least as complex as project 1.
