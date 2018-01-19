Supple can deserialize and create lists of items from everything that inherits from `ICollection<T>`.

``` XML
<ListOfString>
    <String>One</String>
    <String>Two</String>
    <String>Three</String>
</ListOfString>
```

``` C#
var list = deserializer.Deserialize<List<string>>(xml);
```

Also, you can use supple to deserialize comma seperated lists - 

``` C# 
class FilePrinter 
{
    private readonly string[] _files;

    public FilePrinter(string[] files)
    {
        Files = files;
    }

    public void Print()
    {
        foreach (string filePath in _files)
        {
             Console.WriteLine(File.ReadAllText(fileName))
        }
    }
    
}
```

``` XML
<FilePrinter Files="[C:\File1.txt, C:\File2.txt, C:\File3.txt]"/>
```