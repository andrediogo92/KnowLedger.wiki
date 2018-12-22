# BlockChain Data #

Some predefined data types are provided in the blockchain library. These are packaged in the

> pt.um.masb.blockchain.data

package and include:

- Temperature,
- Humidity,
- Luminosity,
- Noise,
- Other (as a simple serializable data container).

These are a good starting point to understand what is needed to extend the number of supported types.

## Extending the blockchain with new types of data ##

As of 22/12/2018, to supply new types to the blockchain they must implement the BlockChainData interface.

This entails implementing certain key functionalities:

- The SelfInterval interface is vital. This provides an assignable number rating to variations between two instances of the same data.
- The Hashable interface. This describes a deterministic hashing operation of the data. An instance of a hashing capable object is passed to apply the hashing function to the data condensed in a string or byte array format.
- The Storable interface. This describes an operation to convert the data into a database ready element.

In addition both the inverse operation must be registered with the LoaderManager, in the form of a Loadable for every blockchain one wishes to use this data type in and a schema must be provided for the data type and registered with the PersistenceWrapper used in the blockchain.

> *Note:* a default PersistenceWrapper is provided if omitted in any blockchain instance.

A Loadable describes how to retrieve the data from a database element.

A Schema is provided by a simple mapping of property names to appropriate database types as specified in [OType enum](http://orientdb.com/docs/3.1.x/general/Types.html) and a class name. A class that implements a SchemaProvider is also available: PreConfiguredSchemaProvider.
