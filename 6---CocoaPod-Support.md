You can use private Cocoapods to ease the process of retrieving the Attest Framework.
Below we have provided a Podspec template for your use.  Change the variables FRAMEWORK_VERSION and XCODE_VERSION to match your needs.  Attest Framework version numbers can be found [here](https://github.com/dequelabs/Worldspace-for-iOS/releases).
```ruby
Pod::Spec.new do |s|
  s.name = "Attest"
  s.version = FRAMEWORK_VERSION
  s.summary = "A native iOS Framework that helps find accessibility issues in your mobile app."
  s.homepage = "https://github.com/dequelabs/Worldspace-for-iOS"
  s.author = "Deque Systems, Inc" 
  s.platform = :ios, "11.0"
  s.source = { :http => "https://agora.dequecloud.com/artifactory/AttestIOSFree/framework/XCODE_VERSION/Attest.framework-#{s.version}.zip" }
  s.static_framework = true
  s.vendored_frameworks = 'Attest.framework'
  s.license = {  }
end
```
In addition, you will also need to create a .netrc file to properly obtain the Attest Framework. A template for the .netrc file is provided below. Change the USERNAME variable to be your Agora username, and the DEQUE_ANON_APIKEY to be the API key that you were emailed. 
```bash
machine agora.dequecloud.com
  login USERNAME
  password DEQUE_ANON_APIKEY
```