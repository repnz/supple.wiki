When creating the object, supple tries to map the attributes and elements to constructor parameters by matching the names (case insensitive). if it succeeds, it calls the constructor passing the values of parameters. 

``` C#
class SomeClass 
{
    public string AProperty { get; }
    public string BProperty { get; }

    public SomeClass(string a, string b)
    {
        AProperty = a;
        BProperty = b;
    }
}
```
The xml representation -
``` XML 
<SomeClass A="AValue" B="BValue"/>
```

If the element/attribute name is both a property and ctor name, it will prefer using the constructor with most of the parameters -

``` C#
class SomeClass 
{
    public string A { get; set;}
    public string B { get; set;}

    public SomeClass(string a, string b)
    {
        A = a;
        B = b;
        Console.WriteLine("Constructor Called!");
    }

    public SomeClass(){}
}
```
The xml representation - (will print 'Constructor Called!')
``` XML 
<SomeClass A="AValue" B="BValue"/>
```

But if the constructor cannot be called, it will use the setters 

``` C#
class SomeClass 
{
    public string A { get; set;}
    public string B { get; set;}
    public string C { get; set; }

    public SomeClass(string a, string b, string c)
    {
        A = a;
        B = b;
        C = c;
        Console.WriteLine("Constructor Called!");
    }

    public SomeClass(){}
}
```

The xml representation - (will **not** print 'Constructor Called!')
``` XML 
<SomeClass A="AValue" B="BValue"/>
```

On the other hand, this will print 'Constructor Called!'
``` XML 
<SomeClass A="AValue" B="BValue" C="CValue"/>
```