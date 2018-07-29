# Configuration of the framework

## Decision Rule JSON

```json
{
    "uuid" : "<string>",
    "name" : "<free to choose>",
    "dateCreation" : <unix timestamp in seconds>,
    "mimetypes" : ["<mimetype>", "<another mimetype>", ...],
    "sharingDomain" : <1>=private or <0>=public or <-1>=both,
    "weekdays" : "<1>=monday, ..., <7>=sunday", e.g. "1,2,3,4,5",
    "timeStart" : "<start_hour>:<start_minutes>",
    "timeEnd" : "<end_hour>:<end_minutes>",
    "context" : //Defines the context, in which this rule is valid
    { 
        "location" :
        {
            "lat" : <latitude>,
            "lng" : <longitude>
        },
        "radius" : <radius in meters around the location>,
        "placetypes" : ["POI", "FREETIME", "EVENT", "WORK", "UNKNOWN"],
        "activity" : "still" or "walking" or "invehicle" or "unknown",
        "network" :
        {
            "wifi" : 
            {
                "isWifiConnected" : <boolean>,
                "wifiSsid" : "<a string containing the ssid>",
                "timestamp" : <unix timestamp in milliseconds>
            },
            "mobile" : 
            {
                "isMobileConnected" : <boolean>,
                "isMobileNetworkFast" : <boolean>,
                "mobileNetworkType" : "2G" or "3G" or "3.5G" or "4G",
                "timestamp" : <unix timestamp in milliseconds>
            },
            "timestamp" : <unix timestamp in milliseconds>
        },
        "noise" :
        {
            "sound_db_thresh" : <dB threshold>,
            "sound_rms_thresh" : <RMS threshold>
        }
    },
    "filesize" : <bytes>,
    "decisions" : 
    [
        {
            "isSpecific": <boolean>,
            "specificNodeId" : <node_uuid>,
            "selectedType" : "CLOUDLET",
            "minRadius" : <in km>,
            "maxRadius" : <in km>,
            "minBwUp" : <in MBit/s>,
            "minBwDown" : <in MBit/s>
        },
        ...
    ],
    "isGlobal" : 0,
    "storeMultiple" : <boolean>,
    "replicationFactor" : <integer>
    "delete": <boolean>
}
```

Explanation of the properties:

* __uuid__ : This should be a globally unique identifier, e.g. a UUID
* __name__ : A name for the rule which you can choose freely. Is displayed to the user in the demo app.
* __dateCreation__ :