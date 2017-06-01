Welcome to the agile-idm-web-ui wiki!

# Troubleshooting

## URI Client Doesn't match during log in

For security reasons, AGILE-IDM must check the locations (URI) of clients relying on IDM for authentication of users. For example, the AGILE OSJS interface. So, to make this work by default, IDM and OSJS are configured during the *fist* boot. IDM creates a default client for OSJS, and also agile-OSJS is permanently configured  with a redirect URI pointing to the OSJS web interface. For this, the host and port used are taken from:
* AGILE_HOST env variable: this variable is used by the docker compose file. If this variable is present, it is for the configuration.
* /etc/hostname file: if there is no AGILE_HOST set, the configuration is done assuming that the name of the machine hosting the conatiners is reachable through the local network. This is the case with a resin gateway that would be reachable under resin.local.

To solve this, if your gateway's name or IP has changed you would need to set it on the AGILE_HOST and then trigger that IDM and OS.js get configured again: 
* remove the the folder in  $DATA/idm/db (by default /mnt/data/.agile/idm/db/)
* execute a shell on OS.js container: For this go to the location of the docker-compose file and do docker-compose exec agile-osjs /bin/bash
** Once you are in remove /etc/configured (this is an empty file used by AGILE-OSJS to detect whether it has been configured or not).
* Then, restart the containers and you should have a new configuration of client and redirection of URIs used for the OSJS login



## Wrong entity type

If you get something like this:
```wrong schema error when validating entity {"name":"my sensor","credentials":{"xively":"123"}} error: SchemaError: no such schema```
It means you are trying to create an entity type that is not there (referenced by the $DATA/idm/conf/agile-idm-core-conf.js file in your gateway). To change this add this to the configuration file the entity type and the default policies.

# Roadmap:

## Requirements:
 * update the interface to the policy decision point and split this in a separate component
 * add endpoint to delete an attribute
 * add endpoint to list all users, and groups

## Nice to have:
 * improve error handling when the redirect to is lost in the login page (url must be a string error)

# Current status since last release:

## Additional features:
 * policy enforcement over nested attributes, i.e. credentials.dropbox
 * support for the  enforcement of strict json schema https://github.com/tdegrunt/jsonschema/issues/173
 * Dropbox authentication
 * change the console-based script to generate users and clients to use the API without enforcement to ensure that policies were created for every entity
 * hash users' passwords
 
## bug fixes:
 * fix non-deterministic behaviour during login (sometimes another user was chosen).

  * fix group issue reported in agile-idm-entity-storage: groups now can be deleted without removing entities first. Before there was an inconsistency when this was the case.

 * fix issue when the same user logs is with different clients: when the same user used different clients simultaneously, there was only one session valid.

 * fix to ensure that the client id is propagated to the provider strategies. This allows strategies to create tokens for a particular oauth2 flow and for a particular client, to ensure that there are no race conditions. 

 * fix add expiration time, and deletion of tokens that expired (when they are queried). Also a general cleanup of the token db happens whenever tokens are iterated, so we keep only tokens that are valid.
 
 * fix session sync issue between passport and tokens stored in the db (this was generating an error when integrated with OS.js from which the only way to recover is to delete cookies from the browser)

# Functionality for v1.0.1 (Passport and LevelDB pre-release)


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


