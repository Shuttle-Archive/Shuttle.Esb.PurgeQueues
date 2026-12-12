> [!IMPORTANT]
> This repository has been archived and is no longer maintained. `Shuttle.Esb` has been deprecated and superseded by [Shuttle.Hopper](https://github.com/Shuttle/Shuttle.Hopper); see the [upgrade guide](https://pendel.co.za/upgrade-v21) for details.

# Purge Queues

```
PM> Install-Package Shuttle.Esb.PurgeQueues
```

The PurgeQueues module for Shuttle.Esb clears the specified queues on startup.

The module will attach the `PurgeQueuesObserver` to the `OnAfterConfigure` event of the `StartupPipeline` and purges the configured queues if the relevant queue implementation has implemented the `IPurgeQueue` interface.  If the relevant queue implementation has *not* implemented the `IPurgeQueue` interface the purge is ignore.

## Configuration

```c#
services.AddPurgeQueues(builder => 
{
	builder.Options.Uris = new List<string>
	{
		"scheme-a://configuration-name/queue-a",
		"scheme-b://configuration-name/queue-b"
	};
});
```

The default JSON settings structure is as follows:

```json
{
  "Shuttle": {
    "Modules": {
      "PurgeQueues": {
        "Uris": [
          "scheme-a://configuration-name/queue-a",
          "scheme-b://configuration-name/queue-b"
		]
	  }
	}
  }
}
```
