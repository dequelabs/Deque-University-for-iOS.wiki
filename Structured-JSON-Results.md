Our HTTP Service allows you to access Structured JSON Results of analysis. This allows you to

* Easily build your own HTML Reports
* Integrate Accessibility Testing into 3rd Party Automation Frameworks
* Consume Structured JSON Results in any other creative way you think of!

### In Order to Access these Endpoints Ensure
* The service is connected to your application.
* You have the correct URL and Port Number
* Your application is active and the screen you want to analyze is showing.

## Accessibility Report as Axe Structure - [/api/axe_results](https://rawgit.com/dequelabs/Deque-University-for-iOS/master/docs/axe_results.json)

This REST Endpoint will run Attest on the current screen of your app and return results in the aXe Result format. More information about the aXe Result format can be found [here](https://github.com/dequelabs/axe-core/blob/develop/doc/API.md#section-2-api-reference).

[TRY ON YOUR DEVICE](http://localhost:48485/api/axe_results)

## Information about On-Screen View Hierarchy - [/api/debug](https://rawgit.com/dequelabs/Deque-University-for-iOS/master/docs/debug.json)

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