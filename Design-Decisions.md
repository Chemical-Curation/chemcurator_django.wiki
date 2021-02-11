# Design decisions that inform the ChemReg 2.0 system

## REST API Back End

Django REST Framework

## VueJS Front End

Component-based design

Vuex application state management

## Resolver

The Flask API framework was chosen because it offered a smaller footprint than Django REST Framework, and the Resolver would not be responsible for the complex serialization and deserialization tasks that the Chemcurator backend was responsible for. 

The Resolver's search engine-like function is better served by an index of semi-structured documents than by a rigidly normalized Object Relational Model (ORM), so the team chose to store indexed substances and compounds as documents in PostgreSQL. Indexing logic can then be maintained separately from the REST API's data model. 

## Compound Editors

Ketcher

MarvinJS
