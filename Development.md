# Plugin Overview

The plugin is able to restrict information by hooking into the after_show and after_search and altering the package dictionary (package_dict or pkg_dict) to prevent certain fields from being shown to the user. The plugin uses information stored in the Neo4j graph database to verify user permissions for each dataset in CKAN. For users that have full access the package_dict is returned without modification. For users with a restricted level of access, the metadata elements that are not marked as public are removed from the package_dict before it is returned to the user. 

# Neo4j

Neo4j is the graph database that contains the visibility settings relating 
to the plugin.

An overview of Neo4j as a graph database can be [found here](https://neo4j.com/developer/graph-database/)

### Nodes

Here are the varieties of nodes that the plugin uses in Neo4j

* User
  * Has `name`, `id`, `gid` properties
  * A user is a node that represents a user in CKAN or the admin form. 
  * A user has a name (the username in CKAN), an id (the user id in CKAN), 
and a gid (the user's Google ID for their Google account that will access
the form). 
  * The name and id are taken from CKAN, but the gid must currently be
set manually in Neo4j.
    * gid can be viewed in settings somewhere
    * There is currently a branch in development to add the ability to edit gid from CKAN. [The branch can be viewed here](https://github.com/cioos-atlantic/ckanext-vitality_prototype/tree/plugin-extras)
  * Initially seeded into the database with the 'seed_users' CLI command

* Role
  * Has `name`, `id` properties
  * A roles is a node that relates to a set of permissions a user has.
  * These permissions define which templates a user might be assigned to for a dataset
  * Default roles include 'admin', 'public', and 'member'
  * Roles are specific to an organization, except for the 'admin' and 'public' roles which
are unique
    * The 'admin' role is for CKAN site admins
    * The 'public' role is not assigned to a user, but is used for site visitors without a CKAN account
  * 'Admin' and 'public' roles are created in the database with the 'seed_users' CLI command
  * 'Member' roles are created in the database with the 'seed_orgs' CLI command

* Template
  * Has `name`, `id` properties
  * A template is a node representing a predefined set of accessible metadata elements
  * There are two pre-created templates for every dataset in CKAN, 'Full' and 'Minimal'
    * 'Full' means the template has access to every element of the dataset
    * 'Minimal' means the template only has access to required CKAN variables
  * Initially seeded in the database after reindexing search

* Dataset
  * Has `name`, `id`, `description` properties
  * A dataset is a node that represents a dataset in CKAN
  * A dataset has a 'name' (the dataset name in CKAN), an 'id' (the dataset id in CKAN), and a 'description' (the dataset description in CKAN)
  * Description is used by the Vitality API for users to more easily recognize the datasets they are working with
  * Harvests are stored as packages in CKAN. Check 'type' in the pkg_dict to ensure only datasets are seeded into the database
  * Initially seeded in the database after reindexing search

* Element
  * Has `name`, `id` properties
  * Each element corresponds to a metadata element for a dataset in CKAN, taken from the flattened pkg_dict
    * For example, the 'extras' element is represented by each of its components, rather than itself as a whole
  * The name of the metadata element is the field name, including the root path to pkg_dict in CKAN
    * `name: 'extras/metadata_modified'`
  * Every element only corresponds to one dataset/template. While many share the same name, the individual UUIDs are unique
  * Initially seeded in the database after reindexing search

* Organization
  * Has `name`, `id` properties
  * An organization is a node that represents an associated organization in CKAN
  * Initially seeded into the database with the 'seed_orgs' CLI command

* Groups*
  * Has `name`, `id` properties
  * A group is a node that represents an associated group in CKAN
  * Supported by the database, but not used in the extension itself at this time
  * Initially seeded into the database with the 'seed_groups' CLI command


### Relationships

Relationships connect Neo4j nodes with one another. There are a few relationships that exist
within the VITALITY plugin. It is recommended that new functionality be worked around these existing relationships
to avoid extreme clutter.

* Dataset - [has_template] -> Template

  * One to many
  * By default
    * Each dataset has a 'Full' template and a 'Minimal' template

* Template - [can_see] -> Element

  * Many to many
  * By default
    * The 'Full' template of a dataset can see every element associated with that dataset
      * There is no direct relationship between a dataset and element node, so the 'Full' template is used as a proxy for determining the elements associated with each dataset
    * The 'Minimal' template of a dataset can see a subset of elements associated with the dataset

* Organization -[manages_role]-> Role

  * One to many
  * By default
    * Every organization manages its own member role

* Organization -[owns]-> Dataset

  * One to many
  * By default
    * An organization owns a dataset if they are assigned as the dataset owner in CKAN

* User - [has_role] -> Role
 
  * Many to many
  * By default
    * CKAN users that are admins are assigned the 'admin' role
    * Users that are members of an organization in CKAN are assigned the 'member' role for that organization
    * The 'public' user is assigned the 'public' role

* Role -[uses_template]-> Template

  * Many to many
  * By default
    * The 'admin' role has access to all 'Full' templates
    * The 'member' role has access to 'Full' templates for datasets owned by the organization they are a member of and 'Minimal' templates for other datasets
    * The 'public' role has is limited to the 'Minimal' template for all datasets

* User -[serves]-> Organization

  * Many to many
  * Used by the Vitality API to determine which users can access the organization's datasets
  * By default
    * The 'admin' role serves all organizations

### Queries

Queries in Neo4j are written in a language called Cypher. Cypher lets you create queries to work
with the Neo4j database.

The most recent reference card for Cypher can be [found here](https://neo4j.com/docs/cypher-refcard/current/)

Some important things to note

* `MATCH`
  * Used to specify a node or relationship to work with in the query. 
Similar to select in other database languages

* `CREATE`
  * Used to create nodes, relationships, or properties

* `DELETE`
  * Used to delete nodes, relationships, or properties
  * If deleting a node, its relationships must be removed first. This can be done
by detaching it with DETACH DELETE

* Relationships
  * In Neo4j a one-way relationship is represented with `-->`
  * If specifying the relationship, it should be place in between like `-[:relates_to]->`

### Using Neo4j in Python

Neo4j commands can be added to the graph_meta_auth.py file.

Commands should be called with a function that calls a staticmethod

To use the Neo4j driver in the function, code must be contained within 
a session block:

`with self.driver.session() as session:`

from there, the static methods can be called either as read transactions 
or write transactions:

read example: `session.read_transaction(self.__get_dataset, dataset_id)`

write example: `session.write_transaction(self.__write_dataset, dataset_id)`

Read transactions are expected to return some value while write transactions are not

The methods used to run Neo4j transactions should be static methods and take in a 
transaction object. The object can use the `run` function to run Neo4j queries and 
return them as iterative objects. An example of a transaction method is shown below

    @staticmethod

    def __write_group(tx, id):

        tx.run("CREATE (g:group {id:'"+id+"'})")

        return

As Neo4j returns an iterative object, it is advised to iterate through before returning
a value if you only require one. For example:

    @staticmethod 

    def __get_user(tx, id):

        records = tx.run("MATCH (u:user {id:'"+id+"'}) return u") 
  
        for record in records:

            return record

        return None

For clarity, it recommended that all transaction functions of a particular type are named similarly

* Creating nodes: `__write_`

* Retrieving nodes or properties: `__read_`

  * If returning a Boolean value can use: `__is_` or `__has_`

* Deleting nodes or properties: `__delete_`

* Deleting relationships: `__detach_`

* Creating relationships between nodes: `__bind__`

# CKAN

### Changing public/private fields

The fields marked as public are in the constants.py folder in the plugin. By default, anything not listed in this file is marked as restricted. There are a few separate lists in this file.

`DATASET_FIELDS`
 While the plugin can handle custom fields, it is advised to put any fields that are expected to be in most datasets into this list.

`PUBLIC_FIELDS`
The fields in this list are the ones that are accessible for any template. To make a field public, add it to this list.

`MINIMUM_FIELDS`
The fields in this list are required for CKAN to function, unless major alterations are made

To retroactively change field permissions for existing datasets, the change must be made in Neo4j as well. An example fix could be 

`MATCH (f:template {name='Full'})<--(:dataset)-->(m:template {name:'Minimal'})-->(e:element {name:'resource-info'}) create f-[:can_see]->e`

### Chained Actions

CKAN allows chaining actions allowing the code to access the pkg_dict before CKAN finishes the task. 

### Template changes

The plugin overwrites /templates/user/edit_user_form.html

A new input field is added to get the gid of the user. The gid is then stored in the plugin_extras field of the user object (see [the section below](https://github.com/cioos-atlantic/ckanext-vitality_prototype/wiki/Development#plugin-extras) for more details on plugin_extras).

Ideally, the file would only alter a subsection of the page (the entry form), however the code doesn't use blocks so there isn't a way to use ckan_extends like other templates. As such, if any other plugins alter this template, it may create conflicts between the two.

### Command Line Interface

The plugin uses 3 CLI commands to initially seed the database. Future objects will be added directly to Neo4j, but these are required to start it. The commands should be run in order, as some are reliant on nodes created by the others.

`vitality seed_users`

`vitality seed_groups`

`vitality seed_orgs`

seed_groups is optional, but seed-users should be run before seed-orgs

To initialize the datasets, templates, and elements into the database the search index should be rebuilt with

`search-index rebuild`

Future datasets will be added to Neo4j automatically.

### Updating metadata_modified date

You can have the API call [package_patch](https://docs.ckan.org/en/2.9/api/#ckan.logic.action.patch.package_patch) for any permission changes made to update the metadata modified date (does not require actual patching, simply calling the API will update the metadata date). This requires an API key to be set up for the form

### Deleting datasets

Datasets can be deleted either through the dataset management page, or by pressing the 'clear' button on the associated harvester. To fully clear the dataset from CKAN, it must be purged after deletion. This can be done on the /ckan-admin/config subpage.

### Plugin-Extras

VITALITY uses the plugin_extras field to store user data for Google ID (gid) so that the VITALITY API can link a user's CKAN account to their Google account. The plugin_extras field is a JSON field that is often not accessible unless the 'include_plugin_extras' parameter is passed as true (default is false). The plugin_extras field is meant to be shared with other plugins, so if working with the field ensure to only alter items with the 'vitality' object. The current VITALITY format for the plugin extras field is:

`{'vitality':{'vitality_gid':'123456789'}}`

[More details about the general plugin_extras field can be found in this Git issue post](https://github.com/ckan/ckan/issues/4147)

# Useful Links

[Writing extensions tutorial](https://docs.ckan.org/en/2.9/extensions/tutorial.html)

* Good place to start as a guide for setting up and working with extensions

[CKAN Action Functions](https://docs.ckan.org/en/2.9/api/index.html#api-reference)

* These can be hooked into and altered in the code

* If doing so, the method must be added to the return value of the `get_actions()` function 
with the key-value pairing set like so

  * `"package_create" : self.package_create`