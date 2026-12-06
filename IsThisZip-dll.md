# What is
`IsThisZip dll` is an dll to view if an exe is an zip... wait... what?!

Basicly, an exe can also run with an zip at the ultimate bytes, and to do this chose you need to type in your cmd:
```bat
copy /b yourexe.exe+yourzip.zip finalexe.exe
```
And to detect if your exe is or no an zip, you can use the `IsThisZip dll` in c#
# How to use
The `IsThisZip dll` contain only one command: `IsThisZip.IsZip(string path)`

The `string path` is basicly the path of the exe to check!!!
# Example
An example of code, is this:
```c#
using System;
using System.Reflection;
public class Program
{
    static void Main()
    {
        Console.WriteLine(IsThisZip.IsZip(Assembly.GetExecutingAssembly().Location));
        Console.ReadKey(true);
    }
}
```
And to compile, reference my `IsThisZip dll`