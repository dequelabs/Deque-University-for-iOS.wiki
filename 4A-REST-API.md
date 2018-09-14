# Using the Attest iOS REST API 

You can view the same Attest results in many different formats using our REST API.

### Attach the Service to your Application

In order to use the REST API, you first have to [start the WorldSpace Attest HTTP Server](https://github.com/dequelabs/Deque-University-for-iOS/blob/b7fb50dcad933e2a45a7a5b99ea0f7f1474bb8b8/DequeUniversityForIOS/AppDelegate.swift#L21) in your AppDelegate file.

### Connect to your Device

Ensure you can connect to the TCP Port on your device. In a default configuration the link would look something like this:

`http://localhost:48485/pick_endpoint_below`

### Apple iOS Simulator vs Device

Connecting to a simulator requires no extra effort. A local host connection to services on your simulator is automatically created. **For Devices** you will need to utilize a utility like iProxy, to forward ports from your device to your browser.

### Trial Version
Many REST Endpoints are only available in the full version of the Attest Framework. Endpoints that only work in the full version are marked as such. To learn more about upgrading to the full version, please visit [Deque's website](https://www.deque.com), or if you're already an Enterprise Customer, speak with an Engagement Manger about getting full access.

## REST API Documentation

### [/api/audit_results](https://rawgit.com/dequelabs/Deque-University-for-iOS/master/docs/audit_example.json) * Retrieving Accessibility Report as Flat JSON Structure

Attest can return results in many different formats after doing an accessibility analysis of the current screen. You can use this REST endpoint to retrieve the results in a flat JSON structure.

#### Totals
`Totals` gives a summary of analysis results, by Rule. Each Rule summary is indexed by its RuleId, and has three attributes:
- **incompletes**: total number of views that could not be analyzed by this Rule
- **violations**: total number of views that failed this Rule
- **passes**: total number of views that passed this Rule

#### Audit Entries
`Audit Entries` lists all of the accessibility violations found within the current state of your app. If no violations are present in the summary, there will be no violations in this array (will return empty). Each violation has certain attributes:
- **impact**: how much of an accessibility concern this violation is (MINOR to CRITICAL)
- **accessibilityIdentifier**: the accessibilityIdentifier of the failing View. Attest automatically assigns an Id to a View is no accessibilityIdentifier is present
- **view**: the View's description
- **tags**: any tags that this violation has. Indicates what technologies are affected by this accessibility issue, and the type of violation (WCAG 2.1, Platform Guideline, or Best Practice)

Additionally, any information that the Rule used about the View will be displayed here, as custom attributes. 

#### Example
```
{
    "Totals" : {
        "<Rule Id>" : {
            "incompletes" : #,
            "passes" : #,
            "violations" : #
        }
        ...
    },
    "Audit Entries" : [
        {
            "accessibilityIdentifier" : "<AccessibilityIdentifier>",
            "view" : "<View>",
            "Class Name" : "<Class Name>",
            "impact" : "IMPACT_TYPE",
            "tags" : [
                <TAGS>
            ]
            <Additional Information>
        },
        ...
    ]
}
```

### /api/axe_results - Retrieving Accessibility Report as Axe Structure
[http://localhost:48485/api/axe_results](http://localhost:48485/api/axe_results)

This REST Endpoint will run Attest on the current screen of your app and return results in the aXe Result format. More information about the aXe Result format can be found [here](https://github.com/dequelabs/axe-core/blob/develop/doc/API.md#section-2-api-reference).

### /api/debug - * Retrieving Information about On-Screen View Hierarchy
[http://localhost:48485/api/debug](http://localhost:48485/api/dubug)

Attest runs its Rule engine only on the top-most View Controller currently on-screen to avoid false positives with some of our Rules. You can use this REST endpoint to understand which View Controller is being analyzed, and what Views are scanned by Attest.

`/api/debug/` grabs the hierarchy of the application's current views and displays it as JSON. There are two main JSON objects that it returns:
- **Hierarchy**: the current View Controller hierarchy
- **CurrentlyAnalyzedView**: the View hierarchy of the top-most View Controller

Each object contains several attributes that are described in detail below.

#### Hierarchy
`Hierarchy` displays the current View Controller hierarchy of your application. Each View Controller is represented by one JSON object with a few attributes, detailed below. 

- **className:** The View Controller's class name
- **title:** the View Controller's title (optional)
- **presentedViewController:** a JSON object of the modal View Controller (optional)
- **restorationIdentifier:** the restoration identifier of the View Controller (optional)
- **childViewControllers:** an array of JSON objects, where each object represents another View Controller (optional)

Note that, while `Hierarchy` will return only one JSON object (representing the Root View Controller), this object may contain several more objects due to the root View Controller having child View Controllers.

#### CurrentlyAnalyzedView
`CurrentlyAnalayzedView` displays the current View hierarchy *only* for the top-most View Controller of your application. This hierarchy is the list of Views that will be analyzed by Attest for your application's current screen state. Each View is represented by one JSON object and has the attributes detailed below.

- **class:** The View's class
- **frame:** The View's frame, in on-screen coordinates
- **text:** The View's text (optional)
- **backgroundColor:** the View's background color (optional)
- **subviews:** An array of JSON objects, where each object represents a subview of this View (optional)

Similar to `Hierarchy`, `CurrentlyAnalayzedView` also contains only one JSON object, representing the root View of the top-most View Controller. This object will contain several more objects due to the root View having multiple subviews.

#### Example
```
{
  "Hierarchy" : {
    "className" : "AppName.ViewControllerClass",
    "childViewControllers" : [
      {
        "className" : "AppName.CustomViewControllerClass",
        "title" : ""
      }
    ]
  },
  "CurrentlyAnalyzedView" : {
    "view" : {
      "class" : "UIView",
      "subviews" : [
         <More View Objects>
      ],
      "frame" : "(0.0, 0.0, 375.0, 667.0)",
      "background color" : "UIExtendedGrayColorSpace 1 1"
    },
    "className" : "AppName.CustomViewController",
    "title" : ""
  }
}
```

### /api/hierarchy/ - * Retrieve the View Hierarchy as XML
`/api/hierarchy` grabs the application's root View and returns XML based on the view hierarchy.

Each XML object may have many attributes. All possible attributes are listed below.
- **Class Name**: View's class type
- **accessibilityIdentifier**: accessibility identifier of the View -- Attest automatically adds an accessibilityIdentifier if one does not exist
- **isAccessibilityElement**: `true` if View is marked as an accessibilityElement; `false` otherwise
- **frame**: View's bounds, in on-screen coordinates
- **backgroundColor**: View's background color, as a hex code
- **text**: any text the View has (optional)

####Example
```XML
<UIWindow accessibilityIdentifier="DequeAddedID_0" isAccessibilityElement="false" frame="(0.0, 0.0, 320.0, 568.0)" backgroundColor="#ff000000" style="position: fixed; left: 0.0%; top: 0.0%; width: 100.0%; height: 100.0%">
    <UIView accessibilityIdentifier="DequeAddedID_1" isAccessibilityElement="false" frame="(0.0, 0.0, 320.0, 568.0)" backgroundColor="#ffffffff" style="position: fixed; left: 0.0%; top: 0.0%; width: 100.0%; height: 100.0%">
        <UILabel accessibilityIdentifier="DequeAddedID_2" isAccessibilityElement="true" frame="(139.0, 50.0, 42.0, 20.5)" backgroundColor="#00000000" text="Label" textColor="#ff000000" class=talkback style="position: fixed; left: 43.4%; top: 8.8%; width: 13.1%; height: 3.6%">
        </UILabel>
    </UIView>
</UIWindow>
```
### /api/highlight/* - Highlight a View in Your Application
[http://localhost:48485/api/highlight/*](http://localhost:48485/api/highlight/*)

Attest has the capability of highlighting accessibility violations in your application while running Integrated tests. An example of this can be found [here](https://github.com/dequelabs/Deque-University-for-iOS/blob/b7fb50dcad933e2a45a7a5b99ea0f7f1474bb8b8/DequeUniversityForIOSUITests/DemoUITest.swift#L35).

`/api/highlight/*` puts a colorful border around the view with the matching accessibility identifier. If it cannot find a view with a matching id, it does nothing. It returns an empty JSON object. Use `/api/remove_highlight` to remove the highlight added.

#### Parameters
- id: the accessibilityIdentifier of the view on-screen.

#### Example
Visiting [http://localhost:48485/api/highlight/PoorBackgroundAlpha_ColorContrast](http://localhost:48485/api/highlight/PoorBackgroundAlpha_ColorContrast) in the Color Contrast demo will highlight the second example of poor Color Contrast.

### /api/remove_highlight - Remove All Highlighting Currently On-Screen
Use `/api/remove_highlight` after using `/api/highlight/` to remove the highlight added to your application. This REST endpoint searches for and removes the first instance of a highlight on a view. It returns an empty JSON object.

#### Example
Visiting [http://localhost:48485/api/remove_highlight](http://localhost:48485/api/remove_highlight) after highlighting using `/api/highlight/` will remove the highlight from a view.

An example can also be found [here](https://github.com/dequelabs/Deque-University-for-iOS/blob/b7fb50dcad933e2a45a7a5b99ea0f7f1474bb8b8/DequeUniversityForIOSUITests/DemoUITest.swift#L52).

### /api/screenshot.html - * Explore the View Hierarchy Interactively
This REST endpoint gives you access to powerful Accessibility debugging tools in one HTML file.

#### Screenshot
`/api/screenshot.html` captures the current screen of your application and will display it in the browser window.

#### Interactive
You can interact with this screenshot in multiple ways! You can explore the View hierarchy by
- opening your [browser's dev tools](https://support.airtable.com/hc/en-us/articles/232313848-How-to-open-the-developer-console)
- resizing the viewport so the image is the appropriate size
- explore the hierarchy of your application in the DevTools Elements panel

You can also see which views are Accessibility Focusable by simply exploring the screenshot! Accessibility Focusable views will be highlighted as you explore.

#### Easily Distributable
You can export and save this HTML file and reference it even after the application is closed. The screenshot and all debugging tools will still be available!

#### Example
You can try it out with this [example](https://cdn.rawgit.com/dequelabs/Deque-University-for-iOS/708e1896/screenshots/screenshot.html)!