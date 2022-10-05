## 1. Usage on server side
This is how you set it up on the server side with the example of the ProcessMonitoring package

```C#
      using var server = IpcServer.CreateServer()
                            .ForCurrentProcess()
                            .AddProcessMonitoring()
                            .Start();
```

When the server is up and running, you can get your added services from the servers
dependency injection container, and use them in your application logic.

```C#
      var reporter = server.GetProgressReporter();
      var result = server.GetResultReporter();

      try
      {
         for (int i = 0; i <= 100; i++)
            reporter.ReportProgress(i, $"Hello from {i}");

         result.ReportSuccess();
      }
      catch (Exception e)
      {
         result.AddData(nameof(e.StackTrace), e.StackTrace);
         result.ReportError(1, e.Message);
      }
```

## 2. Usage on client side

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

Now your application is reporting progress and returning the outcome to it's clients.