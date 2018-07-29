# Documentation

* [Architecture Overview](#architecture-overview)
* [Interfaces](#interfaces)
* [Error Codes](#error-codes)

## Architecture Overview

![vStore Architecture](https://fileserver.tk.informatik.tu-darmstadt.de/JG/vstore/framework_architecture.png)

[TODO NICO] Ich glaube, die Grafik müssen wir in zweierlei Hinsicht anpassen: (Könntest du mir eine editierbare Version der Grafik schicken?)
1.)  "Aware" ersetzen durch etwas generischeres wie "Context Provider" 
2.)  Der neue zentrale K/V-Store muss rein. Im zuge dessen, würde es sinn machen das mit dem Block "Configuration File" zusammen zu legen?

The general architecture of vStore and its interfaces can be seem in the above figure. The main components of the framework are: 
* Context aggregator: 
* Rules: 
* Matching engine: 

To make it all work, you need the following things besides an instance of the framework:
* Configuration:
* Storage nodes: 
* Context providers: 


## Interfaces (Hier die interfaces nach außen beschreiben. Für context, store/get und die API zu den Storage Nodes)
### Application (store/get)
### Context providers
### Storage API

## Error Codes
* BASE_DIRECTORY_DOES_NOT_EXIST
  * 
* COPYING_INTO_FRAMEWORK_FAILED
  * 
* URI_SCHEME_NOT_SUPPORTED
  * 
* FILE_ALREADY_EXISTS
  * 
* PARAMETERS_MUST_NOT_BE_NULL
  * 
* USAGE_CONTEXT_MUST_NOT_BE_NULL
  * 
* REQUEST_NOT_STARTED
  * 
* CANNOT_FETCH_RULES
  * 
* DB_LOCAL_ERROR
  * 
* CONFIG_CONNECTION_FAILED
  * 
* CONFIG_DOWNLOAD_FAILED
  * 
* CONFIG_PARSE_ERROR
  * 
* FILE_NOT_FOUND
  * 
* MASTERPEER_WRONG_REPLY
  * 