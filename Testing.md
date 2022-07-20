The following page provides a list of test scenarios to check to make sure the expected cases are covered by the plugin

## CKAN
- **Viewing metadata**
	- **Does CKAN hide metadata from users without permissions granted in Neo4j**
		- Yes - can be tested by viewing the site in incognito / private browsing
	- **Does CKAN show metadata from users with permissions granted in Neo4j**
		- Yes
- **Harvesting**
	- **Can datasets with hidden metadata be harvested**
		- Yes. Though the hidden metadata fields will not be harvested
	- **Do hidden metadata fields get harvested**
		- No. Whatever metadata is hidden from the dataset search page will not appear in the harvested dataset
	- **Can CKAN harvest an XML with hidden metadata**
		- Untested
	- **If visibility is updated will the harvesting CKAN change too?**
		- Yes. Provided the API is called for package_patch first (see _Will changes to permissions in Neo4j be recognized by the harvester?_ under Neo4j)
	- **If one field is changed, do the rest as well?**
		- Yes. The harvester checks the metadata modified date to decide whether to reharvest

## Neo4j

- **Do user changes reflect in Neo4j**
	- **Addition**
	- **Deletion**
	- **Update**
	- **Admin status**
	- **Changing permissions**
- **Do organization changes reflect in Neo4j**
	- **Addition**
	- **Deletion**
	- **Update**
- **Do dataset changes reflect in Neo4j**
	- **Addition**
	- **Deletion**
	- **Update**
- **Do dataset field changes reflect in Neo4j**
	- **Addition**
	- **Deletion**
	- **Update**
	- **Custom fields**
- **Will changes to permissions in Neo4j be recognized by the harvester?**
	- Not by default, have the API call [package_patch()](https://docs.ckan.org/en/2.9/api/#ckan.logic.action.patch.package_patch) for any permission changes made to update the metadata modified date (does not require actual patching, simply calling the API will update the metadata date). This requires an API key to be set up for the form

## Admin Form
- **Access**
	- **Does the Google Authorization work for users?**
- **Permissions**
	- **Can users only see the datasets they should have access to (either through being an admin or an organization member)**
- **Editing Permissions**
	- **Changing permission templates updates the dataset in CKAN**
	- **Changing permission settings updates the metadata_modified date in CKAN**
