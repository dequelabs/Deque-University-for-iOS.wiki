As an Attest Enterprise Customer you gain access to the full version of the product. The full version's API is identical to the free version, it just supplies all descriptions and additional features. Upgrading to the full version is as simple as replacing your current Attest.framework file, with the full Attest.framework file. You can get access to this in the following ways:

### Using the Curl Script

If you are currently using or would like to use our [Curl Script](https://github.com/dequelabs/Worldspace-for-iOS/blob/master/Scripts/CurlFramework.sh), follow the steps below:

1. Retrieve your API key from [Deque's Artifactory](http://agora.dequecloud.com/artifactory/webapp/#/login).

2. Export this API Key into your .bash_profile:

```bash
export DEQUE_ANON_APIKEY=YOUR_ARTIFACTORY_API_KEY
```

3. Change the curl path to fetch from Attest-iOS instead of AttestIOSFree

4. Clean your current project, remove the old Attest IOS framework, and build. 

5. Ensure it has fetched the new version.

### Manually Download Artifact

If you would like to drag the Attest Framework into your work environment, follow the steps below:

1. Login to Deque's Artifactory with your Deque account information.

2. From here, you should be able to access [this link](https://agora.dequecloud.com/artifactory/webapp/#/artifacts/browse/tree/General/Attest-iOS/framework).

3. Select the XCode Version that you use. If your XCode version is not listed, please add a Github Issue on this repository, and we will do our best to support this version.

4. Select the latest release of the Attest Framework. The list of releases can be found [here](https://github.com/dequelabs/Worldspace-for-iOS/releases).

    NOTE: the framework version labeled "master" is in development. We do not recommend using it and cannot guarantee complete functionality.

4. Select Download on the top right of the zip file, and download as usual.

4. Un-zip the artifact once it has completed its download.

5. Clean your project, delete the old framework, and install the new one as you would any framework.
