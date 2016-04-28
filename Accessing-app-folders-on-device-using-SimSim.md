* Add [GCDWebServer](https://github.com/swisspol/GCDWebServer) and GCDWebDAVServer to your project.

* Add GCDWebDAVServer initialization to your application:

```
NSArray *paths = NSSearchPathForDirectoriesInDomains(NSApplicationSupportDirectory, NSUserDomainMask, YES);
NSString *path = [paths lastObject];

GCDWebDAVServer* server = [[GCDWebDAVServer alloc] initWithUploadDirectory:path];
server.allowHiddenItems = YES;

[server startWithPort:8082 bonjourName:nil];

```

* Write down your device IP address.

* Create file com.dsmelov.devices.plist in your ~/Library/Preferences folder. It should contain parameters required to access WEBDAV server on your device (name and url):

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist SYSTEM "file://localhost/System/Library/DTDs/PropertyList.dtd">
<plist version="1.0">
<dict>
    <key>Devices</key>
    <array>
    <dict>
        <key>name</key>
        <string>iPad2</string>
        <key>url</key>
        <string>http://:@YOUR_DEVICE_IP:8082</string>
    </dict>
    </array>
</dict>
</plist>

```

* Run your application on device to start server.

* Open your app folders from SimSim.
