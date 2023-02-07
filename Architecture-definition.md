![logistics-company-architecture](https://user-images.githubusercontent.com/9638278/217285542-9eb9cc7d-e88f-4396-b8fa-e74266a8f997.png)

_Components definition:_
* Logistics Company API - backend server written in Java which provides REST API for management of:
  * Companies
  * Company Clients
  * Company Employees
  * Company Packages
  * Company Package Deliveries
* Keycloak - open-source identity management application. Providing the functionality for authentication of the users and token validation, signing and issuing.
* Keycloak DB - PostgreSQL database for management of Keycloak users
* Logistics Company API DB - PostgreSQL database for storage of Companies, Clients, Employees, Packages and Deliveries

_User creation concept_: when a user is being created, it is first created into the Keycloak application and upon successful creation, it is stored as a metadata in the database of the API server. If there is an error during Keycloak user creation, the user is not created at all. If, on the hand, the user is created successfully in the Keycloak and the creation of the user fails in the database, then the user is rollbacked. This makes the user creation idempotent.