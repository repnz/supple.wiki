### Properties Assigning 

You can use Supple to assign properties to the object -  

```XML
<SomeClass B="BValue">
    <A>AValue</A>
</SomeClass>
```
```C#
class SomeClass 
{
    public string A { get; set; }
    public string B { get; set; }
}
```

For simple objects, Supple works by iterating all the attributes and elements and assigning them to properties.