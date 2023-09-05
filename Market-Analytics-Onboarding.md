# System description
Personal use application for analysing assets in world markets. The system has de ability to analize any asset, of any market, based on an statistic analysis of the price, ADX, RSI and volume historical behavior. Each asset has its own statistic analysis of manipulation charts. The application can recognize manipulation charts in real time and do projections based on the statistic analysis of the asset for determinig the most probable manipulation chart.

The system has an analytics engine to do probabilistic analysis, this draw manipulation charts and make projections on the graph.

The application has access to historical data and request each day the last candle information. This information is requesting at the end of the day and added to the historical data.

# Requirements

## Non Functional
* Mobile application
* Web application (optional)
* Expose a REST API
* Available historical data of assets
* Persist data in a database

## Functional
* User sign up
* Request of historical information

## Key components
* Mobile application
* Web application (optional)
* Authentication system

# Stack

## Banckend stack
* Java 17 (Modular Monolith project)
* Spring Boot
* MySQL 8.0
* Flyway (Database migration)
* Jdbc (Database access and query)
* Spring Batch
* Spring Security with OAuth2
* WebClient
* Swagger
* Docker and Docker Compose

> ### Testing
* Junit 5
* Jacoco
* Mockito

## Frontend stack
* HTML 5
* CSS
* JavaScript
* Vue.js

> ### Testing

## Mobile stack
* JavaFX Mobile
* Web client

> ### Testing

# Documentation
* Architecture documentation template arc42 https://arc42.org/overview
* API Rest design example https://eaminds.com/2018/03/09/disenando-productos-de-apis/
