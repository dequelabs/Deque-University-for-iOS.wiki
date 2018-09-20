# HTTP Service Documentation

When you attach Attest you get access to a service that allows you to fetch information about the state of your application at run time. Below are the different ways to interact with this service. In order to load a given endpoint, simply add the path to the end of the URL to your device, for example:

http://localhost:48485/api/axe_results

We will provide a link to TRY ON YOUR DEVICE in each example. Assuming you have used the default configuration, and your device and service is connected, these links should work fine.

### Ensure That
* Your Emulator is On
* The Attest Service is Attached (See Docs)
* Your application is Running

## [/api/screenshot.html](https://raw.githubusercontent.com/dequelabs/Deque-University-for-iOS/master/screenshots/Attest_XML.png) - Explore the View Hierarchy Interactively
This REST endpoint gives you access to powerful Accessibility debugging tools in one HTML file.

### Get Screenshots of your Application At Runtime

Grabbing screenshots isn't new, but getting them in your browser feels very natural, especially for those without Xcode.

### Export and Save for Simple Collaboration

Save the generated HTML and share it with your development teams, saving time in having to provide complicated reproduction instructions for difficult to reproduce bugs.

<p align="center">
  <a href="https://rawgit.com/dequelabs/Deque-University-for-iOS/master/screenshots/Attest_XML.png">
    <img src="https://rawgit.com/dequelabs/Deque-University-for-iOS/master/screenshots/Attest_XML.png" width="1000" alt="Mobile App Screenshot next to the iOS Accessibility View Hierarchy.">
  </a>
</p>

[TRY ON YOUR DEVICE](http://localhost:48485/api/screenshot.html) **Full Version Only**

### TRY IT OUT
- Open your Browsers DevTools (Ex: CMD + ALT + I on Mac and Chrome)
- Enable your browsers ability to emulate a mobile device.
- Open the link below.
- Explore the hiearchy of our application in DevTools Elements panel.

[A sample screen capture from Deque University for iOS.](https://cdn.rawgit.com/dequelabs/Deque-University-for-iOS/708e1896/screenshots/screenshot.html)

## [/api/audit_results](https://rawgit.com/dequelabs/Deque-University-for-iOS/master/docs/audit_example.json) - Accessibility Report as Flat JSON Structure

Attest can return results in many different formats after doing an accessibility analysis of the current screen. You can use this REST endpoint to retrieve the results in a flat JSON structure.

[TRY ON YOUR DEVICE](http://localhost:48485/api/audit_results) **Full Version Only**

### Totals
`Totals` gives a summary of analysis results, by Rule. Each Rule summary is indexed by its RuleId, and has three attributes:
- **incompletes**: total number of views that could not be analyzed by this Rule
- **violations**: total number of views that failed this Rule
- **passes**: total number of views that passed this Rule

### Audit Entries
`Audit Entries` lists all of the accessibility violations found within the current state of your app. If no violations are present in the summary, there will be no violations in this array (will return empty). Each violation has certain attributes:
- **impact**: how much of an accessibility concern this violation is (MINOR to CRITICAL)
- **accessibilityIdentifier**: the accessibilityIdentifier of the failing View. Attest automatically assigns an Id to a View is no accessibilityIdentifier is present
- **view**: the View's description
- **tags**: any tags that this violation has. Indicates what technologies are affected by this accessibility issue, and the type of violation (WCAG 2.1, Platform Guideline, or Best Practice)

Additionally, any information that the Rule used about the View will be displayed here, as custom attributes. 

## [/api/axe_results](https://rawgit.com/dequelabs/Deque-University-for-iOS/master/docs/axe_results.json) -Accessibility Report as Axe Structure

This REST Endpoint will run Attest on the current screen of your app and return results in the aXe Result format. More information about the aXe Result format can be found [here](https://github.com/dequelabs/axe-core/blob/develop/doc/API.md#section-2-api-reference).

[TRY ON YOUR DEVICE](http://localhost:48485/api/axe_results)

## [/api/debug](https://rawgit.com/dequelabs/Deque-University-for-iOS/master/docs/debug.json) - Information about On-Screen View Hierarchy

Attest runs its Rule engine only on the top-most View Controller currently on-screen to avoid false positives with some of our Rules. You can use this REST endpoint to understand which View Controller is being analyzed, and what Views are scanned by Attest.

[TRY ON YOUR DEVICE](http://localhost:48485/api/debug) **Full Version Only**

### Totals
`Totals` gives a summary of analysis results, by Rule. Each Rule summary is indexed by its RuleId, and has three attributes:
- **incompletes**: total number of views that could not be analyzed by this Rule
- **violations**: total number of views that failed this Rule
- **passes**: total number of views that passed this Rule

### Audit Entries
`Audit Entries` lists all of the accessibility violations found within the current state of your app. If no violations are present in the summary, there will be no violations in this array (will return empty). Each violation has certain attributes:
- **impact**: how much of an accessibility concern this violation is (MINOR to CRITICAL)
- **accessibilityIdentifier**: the accessibilityIdentifier of the failing View. Attest automatically assigns an Id to a View is no accessibilityIdentifier is present
- **view**: the View's description
- **tags**: any tags that this violation has. Indicates what technologies are affected by this accessibility issue, and the type of violation (WCAG 2.1, Platform Guideline, or Best Practice)

Additionally, any information that the Rule used about the View will be displayed here, as custom attributes. 