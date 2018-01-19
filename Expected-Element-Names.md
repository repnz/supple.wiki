Element names represent type names when - 
* The element is the root of the Xml
* The element is an item in a ICollection<T>, Array

The expected element names is the type name.

* Normal class - the class name 
* Generic Names will be represented as follows:
  * `GenericClass<T1>` -> `GenericClassOfT1`
  * `GenericClass<T1, T2...>` -> `GenericClassOfT1AndT2..`
  * For Example 
    * `Dictionary<string, string>` -> `DictionaryOfStringAndString`
    * `KeyValuePair<string, string>` -> `KeyValuePairOfStringAndString`
* Arrays will be represented like ->
  * `Array<T>` -> `ArrayOfT`

### Example

```C#
class SomeClass<T>
{
    T Item { get; }
}

public SomeClass<string> Load(string xml)
{
    var d = new SuppleXmlDeserializer();
    return d.Deserializer<SomeClass<string>>(xml);
}
```

```XML
<SomeClassOfString Item="Hello World From Item"/>
```