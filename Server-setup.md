## How to setup the server side

The server side is the process that hosts the gRPC service. This can only be one !

### 1. Add the package reference
First you have to add the required package references in you project file.

```xml
	<ItemGroup>
		<PackageReference Include="ConsoLovers.Ipc.Server" Version="0.1.0" />
	</ItemGroup>
```


### 2. Configure and start the server

Then you will have to find a place in your application to start the IpcServer.

```C#
      using var server = IpcServer.CreateServer()
                            .ForCurrentProcess()
                            .AddGrpcService<MyGrpcService>() // Configure server with required gRPC service
                            .Start(); // start the server
```

### 3. Handle the server side logic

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

Now your application is reporting progress and returning the outcome to it's clients.