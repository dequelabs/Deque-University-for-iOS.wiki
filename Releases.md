Below is a matrix of **supported Attest versions**. Any prior version is still available on the Build Server, and you are welcome to use it, but anything beyond simple questions will be very low priority and documentation may no longer apply.

| Release | XCode Versions           | Focus            |
|---------|--------------------------|------------------|
| [1.3.1](https://github.com/dequelabs/Deque-University-for-iOS/wiki/Releases#131)   | 9.0 - 10.0               | Xcode 10 Support |
| [1.3](https://github.com/dequelabs/Deque-University-for-iOS/wiki/Releases#13)      | 9.0 - 9.4.1              | Development Tools and Rule Improvements |
| [1.2.3](https://github.com/dequelabs/Deque-University-for-iOS/wiki/Releases#123)   | 9.0 - 9.3.1                | Performance      |
| [1.2.2](https://github.com/dequelabs/Deque-University-for-iOS/wiki/Releases#122)   | 9.0 - 9.3.1                | Xcode 9.3 Support and Audit Feature |
| [1.2.1](https://github.com/dequelabs/Deque-University-for-iOS/wiki/Releases#121)   | 9.0 - 9.2                | Easily switch to Full Version of Attest Framework |

## 1.3.1

The focus of this release was to add support for Xcode 10.0. Upgrading to this release is not important if you do not use Xcode 10.0.

### Improvements

- Added support for Xcode 10.0

## 1.3

The focus of this release was to better align our Rules with Deque's Philosophy, WCAG 2.1, and Apple iOS Guidelines. In addition, we added new features that make debugging and sharing accessibility issues with your team easier. Upgrading to this release is important if you use Xcode 9.4 or if you would like to use any of these new features.

### Fixes
- Significantly improved performance
- Removed False Positives with Modal Views
- Removed highlighting bug in `report/analyze.html` UI
- All API REST Endpoints are now formatted correctly as JSON
- Attest Framework shows correct version number in Info.plist

### Improvements
- Deprecated insignificant Rules, including:
    - A11y Hint
    - Overlap
    - Speakable Text
- Tweaked all Rules
- Added Xcode 9.4 support

### New Features
- Five new Rules:
    - Active Control Name
    - Colliding Controls
    - Colliding Views
    - Focusable Text
    - ImageView Name
- REST API Endpoint: `api/debug` -- helps you figure out which views are being scanned
- Ability to create and share Interactive Screenshots

## 1.2.3

The focus for this release was on performance issues and minor bugs. Upgrading to this release is not important if you are not experiencing issues with any of the below.

### Fixes
- Highlighting an issues does not work with more than one node.

### Improvements
- Fixed performance issues relating to use of the audit endpoint.

## 1.2.2

The focus for this release was on supporting Xcode 9.3 and creating an Audit Generator.

### New Feature
- Audit Generator Automated API and REST Endpoint

### Improvements
- Added support for Xcode 9.3

## 1.2.1

This release focuses on the ability to easily switch to the Full Version of Attest Framework.

### Fixes
- Color Contrast Rule not blending off-screen background colors properly

### Improvements
- Easily switch to Full Version of Attest Framework by changing repository path
- Renamed "Don't Intersect" Rule to "Overlap" Rule
- Added highlighting for `report/analyze.html` UI

### New Features
- Added Calabash Support
