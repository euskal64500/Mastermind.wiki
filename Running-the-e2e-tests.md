E2e tests are implemented with appium and webdriverio, webdriverio begin the test framework/runner and appium the interface with the simulator/phone.

- Build the app for iphone

```bash
npm run build:ios-sim:qa
```
In qa mode, the code to guess is set to blue / pink / gold / green, and not randomly generated. 

- to start the e2e tests, enter the command:

```bash
npm run e2e
```
webdriverio will launch Appium which automatically start the simulator, install the app. The tests will then run.


