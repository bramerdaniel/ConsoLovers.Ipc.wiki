## Usage on server side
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

Now your application is reporting progress and returning the outcome to it's clients.