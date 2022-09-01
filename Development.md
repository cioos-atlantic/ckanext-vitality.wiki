# Neo4j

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