Database is built in MySQL 8.0 version. This is based on the considered business logic to request and save historical assets data and indicators.

The database has a relational model, inside that are considered basic and advanced characteristics of business. With this model can be managed the assets historical data.

NOTES: 
* Planet sacale service could be an option to implement in order to pass to a production environment (https://planetscale.com/, https://www.youtube.com/watch?v=XEY-7tKkPik), its free plan offer 5 GB of database storage. In case to use this service in a future implementation is necessary to redesign the ER model due to it doesn't support foreing keys.

* An option to deploy the backend application is Fl0 service (https://www.fl0.com/), In its free plan this allows deploy one project and a database with 3 GB storage.