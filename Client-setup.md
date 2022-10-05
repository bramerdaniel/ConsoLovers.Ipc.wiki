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

## Add a custom gRPC service
DOCUMENTATION IS COMMING SOON