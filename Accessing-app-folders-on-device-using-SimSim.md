1. Add [GCDWebServer](https://github.com/swisspol/GCDWebServer) and GCDWebDAVServer to your project.

2. Start GCDWebDAVServer in your application:

```
NSArray *paths = NSSearchPathForDirectoriesInDomains(NSApplicationSupportDirectory, NSUserDomainMask, YES);
NSString *path = [paths lastObject];

GCDWebDAVServer* server = [[GCDWebDAVServer alloc] initWithUploadDirectory:path];
server.allowHiddenItems = YES;

[server startWithPort:8082 bonjourName:nil];

```