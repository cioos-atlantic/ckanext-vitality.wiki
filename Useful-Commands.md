## CKAN CLI

### Setup

Seed users from CKAN into Neo4j: 

`docker exec ckan ckan -c /etc/ckan/production.ini vitality seed-users`

Seed groups from CKAN into Neo4j: 

`docker exec ckan ckan -c /etc/ckan/production.ini vitality seed-groups`

Seed organizations from CKAN into Neo4j:

`docker exec ckan ckan -c /etc/ckan/production.ini vitality seed-orgs`

Set all datasets to public visibility:

`docker exec ckan ckan -c /etc/ckan/production.ini vitality set-all-datasets-public`

Set a dataset to private visibility:

`docker exec ckan ckan -c /etc/ckan/production.ini vitality set-dataset-private [dataset_id]`

Seed datasets and metadata fields into Neo4j & rebuild search index:

`docker exec ckan ckan -c /etc/ckan/production.ini search-index rebuild`

Since Neo4j checks for new datasets periodically, please run these commands in succession

If there was a delay after any (in particular seeding of users or seeding of organizations) it may be best to clear the Neo4j graph database and restart the setup 

Access production.ini

``
export VOL_CKAN_CONFIG=`sudo docker volume inspect docker_ckan_config | jq -r -c '.[] | .Mountpoint'`
``

``
sudo nano $VOL_CKAN_CONFIG/production.ini
``

Create User

`docker exec -it ckan ckan -c /etc/ckan/production.ini user add username`

View all users

`docker exec ckan ckan -c /etc/ckan/production.ini user list`

### Troubleshooting

View list of harvesters

`docker exec ckan ckan -c /etc/ckan/production.ini harvester sources`

## Neo4J

A list of available commands for the Cypher language used by Neo4j [can be found here](https://neo4j.com/docs/cypher-refcard/current/)

Other useful commands

Clear all data from the graph
`match (n) detach delete (n)`

Return all datasets
`match (d:dataset) return (d)`
