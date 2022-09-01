# Neo4j

Neo4j is the graph database that contains the visibility settings relating 
to the plugin.

An overview of Neo4j as a graph database can be [found here](https://neo4j.com/developer/graph-database/)

### Nodes

There are 6 varieties of nodes that the plugin uses in Neo4j

* User
  * Has `name`, `id`, `gid`
  * A user is a node that represents a user in CKAN or the admin form. 
  * A user has a name (the username in CKAN), an id (the user id in CKAN), 
and a gid (the user's Google ID for their Google account that will access
the form. 
  * The name and id are taken from CKAN, but the gid must currently be
set manually in Neo4j.

* Role
  * `name`, `id`

* Template
  * Has `name`, `id`
  * A template is a node representing a predefined set of accessible metadata elements
  * There are two pre-created templates for every dataset in CKAN, 'Full' and 'Minimal'
    * 'Full' means the template has access to every element of the dataset
    * 'Minimal' means the template only has access to required CKAN variables

* Dataset
  * Has `name`, `id`, `description`
  * A dataset is a node that represents a dataset in CKAN
  * A dataset has a 'name' (the dataset name in CKAN), an 'id' (the dataset id in CKAN), and a description (the dataset description in CKAN)
  

* Element
  * Has `name`, `id`
  * Every element only corresponds to one dataset/template. While many share the same name, the individual UUIDs are unique

* Organization
  * Has `name`, `id`

### Relationships

* Dataset - [has_template] -> Template

* Template - [can_see] -> Element

* Organization --> Role

* Organization --> Dataset

* User - [has_role] -> Role

* Role --> Template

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

    def __get_user_by_username(tx, username):

        records = tx.run("MATCH (u:user {username:'"+username+"'}) return u.id as id, u.username as username, u.email as email") 
  
        for record in records:

            return record

        return None

# Useful Links

[Writing extensions tutorial](https://docs.ckan.org/en/2.9/extensions/tutorial.html)

* Good place to start as a guide for setting up and working with extensions

[CKAN Action Functions](https://docs.ckan.org/en/2.9/api/index.html#api-reference)

* These can be hooked into and altered in the code

* If doing so, the method must be added to the return value of the `get_actions()` function 
with the key-value pairing set like so

  * `"package_create" : self.package_create`