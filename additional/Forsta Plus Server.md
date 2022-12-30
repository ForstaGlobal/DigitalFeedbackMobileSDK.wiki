Forsta Plus Server is the core element that contains information about which Forsta Plus environment the surveys are hosted. To interact with the SDK, you will need to pass this Server ID to the SDK methods.


### Multi Server Environments and Server ID

The SDK can support surveys from more than one Forsta Plus site at the same time, within the same app.  For example, this could be both Forsta Plus US and Euro environments. 

Most of the SDK methods require Server ID as a parameter to let the SDK know which environment is currently used.

```kotlin
// Android
// Example connecting to Euro site
val serverId = ConfirmitServer.UK.serverId
```


### Forsta Plus Production Environments

For convenience, the SDK provides the following `ConfirmitServer` objects as default servers.

- US: `US` 
- Euro: `UK`
- Australia: `AUSTRALIA`
- Germany: `GERMANY`
- Canada: `CANADA`
- HX Platform: `HX_PLATFORM`


### On-Premise Environments

> Note: At the present time, On-premise Forsta Plus installations are not supported. 
