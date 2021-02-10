All test cases will be run for EAV and JSON implementations on an Oracle and postgreSQL database respectively.
They might differ in database size/complexity and tested methods. We use different key values to create our database setup. These include the amount of saved entities, the amount and complexity of the attributes of these entities and their values.

### 1. Common Case

This test case is used to simulate a common database setup.

Database setup:
* 100000 entities with
* ~100 attributes each 

Tested Methods:
* Queries
    * FindByAttributeName for 20%/50%/70% of the database entries
    * FindByAttributeValue for 20%/25%/35% of the database entries
* Entity lifecycle
    * Create
    * Add attributes
    * Change attribute value
    * Delete entity


### 2. Big Attribute Test

This test is used for cases with complex attributes. The total amount of entities is smaller, but some have attributes with a huge string value. We want to know if changing a attribute value of these pages is less performant.

Database setup:
* 1000 entities
* ~5 attributes each
* 5% of all entities have a _big_ attribute (String value size ~1MB)

Tested Methods:
* Queries
    * FindByAttributeName for 5% of the database entries
* Entity lifecycle
    * Change attribute value