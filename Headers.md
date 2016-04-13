#### Headers as Metadata ####
In the majority of message-based system a message consists of a header and a body. Whereas the body contains the application-specific data i.e. the payload, the header contains information about the message itself i.e. metadata.

A message header may contain a [correlation id](http://www.enterpriseintegrationpatterns.com/patterns/messaging/CorrelationIdentifier.html), a [return address](http://www.enterpriseintegrationpatterns.com/patterns/messaging/ReturnAddress.html), an [expiration duration](http://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageExpiration.html), or any other "fields that are used by the messaging infrastructure to manage the flow of messages" ([Gregor Hohpe](https://github.com/MacLeanElectrical/servicestack-eventstore/wiki/_new)).

In EventStore, events, [being messages](http://www.enterpriseintegrationpatterns.com/patterns/messaging/EventMessage.html), contain headers which can be set and read by the plugin. 

#### Setting Headers ####

To set the headers when publishing an event to EventStore we pass in a delegate in which we can append items to an dictionary:

```csharp
public async Task DoSomething()
{
    ...
    await EventStoreRepository.PublishAsync(new SomethingHappened(), "targetstream",
                headers =>
                {
                    headers.Add("CorrelationId", correlationId);
                    headers.Add("SitarPlayer", "Ustad Vilyat Khan");
                });
}
```
#### Reading Headers ####

Headers for an event can be retrieved through the `Headers` property of the `Request` object that ServiceStack exposes in any class that inherits from `Service`:

```csharp
public class PurchaseOrderService: Service
{
    public object Any(PurchaseOrderCreated @event)
    {
        var correlationId = Request.Headers["CorrelationId"];
        //handle event
    }
}
```