# User Stories

## Legend:

[ ] not yet implemented
[x] successfully implemented

* U = User
* A = Admin
* AU = Api User
* S = System


## User (regular)

* [ ]  #U01: As User, I would like to be able to view a map of IT businesses in Ireland
* [ ]  #U02: As User, I would like to be able to filter the map of IT business by location
* [ ]  #U03: As User, I would like to be able to filter the map of IT business by category
* [ ]  #U04: As User, I would like to be able to filter the map of IT business by NACE code
* [ ]  #U05: As User, I would like to be able to save a selected company to my favorites
* [ ]  #U06: As User, I would like to be able to delete a selected company to my favorites
* [ ]  #U07: As User, I would like to be able to view my favorite companies
* [ ]  #U08: As User, I would like to see some basic charts about the split of businesses into categories
* [ ]  #U09: As User, I would like to see some basic charts about the split of businesses into locations
* [ ]  #U10: As User, I would like to see some basic charts about the split of businesses into NACE codes


## Admin

* [ ]  #A01: As Admin, I would like to be able to add a new business to the database
* [ ]  #A02: As Admin, I would like to be able to remove a new business to the database
* [ ]  #A03: As Admin, I would like to be able to view all businesses in a table
* [ ]  #A04: As Admin, I would like to be able to filter the table of all businesses by location
* [ ]  #A05: As Admin, I would like to be able to filter the table of all businesses by category
* [ ]  #A06: As Admin, I would like to be able to filter the table of all businesses by NACE code
* [ ]  #A07: As Admin, I would like to be able to create user accounts
* [ ]  #A08: As Admin, I would like to be able to create API tokens for existing users
* [ ]  #A09: As Admin, I would like to be able to invalidate API tokens for existing users


## Api User

* [ ]  #AU01: As Api User, I would like to be able to list all companies
* [ ]  #AU02: As Api User, I would like to be able to search companies by one or more filters


## System

* [ ]  #S01: Implement basic authentication with django-allauth
* Require email verification
* [ ] # S02: Style main django-allauth templates (login, registration, forgot password, password reset, password reset done)
* [ ]  #S02: Implement celery / beat / queue to process tasks
* [ ]  #S02: Implement task to retrieve company information from the companies’ websites
* [ ]  #S03: Implement algorithm to analyse company information and derive categories from the information
* [ ] #S04: Create algorithm/model/task to categorise existing and new business into these categories
