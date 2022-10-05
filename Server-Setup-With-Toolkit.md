```C#
      static async Task Main()
      {
         await ConsoleApplication.WithArguments<ApplicationArgs>()
            .AddIpcServer()
            .AddGrpcService(typeof(GreeterService))
            .RunAsync();
      }
```


