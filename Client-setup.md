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

On the client side you need to create a client factory for your server, 
that is able to create the service clients you want to use.

```C#
   public static async Task Main()
   {
      var serverProcess = Process.GetProcessesByName("Server").FirstOrDefault();

      var clientFactory = IpcClient.CreateClientFactory()
         .ForProcess(serverProcess)
         .AddService(x => x.AddSingleton<CounterClient>())
         .Build();
   }
```

### 4. Create a client and use it

```C#
      var client = clientFactory.CreateClient<CounterClient>(); // Create your client 
      await client.WaitForServerAsync(CancellationToken.None);  // Wait for the server to be available

      for (int i = 0; i < 20; i++)
      {
         var value = client.Count();
         Console.WriteLine($"Value = {value}");
      }
```



