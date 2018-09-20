Analyze your application at run time to avoid missing accessibility problems caused by complex code interactions. Attaching our HTTP Service to debug builds of your application provides access to some powerful debugging and accessibility analysis tools, that help you debug the run time state of your application. You get access to:

* Accessibility Analysis of your current view.
* Screenshots with XML Hierarchy for debugging.
* JSON REST API for accessing results from test automation frameworks.

<p align="center">
<a href="https://rawgit.com/dequelabs/Deque-University-for-iOS/master/screenshots/attest_manual_arch_diagram.png">
  <img src="https://rawgit.com/dequelabs/Deque-University-for-iOS/master/screenshots/attest_manual_arch_diagram.png" width="500" alt="Side By side menu and Color Contrast example.">
</a>
</p>

### Attach the Service to your Application

In order to use the HTTP Service, you first have to [attach the WorldSpace Attest HTTP Server to your application](https://github.com/dequelabs/Deque-University-for-iOS/blob/b7fb50dcad933e2a45a7a5b99ea0f7f1474bb8b8/DequeUniversityForIOS/AppDelegate.swift#L21).

### Connect to your Device

Ensure you can connect to the TCP Port on your device. In a default configuration the link would look something like this:

`http://localhost:48485/see_endpoints_documentation`

### Apple iOS Simulator vs Device

Connecting to a simulator requires no extra effort. A local host connection to services on your simulator is automatically created. **For Devices** you will need to utilize a utility like iProxy, to forward ports from your device to your browser.

### Trial Version
Many REST Endpoints are only available in the full version of the Attest Framework. Endpoints that only work in the full version are marked as such. To learn more about upgrading to the full version, please visit [Deque's website](https://www.deque.com), or if you're already an Enterprise Customer, speak with an Engagement Manger about getting full access.


