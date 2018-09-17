This endpoint grabs the hierarchy of the application's current views and displays it as JSON. There are two main JSON objects that it returns:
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
