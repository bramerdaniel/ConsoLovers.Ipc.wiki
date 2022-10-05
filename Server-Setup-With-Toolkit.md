```xml
<ItemGroup>
   <PackageReference Include="ConsoLovers.Toolkit.Ipc.ServerExtension" Version="0.1.0" />
</ItemGroup>
```

```C#
      static async Task Main()
      {
         await ConsoleApplication.WithArguments<ApplicationArgs>()
            .AddIpcServer()
            .AddGrpcService(typeof(GreeterService))
            .RunAsync();
      }
```


