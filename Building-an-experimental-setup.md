This page gives an overview of how to setup an experimental setup or "testbed", consisting of

* Android smartphones using the [AWARE framework](http://www.awareframework.com/) as context provider and our demo application [vstore-android-filebox](https://github.com/Telecooperation/vstore-android-filebox)
* Raspberry Pis as storage nodes
* One Raspberry Pi which acts as the master node.

## Setting up the storage nodes

### Installation
1. Setup a Raspberry Pi with the Raspbian OS (for help see the [official documentation](https://www.raspberrypi.org/documentation/setup/))
2. The general setup instructions of a storage node environment (node.js, MongoDB) can be found in the README of the [vstore-node repository](https://github.com/Telecooperation/vstore-node).

### Configuration 
Now each storage node has to be configured on its own. This happens in the first two lines of the file [app.js](https://github.com/Telecooperation/vstore-node/blob/master/app.js).

You need to define
* The listening port of the server
* The type of the storage node. Possible types are `CLOUDLET`, `GATEWAY`, `CORENET`, `CLOUD` or `PRIVATE_NODE`.

That's it. Now you can run the storage node by typing `node app.js`.


## Setting up the storage nodes

For installation and configuration of the master node, see the README of the [vstore-master repository](https://github.com/Telecooperation/vstore-master).


## Setting up the software on an Android device

### Installation
Installation of the software on Android requires the following steps:

1. Install the [AWARE framework core](http://jenkins.awareframework.com/job/com.aware.phone/)
2. Install the AWARE plugins 
   * [Google Fused Location](http://jenkins.awareframework.com/job/com.aware.plugin.google.fused_location/)
   * [Google Activity Recognition](http://jenkins.awareframework.com/job/com.aware.plugin.google.activity_recognition/)
   * [AWARE Ambient Noise](http://jenkins.awareframework.com/job/com.aware.plugin.ambient_noise/)

3. Install our demo application [vstore-android-filebox](https://github.com/Telecooperation/vstore-android-filebox). Currently, this has to be done via Android Studio.
Please change the URL of the vStore master in the [`Application`](https://github.com/Telecooperation/vstore-android-filebox/blob/master/app/src/main/java/vstore/android_filebox/Application.java#L45) class in the package `vstore.android_filebox`.

__Important:__ Make sure that the address is correct. Otherwise, no rules and storage node information can be fetched.

Then press `Run` to install the application on the device.

### Run it
Now open the AWARE application on the phone and ensure, that all three plugins are activated.
Then open the vStore application. On first startup, it will fetch the global configuration from the master node. 