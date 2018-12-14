The Attest.framework is an iOS Framework. This project fetches and places this Framework directly into your project. 

> Main Project Navigation > Deque-University-For-iOS > Attest.framework

You can also incorporate our "CurlFramework" shell script into your build process. An example of how to do this can be found in the **Build Phases** for the AttestiOSApp target.

Once you have access to the Framework from within your project, either by copying the one fetched by this project or by utilizing our curl script, you integrate Attest just like any other third party library. 

## Link Framework
Here is [an excellent tutorial](https://www.raywenderlich.com/126365/ios-frameworks-tutorial) on the anatomy of frameworks and how to incorporate them into your own projects.

Confirm the Following in Build Phases

* Attest.framework is listed under Link Binary With Libraries
* Attest.framework is listed under Embed Frameworks in the Frameworks Destination

### Hybrid Apps
The Analysis Framework is built for use with any type of view structure. Though, each Hybrid App Toolkit will have its own challenges as far as linking to third party libraries. For example, for React Native applications the steps would look like:

1. Ensure your application is [ejected](https://github.com/react-community/create-react-native-app/blob/master/react-native-scripts/template/README.md#ejecting-from-create-react-native-app).
2. Your application should have an Xcode workspace.  Open this workspace in Xcode and add the Attest Framework as you would any other framework. 

More generally, follow your Hybrid Framework's documentation for integrating Third Party iOS Frameworks.

## Start the Service

Once you have successfully linked to the framework you need to [start the service](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSApp/AppDelegate.swift). It is this service that you can utilize to fetch Accessibility results.

With the service started you should be able to fetch results the same way you did from our demo application. See Getting Started.

## Avoid Running in Production

Running HTTP Services in production may not be ideal for some applications. Avoiding having the service run in production is trivial:

```
#if DEBUG
    Attest.startHTTPServer(AppDelegate.HTTP_PORT_NUMBER)
#endif
```
