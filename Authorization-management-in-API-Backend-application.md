The following roles are supported by the application:
* SYSTEM_ADMIN
* COMPANY_ADMIN
* COMPANY_EMPLOYEE
* COMPANY_CLIENT

API backend application is devided into the following categories by above roles:
* Company operations:
  * Company creation - allowed roles: SYSTEM_ADMIN. Only the users with that type of role can create companies in the whole application
  * Company retrieval, deletion and update - allowed roles: COMPANY_ADMIN. Only company administrators can modify the company
  * Company administrator creation - allowed roles: SYSTEM_ADMIN. The system administrator is the person for registering a company administrators
* Employee operations
  * Management operations for each employee- allowed roles: COMPANY_EMPLOYEE. Only a company employee can work with the employee API
  * Employee registration - non-protected. Anyone can register in as an Employee in the Company
  * Retrieval of clients - allowed roles: COMPANY_ADMIN. Only company admins can access all the clients which are currently registered for a given company
* Client operations
  * Management operations for each client - allowed roles: COMPANY_CLIENT. Only a company client can work with the client API
  * Client registration - non-protected. Anyone can register in as a Client in the Company
  * Retrieval of clients - allowed roles: COMPANY_ADMIN, COMPANY_EMPLOYEE. Only company admins can access all the clients which are currently registered for a given company

TODO: more definitions