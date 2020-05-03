### User Action Events

- User actions are used for user interactions like Click, Conversion, Tap etc..
- Xenn.io IOS SDK provides a method for sending basic user action event.

```
 Xennio.eventing().actionResult(type: "ACTION_NAME_GOES_HERE");
```

- Extra parameters can also be added to message with following method.
```
Xennio.eventing().actionResult(type: "PAGE_NAME_GOES_HERE", 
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


