# Getting Started

The library structure is separeted in two modules to keep the boilerplate code needed to communicate with the server
away from the view customization and the messages threatment.

### core module 

The core module is responsible to deal with all the Push platform communication.

### fcm-channel module


The **fcm-channel** module provide access to the chat view implementation and customization. It also provides a concise
list of methods to handle sending and receiving messages.


# Download
Step 1: Add it in your root build.gradle at the end of repositories:

    allprojects {
        repositories {
            ...
        maven { url 'https://jitpack.io' }
        }
    }
Step 2: Add the dependency and GMS plugin to your app build.gradle

    dependencies {
        compile 'com.github.push-flow.fcm-channel-android:fcm-channel:LATEST-VERSION'
    }

    apply plugin: 'com.google.gms.google-services'

