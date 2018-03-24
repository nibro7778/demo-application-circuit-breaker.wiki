## Welcome to the demo-application-circuit-breaker wiki!

This application provides you a basic understanding to implement circuit breaker with Polly nuget package. This repository contains following project and class library 

**Website:** Own MVC application to demonstrate external service call using the circuit breaker

**InternalService:** This class library makes a call to external services using the circuit breaker pattern

**Circuit Breaker:** This class library contains an implementation of circuit breaker design pattern using Polly. This class library used by internal service

**ExternalService:** External service is web API project. we will be going to call external service's web API from our MVC web application

