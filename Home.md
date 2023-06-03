# The Goal

The Project was created to allow tracking finances of both a single person and a group of people (that leave together in a dorm room, for example)

# Functionality

## Users

* Create a User Account
* Change User Account Data
* Login into an already created Account
* Create a User Account / Login into an Account via Google One Tap Auth

## Transactions

* Create a New Transaction (as both a User alone and a Group)
* Get a Page of Transactions (a partial List of All Transactions) of both a User and a Group (with filtering via Categories and Time Periods)
* Get a Total Sum of Transactions of both a User and a Group (with filtering via Categories and Time Periods)

## Groups

* Create a Group
* Change Group Data
* Join into a Group

# Documentation

To Generate documentation for the project run at the root of the project
```console
./gradlew dokkaHtmlMultiModule
```
> Documentation will be generated in the build/dokka/hmtl folder

# How to compile the project

In order to compile the project a string resource with name="google_sign_in_client_id" needs to be created. As a value paste a Google API Web application Clien ID token (the same as on the backend)

# How to connect backend to the application

In order to connect the project to backend you need to modify the SERVICE_BASE_URL variable in app/src/main/java/com/grdkrll/kfinance/Constants.kt file. As value pass URL to your backend.

> If you modified backend services paths you can change them (and the base URL of the service) in app/src/main/java/com/grdkrll/kfinance/service/impl files. BASE_URL variable is used as a base url for a service (i.e all calls are made to BASE_URL/...)