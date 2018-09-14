The same results you view in the web browser can be found by integrating the library into your automated test suite. 

### Unit Testing

Unit testing with the Attest IOS Framework is easy! Not only does this allow you to automate your accessibility testing, it means that the library does not get built into your production code! 

[A simple Accessibility Test](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSAppTests/SimpleTest.swift)

[Ignore Specific Violations](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSAppTests/IgnoreViolations.swift)

[Custom Rules](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSAppTests/CustomRules.swift)

### UI Instrumented Testing

UI Instrumented Testing is fundamentally different from Unit Testing. Essentially, Instrumented Testing automates the process of a user visiting the views of an application and clicking analyze to fetch browser results.

First [start the WorldSpace HTTP Server](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSApp/AppDelegate.swift) in your AppDelegate file.

Then, follow the examples below to create UI Instrumented Tests with the Attest IOS Framework.

[A simple Accessibility Test](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSAppUITests/SimpleUITest.swift)

[Ignore Specific Violations](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSAppUITests/IgnoreViolationsUITest.swift)

[Highlight Violations During Instrumented Tests](https://github.com/dequelabs/Worldspace-for-iOS/blob/Calabash_Support/AttestiOSAppUITests/DemoUITest.swift)