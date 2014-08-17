# Introduction
EMap is a simple way to map your EMF-Objects into a relational datastore like H2, Oracle, Firebird, ... . The mapping between EMF and the datastore is defined using a DSL which as an output generates multiple things:
* Java-Mapping code you can use to fetch, create, update and delete data EMF-Objects
* DDL scripts to create and drop your database
EMap is fully integrated in OSGi and requires an OSGi-Environment to run and while it should run on any OSGi-Framework we're only testing it on Equinox

# Getting started
EMap is buit on top of Xtext and so the DSL-Editor is tightly integrated into the Eclipse IDE so to get started you should do the following:
* Download the [Eclipse SDK](http://download.eclipse.org/eclipse/downloads/) or an Prebuilt distro like [e(fx)clipse](http://efxclipse.bestsolution.at/install.html)
* Add an Update-Site which points to [EMap-Tooling p2-repository](http://downloads.foss.bestsolution.at/emap/tooling-nightly/site/)
* Setup a target platform which holds:
 * Points to your current install (**in a real world application you should not do this!**)
 * EMap-Runtime from [EMap-Runtime-p2-repository](http://downloads.foss.bestsolution.at/emap/runtime-nightly/site/)

## Define an Ecore model
Create an empty EMF-Project named `at.bestsolution.emap.demo.model` and create a `AddressBook.ecore` with a package named `addressbook` who uses `addressbook` as Ns prefix and `http://www.bestsolution.at/emap/addressbook` as the Ns URI.

```
abstract class PersistedEntity {
 sid : long
 createUser: String
 createDate: Date
 updateUser: String
 updateDate: Date
}

class AddressBook extends PersistedEntity {
 personList: List<Person> // containment & opposite Person.addressBook
 name: String
}

class Person extends PersistedEntity {
 addressBook: AddressBook // reference & opposite AddressBook.personList
 firstname: String
 lastname: String
 birthday: Date
 address: Address // containment & opposite Address.person
}

class Address extends PersistedEntity {
 person: Person // reference & opposite Person.address
 street: String
 zip: String
 city: String
}
```
After you defined the Ecore-Model you should create a AddressBook.genmodel and generate the Java-Code for the model you defined

## Define a mapping project
Now that you have a model we can map that model to a database. We don't want to pollute our model definition with our persistence information we create an additional project named `at.bestsolution.emap.demo.model.emap` and add the following dependencies:
* at.bestsolution.emap.demo.model
* at.bestsolution.persistence
* at.bestsolution.persistence.java
* at.bestsolution.persistence.model
* org.apache.log4j

The last step is to create a package named `addressbook` inside the `src`-folder.

## Map the EMF-Objects
### Mapping of simple attributes
The mapping between the EMF-Objects and the database is store in files of with the extension .emap. The first mapping we need is for the abstract `PersistedEntity`:
```
package addressbook;

abstract entity PersistedEntity
{
	etype "http://www.bestsolution.at/emap/addressbook"#PersistedEntity
	attributes {
		createUser	=> CREATE_USER,
		createDate	=> CREATE_DATE,
		updateUser	=> UPDATE_USER,
		updateDate	=> UPDATE_DATE
	}
}
```
Let's look at it line by line:
* defines the `package` which is the same as the one of the EMF-Object
* the keyword `entity` defines that we are talking about an entity and `abstract` means that the entity can not be persisted
* the next line starting with `etype` specifies which EMF-Object we map to and uses the NS-URI and the entity name
* the following section started with `attributes` defines to which column-name in the database the attribute in the EMF-Object maps to. EMF-Object attributes are on the left, column-names at the right

The next entity we are mapping is the `AddressBook`:
```
package addressbook;

entity AddressBook derived PersistedEntity
{
	etype "http://www.bestsolution.at/emap/addressbook"#AddressBook
	
	attributes {
		primarykey sid 	=> SID_ADDRESSBOOK 
                    generatedby { "Oracle" seqnext "SEQ_SID_ADDRESSBOOK" },
		name			=> NAME
	}
}
```
This now a bit more interesting. The first interesting thing to notice is that `AddressBook` is defines that it is `derived` from `PersistedEntity`. With the keyword `primarykey` we define that the `sid`-attribute is a the primarykey column in the database and in an Oracle database it is populated with a sequence named `SEQ_SID_ADDRESSBOOK`.

The other entities Person and Address follow the same scheme:
```
package addressbook;

entity Person derived PersistedEntity
{
	etype "http://www.bestsolution.at/emap/addressbook"#Person
	
	attributes {
		primarykey sid	=> SID_PERSON 
                            generatedby { "Oracle" seqnext "SEQ_SID_PERSON" },
		birthday 	=> BIRTHDAY,
		firstname 	=> FIRSTNAME,
		lastname 	=> LASTNAME
	}
}
```
```
package addressbook;

entity Address derived PersistedEntity
{
	etype "http://www.bestsolution.at/emap/addressbook"#Address
	attributes {
		primarykey sid	=> SID_ADDRESS 
                            generatedby { "Oracle" seqnext "SEQ_SID_ADDRESS" },
		city 			=> CITY,
		street 			=> STREET,
		zip 			=> ZIP
	}
}
```
### Defining queries to find objects
The next step in our mapping is to define the queries we execute to find the objects in the database. The queries are stored in a section named queries and e.g. looks like this for AddressBook.emap:
```
entity AddressBook derived PersistedEntity
{
	// ...
	queries {
		selectAll() {
			default AddressBook FROM '"ADDRESSBOOK"'
		},
		single selectById(long sid) {
			default AddressBook FROM '"ADDRESSBOOK"' 
			  WHERE "SID_ADDRESSBOOK = ${sid}"
		}
	}
}
```
This to note are:
* `default` keyword defines a default query to execute if no database specific query is defined
* the `single` keyword defines that this query as only one result at most
* you can use `${...}` in your where-condition string to access parameters passed to the query
 
For Person.emap:
```
entity Person derived PersistedEntity
{
	// ...
	queries {
		selectAll() {
			default Person FROM '"PERSON"'
		},
		single selectById(primarykey long sid) {
			default Person FROM '"PERSON"' 
			  WHERE "SID_PERSON = ${sid}"
		},
		selectAllForAddressBook(long sidAddressBook) {
			default Person FROM '"PERSON"' 
			  WHERE "FK_ADDRESSBOOK = ${sidAddressBook}"
		}
	}
}
```
The only new thing to notice is the usage of primarykey which should have been used for `AddressBook.selectById` as well because it allows for internal optimizations and beside the 2 default queries I'd recommend to have for each mapping there's a method to find all `Person`-Entities for a given `Addressbook`-Id.

For Address.emap:
```
entity Address derived PersistedEntity
{
	// ...
	queries {
		selectAll() {
			default Address FROM '"ADDRESS"'
		},
		single selectById(primarykey long sid) {
			default Address FROM '"ADDRESS"' 
			  WHERE "SID_ADDRESS = ${sid}"
		},
		single selectForPerson(long sidPerson) {
			default Address FROM '"ADDRESS"' 
			  WHERE "FK_PERSON = ${sidPerson}"
		}
	}
}
```
### Define relations between objects
we've for now mapped the simple attributes but what's missing is the relation between the EMF-Entities who are also defined inside the attributes-section of the emap-Files:

**AddressBook.personList => Person**
```
entity AddressBook derived PersistedEntity
{
	attributes {
		// ...
		personList		=> resolve Person.selectAllForAddressBook(SID_ADDRESSBOOK)
	}

}
```
So to resolve the `personList` for an address-book we simply reference the query we defined inside the Person.emap the back reference is mapped like this:

**Person.addressBook => AddressBook**
```
entity Person derived PersistedEntity
{
	attributes {
		// ...
		addressBook		=> resolve AddressBook.selectById(FK_ADDRESSBOOK)
	}
}
```
so this follows the same patter which we can repeat to other relations

**Person.address => Address**
```
entity Person derived PersistedEntity
{
	attributes {
		// ...
		address			=> resolve Address.selectForPerson(SID_PERSON)
	}
}
```

**Address.person => Person**
```
entity Address derived PersistedEntity
{
	attributes {
		// ...
		person			=> resolve Person.selectById(FK_PERSON)
	}
}
```
## DDL generation
Now that we defined the mappings we'll want the generate DDL-Statements to define the Database-Schema. To make that happen we need to create another .emap file inside the default-package of our emap-Project named `addressbook.emap` with the following content:
```
bundle AddressBook {
	PersistedEntity,
	AddressBook,
	Person,
	Address
} databases "Oracle"
```
You simply reference the defined EMap-Definitions and define for which database type a DDL should be created. You might not have noticed this but while we started adding EMap-Definitions to our project a new folder started showing up named src-gen, add this folder as a source-folder to your project and you'll notice in there a bunch of java-files, sql-files with select queries and a folder named ddls with 2 SQL-Scripts who can be used to setup a database schema or completely drop it.

## Usage in Java code
Now we have the mappings and we have setup a database what is still missing is information how we can access the data inside your applications. If you browse through the src-gen dir you'll notice:
* interface definitions inside the `addressbook`-package
* classes implementing above interfaces in `addressbook.java`-package

```java
public interface AddressBookMapper extends 
  ConcreteObjectMapper<AddressBook,at.bestsolution.persistence.MappedQuery<AddressBook>> {
	public List<addressbook.AddressBook> selectAll();
	public AddressBook selectById(long sid);
	// ...
}
```

```java
public interface ConcreteObjectMapper<O, C extends MappedQuery<O>> extends ObjectMapper<O> {
	// ...
}
```

```java
public interface ObjectMapper<O> {
	public void update(O object);
	public void insert(O object);
	public void delete(O object);
	public void delete(O... object);
	public void deleteById(Object... id);
	public void deleteAll();
	// ...
}
```
which means for each EMF-Entity you get a typesafe ObjectMapper-instance who allows you find objects using the queries you defined and modify (insert/update/delete) entities from the persistent store. As a final step you should export the the `addressbook`-package (and only this!) in your `MANIFEST.MF` so that you can reference them in your OSGi application.

### Make use of the mapper
As outlined above you only export the interfaces not their implementation so how do you get access to an instance of them in your OSGi-Application? You can get access to it using an instance of type `Session`

```java
private void showAddressBookEntries(Session session) {
	AddressBookMapper bookMapper = session.createMapper(AddressBookMapper.class);
		
	for( AddressBook b : bookMapper.selectAll() ) {
		System.out.println("Addressbook '"+b.getName()+"' ");
		System.out.println("=====================================================");
		for( Person p : b.getPersonList() ) {
			System.out.println( p.getLastname() + ", " + p.getFirstname() + " from " + p.getAddress().getCity());
		}
	}
}
```
So the only last missing piece is how to get access to a `Session`. You get access to a `Session`-Instance using an OSGi-Service named `SessionFactory` which is registered inside the OSGi-Service registry and can be access through it or of you use Declarative-Services all that you need to do is something like this:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<scr:component xmlns:scr="http://www.osgi.org/xmlns/scr/v1.1.0" name="at.bestsolution.emap.demo.app.addressdemocomponent">
   <implementation class="at.bestsolution.emap.demo.app.AddressDemoComponent"/>
   <service>
      <provide interface="at.bestsolution.emap.demo.app.AddressDemoComponent"/>
   </service>
   <reference bind="setSessionFactory" cardinality="1..1" interface="at.bestsolution.persistence.SessionFactory" name="SessionFactory" policy="static"/>
</scr:component>
```
and in a DS-Managed class
```java
public class AddressDemoComponent {
	private SessionFactory sessionFactory;
	private Session session;
	
	public void setSessionFactory(SessionFactory sessionFactory) {
		this.sessionFactory = sessionFactory;
	}
	
	public Session getSession() {
		if( session == null ) {
			session = sessionFactory.createSession();
		}
		return session;
	}
	// ...
}
```