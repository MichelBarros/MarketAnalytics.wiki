Market analytics backend will have the next structure:

Project/Repository
> Modules:
> * App - Business logic
> * Scurity - Secure login and resquests
> * Core - Objects and DTO's
> * Batch - Schesuled process to request assets price data
> * Mock - Mocks
> * Repository - Database and external services requests

Unit testing structure:

> Unit test
> * Preparing data
> * Mocks and stubs
> * Business logic
> * Verifying mocks
> * Asserts