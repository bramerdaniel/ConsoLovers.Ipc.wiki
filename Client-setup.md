## How to setup the client side

### 1. Add the package reference

Make sure to use the same version on the client side and the server side.

```xml
<ItemGroup>
   <PackageReference Include="ConsoLovers.Ipc.Client" Version="0.1.0" />
   <PackageReference Include="Google.Protobuf" Version="3.21.6" />
   <PackageReference Include="Grpc.Tools" Version="2.49.1">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
   </PackageReference>
</ItemGroup>
```

### 2. Implement the client service

In order to use the ipc infrastructure, you need to create a client, that derives from `ConfigurableClient<T>`

```C#
internal class CounterClient : ConfigurableClient<MyCounterService.MyCounterServiceClient>
{
   public int Count()
   {
      return ServiceClient.Count(new CountRequest()).Value;
   }
}
```

### 3. Create the client factory

```C#
   public static async Task Main()
   {
      var clientFactory = IpcClient.CreateClientFactory()
         .ForProcess(Process.GetProcessesByName("Server"))
         .AddService(x => x.AddSingleton<CounterClient>())
         .Build();
      
      var client = clientFactory.CreateClient<CounterClient>();
   }
```


On the client side you need to create a client factory, 
that is able to create the service clients you want to use.
```C#
    var serverProcess = Process.GetProcessesByName("Server").FirstOrDefault();
    
    var clientFactory = IpcClient.CreateClientFactory()
         .ForProcess(process)
         .AddProcessMonitoringClients()
         .Build();
```

Once created, the factory can create the required clients,
that will give you the information provided by the server.

```C#
      var progressClient = clientFactory.CreateProgressClient();
      progressClient.ProgressChanged += (_, e) => Console.WriteLine("{0}% {1}", e.Percentage, e.Message);

      var resultClient = clientFactory.CreateResultClient();
      var result = await resultClient.WaitForResultAsync();
      Console.WriteLine("ExitCode={0}, Message={1}", result.Message, result.ExitCode);

      foreach (var keyPair in result.Data)
         Console.WriteLine("{0} {1}", keyPair.Key, keyPair.Value);
```