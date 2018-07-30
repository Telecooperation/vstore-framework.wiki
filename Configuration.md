# Configuration of the framework

* [Decision Rule JSON](#decision-rule-json)
* [Storage Node JSON](#storage-node-json)

## Decision Rule JSON

This section explains the layout of the JSON for a matching rule in detail.

```
{
    "uuid" : "<string>",
    "name" : "<string>",
    "dateCreation" : <integer>,
    "mimetypes" : ["<string>", "<string>", ...],
    "sharingDomain" : <integer>,
    "weekdays" : "<string>,
    "timeStart" : "<integer>:<integer>",
    "timeEnd" : "<integer>:<integer>",
    "context" : 
    { 
        "location" :
        {
            "lat" : <double>,
            "lng" : <double>
        },
        "radius" : <integer>,
        "placetypes" : ["<string>", ...],
        "activity" : "<string>",
        "network" :
        {
            "wifi" : 
            {
                "isWifiConnected" : <boolean>,
                "wifiSsid" : "<string>",
                "timestamp" : <integer>
            },
            "mobile" : 
            {
                "isMobileConnected" : <boolean>,
                "isMobileNetworkFast" : <boolean>,
                "mobileNetworkType" : "<string>",
                "timestamp" : <integer>
            },
            "timestamp" : <integer>
        },
        "noise" :
        {
            "sound_db_thresh" : <integer>,
            "sound_rms_thresh" : <integer>
        }
    },
    "filesize" : <integer>,
    "decisions" : 
    [
        {
            "isSpecific": <boolean>,
            "specificNodeId" : "<string>>,
            "selectedType" : "<string>",
            "minRadius" : <float>,
            "maxRadius" : <float>,
            "minBwUp" : <integer>,
            "minBwDown" : <integer>
        },
        ...
    ],
    "isGlobal" : <integer>,
    "storeMultiple" : <boolean>,
    "replicationFactor" : <integer>
    "delete": <boolean>
}
```

### Explanation of the properties:

* __uuid__ : This should be a globally unique identifier, e.g. a UUID
* __name__ : A name for the rule which you can choose freely. Is displayed to the user in the demo app.
* __dateCreation__: Unix timestamp in seconds
* __mimetypes__: An array of mimetypes (e.g. "image/jpeg"), for which the rule should be applicable.
* __sharingDomain__: The sharing domain, under which the rule should be applicable. 
                     <1>=private or <0>=public or <-1>=both
* __weekdays__: Comma-separated list of weekdays at which the rule is valid. 1=monday, ..., 7=sunday" (e.g. "1,2,3,4,5")
* __timeStart__: The starting time, from which the rule is valid (format hh:mm, for example 09:00).
* __timeEnd__: The end time, until which the rule is valid (format hh:mm, for example 18:00).
* __context__: The definitions of context for the rule. A rule is only valid, if a file is uploaded in these given context conditions. All of the following context type definitions are optional. This means, it is totally fine to only specify a location, or only certain place types.
  * __location__: Physical location context, based on latitude and longitude values.
    * __lat__: The latitude of the location point
    * __lng__: The longitude of the location point
  * __radius__: The radius in meters around the location, in which the rule is valid.
  * __placetypes__: A list of place types/categories, in which the rule is valid. Supported types can be found in the PlaceType enumeration `vstore.framework.context.types.place.PlaceType`.
  * __activity__: The user activity which must be given so that the rule is valid. Supported types can be found in the ActivityType enumeration `vstore.framework.context.types.activity`.
  * __network__: Network context which must be given so that the rule is valid. Only one of the following context types should be set. If both are set, WiFi will be preferred.
    * __wifi__: A wifi network context
      * __isWifiConnected__: `true`, if WiFi is currently connected. `false`, if not.
      * __wifiSsid__: The SSID of the wireless network the device is currently connected to.
      * __timestamp__: The unix timestamp of the acquisition of this wifi context in milliseconds.
    * __mobile__: A mobile network context
      * __isMobileConnected__: `true`, if the device is currently connected to a cellular network.
      * __isMobileNetworkFast__: `true`, if the cellular network is fast (e.g. > 2G).
      * __mobileNetworkType__: The type of the cellular network the device is currently connected to (e.g. 2G, 3G, 3.5G, 4G)
      * __timestamp__: The unix timestamp of the acquisition of this cellular context in milliseconds.
    * __timestamp__: The unix timestamp of the acquisition of this network context in milliseconds.
  * __noise__: Definition of a noise context which must be given so that the rule is applicable.
    * __sound_db_thresh__: The dB threshold for a noise measurement
    * __sound_rms_thresh__: The RMS threshold for a noise measurement 
  * __filesize__: The minimum size in bytes a file must have so that the rule can be applied to it.
  * __decisions__: An array of decision layers, which are evaluated once a rule is executed.
    * __isSpecific__: `true`, if a file should be placed on a specific node when this decision layer is evaluated.
    * __specificNodeId__: Only relevant, if `isSpecific` is set to `true`. In this case, it specifies the identifier of the specific storage node.
    * __selectedType__: The type of the target storage node of this decision layer (for supported types, see the NodeType enumeration in `vstore.framework.node.NodeType`).
    * __minRadius__: The minimum radius, inside which a target node must be located (around the location of the context) that was given at the time the file was stored.
    * __maxRadius__: The maximum radius, inside which a target node is allowed to be located (around the location of the context) that was given at the time the file was stored.
    * __minBwUp__: The minimum upstream bandwidth of the target node in MBit/s.
    * __minBwDown__: The minimum downstream bandwidth of the target node in MBit/s.
  * __isGlobal__: `true`, if the rule is a globally system-defined rule (not user-editable). `false`, if the rule should be editable by the user.
  * __storeMultiple__: `true`, if the framework should store a file, which was matched using this rule, on multiple storage nodes based on the decision layers. `false`, if only one node should be used.
  * __replicationFactor__: The maximum number of replication for a file placed using this rule and its decision layers.
  * __delete__: `true`, if this rule should be deleted from a device once it reads the JSON configuration. `false`, if not.


## Storage Node JSON

```
[
    {
        "uuid" : "<string>"
        "url" : "<string>",
        "port" : <integer>,
        "type" : "<string>",
        "location" : [<double>, <double>],
        "bandwidthDown" : <integer>,
        "bandwidthUp" : <integer>
    },
    ...
]
```

