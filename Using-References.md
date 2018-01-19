Supple allows saving objects in a `ReferenceStore`, by using a Name property of objects, for example ->

```C#
interface IPrinter
{
    string Name { get; }
    void Print();
}

class StringPrinter : IPrinter
{
    public string StringToWrite { get; }

    public StringPrinter(string stringToWrite, string name)
    {
        StringToWrite = stringToWrite;
        Name = name;
    }

    public void Print()
    {
        Console.WriteLine(StringToWrite);
    }
}

class FilePrinter : IPrinter
{
    public string FilePath { get;}

    public FilePrinter(string filePath)
    {
        FilePath = filePath;
    }

    public void Print()
    {
        Console.WriteLine(File.ReadAllText(FilePath));
    }
}

public static IPrinter LoadPrinter(string xml)
{
    // Create IRuntimeTypeResolver 
    StaticTypeResolver resolver = new StaticTypeResolver();
    resolver.AddType<FilePrinter>(); // Adds FilePrinter to the static map
    resolver.AddType<StringPrinter>(); // Adds StringPrinter to the static map

   // Create SuppleXmlDeserializer
   SuppleXmlDeserializer d = new SuppleXmlDeserializer(resolver) // Pass Resolver
   return d.Deserialize<IPrinter>(xml).UsedPrinter;
}

class SendAppConfig
{
    public IPrinter[] Printers { get; }
    public IPrinter UsedPrinter { get; }

    public SendAppConfig(IPrinter[] printers, IPrinter usedPrinter)
    {
        Printers = printers;
        UsedPrinter = usedPrinter;
    }
}
```
```XML
<SomeClass>
    <Printers>
        <Printer Name="FirstPrinter" Type="FilePrinter" FilePath="C:\File.txt"/>
        <Printer Name="SecondPrinter" Type="StringPrinter" StringToWrite="Hello World"/>
    </Printers>
    <UsedPrinter>$FirstPrinter</UsedPrinter>
</SomeClass>
```