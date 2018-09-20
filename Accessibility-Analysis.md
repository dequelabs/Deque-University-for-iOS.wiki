The Attest Service allows you to do automated analysis of the current state of your application, by connecting to a Service running along side your application. Each report comes with:

* A list of Violations and Potential Review Items
* Details of the Views associated with each violation.
* Remediation advice for each violation.

<p align="center">
<a href="https://cdn.rawgit.com/dequelabs/Deque-University-for-iOS/5dd36d32/screenshots/Attest_demo.png">
  <img src="https://cdn.rawgit.com/dequelabs/Deque-University-for-iOS/5dd36d32/screenshots/Attest_demo.png" width="800" alt="Screenshot of an emulator next to Attest Results display in browser.">
</a>
</p>

## Exploring Accessibility Results
### First

* Ensure the Attest Service is attached to your application.
* Ensure your browser has access to your Mobile Device/Emulator.
* In your Application visit the view you want and keep your device active.

### Then

* Visit `http://localhost:48485/report/analyze.html` in your browser.
