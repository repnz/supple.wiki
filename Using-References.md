Supple allows saving objects in a `ReferenceStore`, by using a Name property of objects, for example ->

```C#
interface IPrinter
{
    void Print();
}

class StringPrinter : IPrinter
{
    public string StringToWrite { get; }

    public StringPrinter(string stringToWrite)
    {
        StringToWrite = stringToWrite;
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

public static PrinterAppConfig LoadPrinter(string xml)
{
    // Create IRuntimeTypeResolver 
    StaticTypeResolver resolver = new StaticTypeResolver();
    resolver.AddType<FilePrinter>(); // Adds FilePrinter to the static map
    resolver.AddType<StringPrinter>(); // Adds StringPrinter to the static map

   // Create SuppleXmlDeserializer
   SuppleXmlDeserializer d = new SuppleXmlDeserializer(resolver) // Pass Resolver
   return d.Deserialize<PrinterAppConfig>(xml);
}

class ScheduledPrint
{
    public IPrinter Printer { get;}
    public DateTime PrintTime { get;}

    public ScheduledPrint(IPrinter printer, DateTime printTime)
    {
        Printer = printer;
        PrintTime = printTime;
    }
}

class PrinterAppConfig
{
    public IPrinter[] Printers { get; }
    public ScheduledPrint[] ScheduledPrints { get; }

    public PrinterAppConfig(IPrinter[] printers, ScheduledPrint[] scheduledPrints)
    {
        Printers = printers;
        PrintTimes = printTimes;
    }
}
```
```XML
<PrinterAppConfig>
    <Printers>
        <Printer RefName="PrintToFile" Type="FilePrinter" FilePath="C:\File.txt"/>
        <Printer RefName="PrinterHelloWorld" Type="StringPrinter" StringToWrite="Hello World"/>
    </Printers>
    <ScheduledPrints>
         <ScheduledPrint PrintTime="2018-01-01T11:17:50Z" Printer="$PrinterForFile"/>
         <ScheduledPrint PrintTime="2018-01-02T11:17:50Z" Printer="$PrinterHelloWorld"/>
         <ScheduledPrint PrintTime="2018-01-03T11:17:50Z" Printer="$PrinterHelloWorld"/>
    </ScheduledPrints>
</PrinterAppConfig>
```