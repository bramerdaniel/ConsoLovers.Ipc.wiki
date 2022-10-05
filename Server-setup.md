## How to setup the server side

The server side is the process that hosts the gRPC service. This can only be one !

### 1. Add the package reference

First you have to add the required package references in you project file.

```xml
<ItemGroup>
   <PackageReference Include="ConsoLovers.Ipc.Server" Version="0.1.0" />
</ItemGroup>
```

### 2. Define the gRPC service in a proto file

For simplicity we use a simple counter service with a single method.


```proto
service MyCounterService {
	rpc Count (CountRequest) returns (CountResponse){}
   }

message CountRequest {
}

message CountResponse {
   	int32 value = 1;
}
```

### 3. Implement the server side logic

In our implementation every call by any client will increase the counter value.

```C#
internal class CounterService : MyCounterService.MyCounterServiceBase
{
  private int currentValue = 0;

  public override Task<CountResponse> Count(CountRequest request, ServerCallContext context)
  {
     currentValue++;
     return Task.FromResult(new CountResponse{ Value= currentValue });
  }
}
```

### 4. Configure and start the server

Then you will have to find a place in your application to configure and start the IpcServer like below.

```C#
      using var server = IpcServer.CreateServer()
                            .ForCurrentProcess()
                            .AddGrpcService<CounterService>() // Configure server with required gRPC service
                            .Start(); // start the server
```

Make sure you dispose your server when you do not need it any longer. 
This will make it possible for connected clients to react correctly.

If you are also using the ConsoLovers.Toolkit.Core package, you can do it like [this](Server-Setup-With-Toolkit)

Now all the clients will be able to count on the server. 

[How to implement the client side](Client-setup)