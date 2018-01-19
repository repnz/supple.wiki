Supple allows saving objects in a `ReferenceStore`, by using the `RefName` attribute of xml elements, for example ->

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
         <ScheduledPrint PrintTime="2018/01/01 10:00:00" Printer="$PrinterForFile"/>
         <ScheduledPrint PrintTime="2018/01/02 10:00:00" Printer="$PrinterHelloWorld"/>
         <ScheduledPrint PrintTime="2018/01/03 10:00:00" Printer="$PrinterHelloWorld"/>
    </ScheduledPrints>
</PrinterAppConfig>
```