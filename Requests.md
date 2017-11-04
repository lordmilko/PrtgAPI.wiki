PrtgAPI supports three types of requests

* Synchronous
* Asynchronous
* Stream

## Synchronous

Synchronous requests block the current thread until their results have returned

```c#
client.GetSensors();
```

Synchronous requests are ideal when writing a Console Application, or some other application where the PRTG processing has a thread to itself. Synchronous requests use an asynchronous HTTP Client internally, however return to synchronous methods as soon as the request has completed.

## Asynchronous

Asynchronous requests are implemented using `await`/`async`. All internal async calls are configured with `ConfigureAwait(false)`, and so are safe to use in Synchronization Contexts (such as WinForms and ASP.NET)

```c#
var sensors = await client.GetSensorsAsync();
```

## Stream

Stream requests allow you to process data from PRTG as it is returned, instead of waiting for all of the data to come back at once. This is performed by splitting large requests up into several smaller requests and returning the responses to the caller in the order they come in.

When you call a Stream method, the method returns an `IEnumerable<T>` almost immediately. Only when the collection is enumerated are the requests sent to the server. If PrtgAPI detects that more than 20,000 objects will be returned from the request, PRTG will execute requests serially to prevent too many requests from queuing up and timing out. Otherwise, all of the requests will be executed all at once. Internally, the `IEnumerable<T>` is a generator that forces a collection of `Task<>` objects to yield their results. As a result of this, Stream requests **block** their calling threads when they wait for more data.

```c#

var sensors = client.StreamSensors();

foreach(var sensor in sensors)
{
    Console.WriteLine(sensor.Name);
}

```

Stream requests are supported on the following object types

* [[Sensors]]
* [[Devices]]
* [[Groups]]
* [[Probes]]
* [Logs](Historical-Information#logs)