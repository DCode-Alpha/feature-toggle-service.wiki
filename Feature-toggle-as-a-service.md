# Introduction
 Modernisation  and invocations in cloud ops has resulted is organisation opting for microservice architecture in which loosely coupled services can be deployed and scaled independently  . Feature toggle as a service offers "feature toggle" as a service with multi tenancy support with API for creation, querying and administration of toggles.

This can be used by other applications/micros service to control the feature roll-out per tenant.

# Feature toggle properties
Feature toggle will have following properties
* ID : Unique identifier of ID
* Name : Display name of toggle
* Description : Short description of toggle
* groupName : Logical grouping of toggle
* enableOn : Default enablement date. After this date feature will be enabled for all tenants
* dependsOn : List of dependent feature . feature cannot be enabled without enabling dependent features


# Feature toggle client
Client can communicate with feature toggle service through sdk for

* Registering new toggles
* Updating properties of toggle
* Fetching status of toggle for a tenant
* Receive notification when toggle status change.

# Jira integration
Users  can configure the service to automatically pull features from Jira and create feature toggle in feature toggle service

# Reporting, administration and Monitoring API

### Monitoring
All the API will be monitored and metrics will be emitted using StatusD protocol.
### Reporting
API will be provided to fetch reports around usage of toggles per tenant.
### Administration
API will be provided for enabling, disabling, viewing of feature toggle status.

# Architecture Design

![](https://github.com/DCode-Alpha/feature-toggle-service/blob/master/Architecture-Design.jpg)
