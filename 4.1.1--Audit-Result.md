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