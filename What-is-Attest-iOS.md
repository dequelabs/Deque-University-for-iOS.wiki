Attest is an iOS Framework that provides access to a suite accessibility utilities, including 

* Deque's native iOS Analysis Engine
* Automated API for testing Integration
* Powerful Accessibility Debugging Tools

There are two primary ways you can utilize Attest in your application.

## An Embedded HTTP Service

Embed the framework into **debug builds** of your application to gain access to Accessibility Reports in browser. Simply hit our service on your device and gain access to Accessibility Reports, Screenshots, and XML hierarchy of the current state of your application in Browser. 

<p align="center">
<a href="https://rawgit.com/dequelabs/Deque-University-for-iOS/master/screenshots/attest_manual_arch_diagram.png">
  <img src="https://rawgit.com/dequelabs/Deque-University-for-iOS/master/screenshots/attest_manual_arch_diagram.png" width="500" alt="Side By side menu and Color Contrast example.">
</a>
</p>

## An Accessibility Analysis Framework

Add our Framework to your existing test process. Access our Automated API and analyze your application for Accessibility simply by adding:

`Attest.that(someRootView).isAccessible()`

into your existing test cases each time you're curious about the state of that view's, or that view's childrens', Accessibility.

<p align="center">
<a href="https://rawgit.com/dequelabs/Deque-University-for-iOS/master/screenshots/attest_api_arch_diagram.png">
  <img src="https://rawgit.com/dequelabs/Deque-University-for-iOS/master/screenshots/attest_api_arch_diagram.png" width="250" alt="Side By side menu and Color Contrast example.">
</a>
</p>