Market analytics backend will have the next structure:

Project/Repository
> Modules:
> * App - Business logic
> * Security - Secure login and resquests
> * Core - Objects and DTO's
> * Batch - Schesuled process to request assets price data
> * Repository - Database and external services requests
> * Mock - External services Mocks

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