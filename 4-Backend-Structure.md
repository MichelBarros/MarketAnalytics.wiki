Market analytics backend will have the next structure:

Project/Repository
> Modules:
> * App (market-analytics-app) - Business logic
> * Security (market-analytics-security) - Secure login and resquests
> * Core (market-analytics-core) - Objects and DTO's
> * Batch (market-analytics-batch) - Schesuled process to request assets price data
> * Repository (market-analytics-repository) - Database and external services requests
> * Mocks (market-analytics-mocks)  - External services Mocks

Unit testing structure:

> Unit test
> * Preparing data
> * Mocks and stubs configuration
> * Business logic execution
> * Validating mocks behaviour
> * Validating results

NOTES:
* An option to deploy the backend application is Fl0 service (https://www.fl0.com/). In its free plan this allows deploy one project and a database with 3 GB storage, the additional database of this platform could be used as a complement service.

* Another option to deploy the application is zeabur (https://zeabur.com/), this platform allows deploy one project.