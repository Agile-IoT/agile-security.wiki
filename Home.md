Welcome to the agile-idm-web-ui wiki!

Current status:



* Oauth Server functionality:
 * implements the authorization code authorization flow [see example here](https://github.com/Agile-IoT/agile-idm-oauth2-client-example)
 * implements the client credential authorization flow [see example here](https://github.com/Agile-IoT/agile-idm-examples/tree/master/client-credentials)
 * implements the implicit grant [see example here](https://github.com/Agile-IoT/agile-idm-examples/tree/master/implicit)

* Storage:
 * Proper handling of Oauth2 clients (through entities of type client)
 * Storage of tokens
 * Generic storage of entities in leveldb


* Policy Enforcement
 * Uses owner policies to handle visibility of private attributes, such as the user's password
 * Uses role policies (admin) to protect creation of new entities and setting of roles and passwords.


