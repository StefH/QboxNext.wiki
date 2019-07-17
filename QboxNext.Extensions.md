This is an extension project which uses the code from QboxNext.

See points below for the new functionality:

1. `Microsoft.Extensions.DependencyInjection` is used to easiliy initialize the functionality from this library. See [ServiceCollectionExtensions.cs](https://raw.githubusercontent.com/StefH/QboxNext/master/src/QboxNext.Extensions/Extensions/ServiceCollectionExtensions.cs).
2. `Microsoft.Extensions.Logging.Abstractions` is used just provide logging functionality (code can use `ILogger` and `ILogger<T>`) and the developer can use the logging library he/she likes: NLog, SeriLog, ...
3. Several Factories are implemented to create a MiniPoco, QboxDataDumpContext and QboxNextDataHandler.
4. A new QboxNextDataHandler is created (based on the original MiniDataHandler) which supports **Async** storing the **CounterData** and **StateData**.

### Usage

Use the following code in your API controller:
``` c#
[HttpPost("/device/qbox/{productNumber}/{serialNumber}")]
public async Task<ActionResult> PostAsync([NotNull] string productNumber, [NotNull] string serialNumber)
{
  // Create QboxContext
  var context = await MapQboxContextAsync(productNumber, serialNumber);

  // Create QboxDatDumpContext
  var qboxDataDumpContext = _qboxDataDumpContextFactory.Create(context);
  _logger.LogInformation(qboxDataDumpContext.Mini.SerialNumber);

  // Create handler and handle the message
  var handler = _qboxNextDataHandlerFactory.Create(qboxDataDumpContext);
  string result = await handler.HandleAsync();

  return Content(result);
}
```
For more details see the example [QboxNext.DataReceiver](https://github.com/StefH/QboxNext/tree/master/src-server/QboxNext.Server.DataReceiver) project.