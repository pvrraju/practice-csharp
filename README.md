Hello World in C#

This folder contains Program.cs — a minimal C# console program.

To compile and run (Windows):

```powershell
csc Program.cs
.\Program.exe
```

If you prefer the .NET SDK (dotnet):

```powershell
# create a new project and run
dotnet new console -o HelloWorld
copy Program.cs HelloWorld\Program.cs
dotnet run --project HelloWorld
```
