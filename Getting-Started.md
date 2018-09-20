### Dependencies
* Xcode 9.0+
* A [free](https://accessibility.deque.com/ios-accessibility-testing-free-trial) or [enterprise](http://agora.dequecloud.com/artifactory/webapp/#/login) API Key
* Firewall that does not block agora.dequecloud.com
* Clone the [Deque University for iOS](https://github.com/dequelabs/Deque-University-for-iOS) Demo Application

### Bash Profile Setup
WorldSpace for iOS is a Swift framework. Most of the features are also designed to work in Objective-C. Link to it like you would any other framework. In order to build the demo application, you will need to add the following environment variables to your .bash_profile.

```bash
export DEQUE_ANON_APIKEY=YOUR_API_KEY
export DEQUE_ATTEST_IOS_VERSION=1.2.2
```
We have taken care of the rest of the linking for you. How we set up our project can serve as a reference for your own projects, or you may elect to utilize your own internal dependency management system.

NOTE: Check out the [list of releases](https://github.com/dequelabs/Worldspace-for-iOS) for more information.

### Run the Application

Once your bash profile is set up, you should be able to build and run the application. 

* Click run utilizing an iOS Simulator Target
* Wait for the simulator to open the application
* Observe: The accessibility inspector is started for you! (See Known Issues)
* Within the Application select one of the Demos 

NOTE: One of the "Contrast..." Demos is recommended if your using the free trial version.

### Viewing Analysis Results

Once your within the context of one of our examples, visit:

> [http://localhost:48485/report/analyze.html](http://localhost:48485/report/analyze.html)

in your browser. This should bring up a simple UI console allowing you to analyze the application in its current view state.