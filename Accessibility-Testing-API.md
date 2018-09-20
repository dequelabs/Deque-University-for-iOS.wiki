The same results you view in the web browser can be found by integrating the library into your automated test suite. Our automated API features a simple grammar, that will feel natural, and allow you to:

* Control when tests are run on which Views.
* Filter out violations you don't have time to fix yet.
* Highlight errors and capture screenshots within CI and CD Environments.

<p align="center">
<a href="https://rawgit.com/dequelabs/Deque-University-for-iOS/master/screenshots/attest_api_arch_diagram.png">
  <img src="https://rawgit.com/dequelabs/Deque-University-for-iOS/master/screenshots/attest_api_arch_diagram.png" width="250" alt="Side By side menu and Color Contrast example.">
</a>
</p>

## Unit Testing

Unit testing with the Attest IOS Framework is easy! Not only does this allow you to automate your accessibility testing, it means that the library does not get built into your production code! 

[A simple Accessibility Test](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSAppTests/SimpleTest.swift)

[Ignore Specific Violations](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSAppTests/IgnoreViolations.swift)

[Custom Rules](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSAppTests/CustomRules.swift)

## UI Instrumented Testing

UI Instrumented Testing is fundamentally different from Unit Testing. Essentially, Instrumented Testing automates the process of a user visiting the views of an application and clicking analyze to fetch browser results.

First [start the WorldSpace HTTP Server](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSApp/AppDelegate.swift) in your AppDelegate file.

Then, follow the examples below to create UI Instrumented Tests with the Attest IOS Framework.

[A simple Accessibility Test](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSAppUITests/SimpleUITest.swift)

[Ignore Specific Violations](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/AttestiOSAppUITests/IgnoreViolationsUITest.swift)

[Highlight Violations During Instrumented Tests](https://github.com/dequelabs/Worldspace-for-iOS/blob/Calabash_Support/AttestiOSAppUITests/DemoUITest.swift)