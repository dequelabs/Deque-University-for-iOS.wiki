# Attest iOS Framework Documentation

This Wiki is THE BEST source of documentation for Deque's Attest for iOS Accessibility framework. The Deque University App provides a series of demos that show basic accessibility issues and how Attest can help you identify and fix these issues. When this project builds it will fetch a (free or full) version of the Attest.framework. In order to do so you will need an API Key. See Getting Started for more information.

The free version provides full access to our Color Contrast analysis rule and the total number of violations found. However, details for the rest of the rules is hidden. [Contact a Deque representative](https://www.deque.com/company/contact/) if you are interested in licensing the full version of the product.

## What is Attest for iOS??

Attest is an iOS Framework that provides access to a suite accessibility utilities, including 

* Deque's native iOS Analysis Engine
* Automated API for testing Integration
* Powerful Accessibility Debugging Tools

There are two primary ways you can utlize Attest in your application.

## Using Attest iOS 
### As an Embedded Service at Run Time

Embed the framework into **debug builds** of your application to gain access to Accessibility Reports in browser. Simply hit our service on your device and gain access to Accessibility Reports, Screenshots, and XML hierarchy of the current state of your application in Browser. [Check out the REST API and different debugging endpoints.](https://github.com/dequelabs/Deque-University-for-iOS/wiki/4a-REST-API)

<p align="center">
  <img src="https://rawgit.com/dequelabs/Deque-University-for-iOS/master/screenshots/attest_manual_arch_diagram.png" width="500" alt="Side By side menu and Color Contrast example.">
</p>

### Alongside Your Existing UI/Unit Tests

Add our Framework to your existing test process. Access our Automated API and analyze your application for Accessibility simply by adding:

`Attest.that(someRootView).isAccessible()`

into your existing test cases each time you're curious about the state of that view's, or that view's childrens', Accessibility.

<p align="center">
  <img src="https://rawgit.com/dequelabs/Deque-University-for-iOS/master/screenshots/attest_api_arch_diagram.png" width="250" alt="Side By side menu and Color Contrast example.">
</p>