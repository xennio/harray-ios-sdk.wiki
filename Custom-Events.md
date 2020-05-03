### Custom Events

- Custom events should be used for storing custom variables
- Xenn.io IOS SDK provides a method for sending custom event.

```
 Xennio.eventing().impression(eventName: "CUSTOM_EVENT_NAME", 
                            params: ["id": "327832", "entityName":"Products", "price":320.0, "currency": "USD" ])
```

- Before sending custom parameters, it is suggested that creating a documentation for custom parameters like below.

| EventName     | Optional| Type  |
| ------------- |:-------:|------:|
| pageName      | false   |String |
| id            | true    |Any    |
| entityName    | true    |Any    |
| price         | true    |Double |
| currency      | true    |String | 

> Any kind of parameter can be added to payload. It is suggested that not provide static values or lookup values which will cause exceeding data size and plans.


