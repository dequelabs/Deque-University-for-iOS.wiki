You can use any external testing tool to ensure that your app is accessible. By utilizing our Rest Endpoints, third party automation frameworks like **Calabash** can get access to structured Accessibility results. These can then be parsed and utilized in **Gherkin** Step Definitions.

NOTE: This code is not automatically tested with our CI Server, so it may be out-of-date at any point in time.

## Test Using Calabash
In XCode, build the "DequeUniversityForIOS-cal" target for the simulator device that Calabash will use (iPhone 7 is default for Calabash).

Next, run Calabash as you normally would.  If it hangs the first time you run it, exit out of Calabash and try again.

[See an example of a Feature file using Attest here](https://github.com/dequelabs/Deque-University-for-iOS/blob/master/features/AttestExample.feature)

[See the Attest Calabash Step file here](https://github.com/dequelabs/Deque-University-for-iOS/blob/master/features/steps/Attest.rb)