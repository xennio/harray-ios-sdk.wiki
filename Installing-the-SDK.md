### Dependency Repository & Application Config

Xenn.io IOS SDK releases can be reachable from [Cocoa Pods](https://cocoapods.org/). Be sure that following line is present in your `Podfile` file

```
target 'your-ios-application' do
  pod 'Xennio', '~> 1.8'
end
```

### Configuring SDK

After resolving dependencies add following line to your Application

```
    Xennio.configure(sdkKey: "YOUR_SDK_KEY")
```
