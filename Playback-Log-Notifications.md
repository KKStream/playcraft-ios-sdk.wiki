
Register to receive notification of playback events.

```swift
NotificationCenter.default.addObserver(self, selector: #selector(handleEvent(_:)), name: .LogEventNotification, object: nil)
```

Get event name and responding properties with callback function.

```swift
@objc private func handleEvent(_ notification: Notification) {
    guard
        let userInfo = notification.userInfo as? [String: Any],
        let properties = userInfo[Logger.Keys.EventProperty] as? [AnyHashable: Any],
        let name = userInfo[Logger.Keys.EventName] as? String else {
            return
    }
    //print("event name=\(String(describing: userInfo[PAASLogger.Keys.PAASEventName]))")
    //print("event properties=\(String(describing: properties))")
}
```