```xml
<ItemGroup>
   <PackageReference Include="ConsoLovers.Toolkit.Ipc.ServerExtension" Version="0.1.0" />
</ItemGroup>
```

This is how simple the setup looks using the ConsoLovers.Toolkit.Core and the ConsoLovers.Toolkit.Ipc.ServerExtension packages together.

```C#
static async Task Main()
{
   await ConsoleApplication.WithArguments<ApplicationArgs>()
      .AddIpcServer()
      .AddGrpcService(typeof(CounterService))
      .RunAsync();
}
```

Ofcourse you can also configure your server during the application setup. 

```C#
static async Task Main()
{
   await ConsoleApplication.WithArguments<ApplicationArgs>()
      .AddIpcServer(server => server.ForName("CustomName"))
      .RunAsync();
}
```


