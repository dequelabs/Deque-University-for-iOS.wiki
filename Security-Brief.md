Attest iOS is an iOS Framework. It is designed to be built into the **debug build** of iOS Applications and provide debugging information. The information provided is only accessible via **USB connection** or direct **local TCP** access.

### Local to Development Environment

There is no central server for information collection. Everything our library does can be accomplished within the local environment. What you decide to do with this information is up to you, but our framework requires no external connections and does not ship data anywhere.

### Device and Client Communication

When the framework is connected the applications ends up starting a minimalist REST Server. We use this to communicate back and forth with the desktop client. 

### App Store Submission

Ensure that our framework does not end up in your production builds, only attach it to the debug builds of your application. The App Store should deny it if it ends up being left in accidentally.

### Screen content

Our framework does get access to on screen contents and ability to create screenshots. We do not collect or share this information with anyone.