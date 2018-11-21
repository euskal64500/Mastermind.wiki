E2e tests are implemented with appium and webdriverio, webdriverio begin the test framework/runner and appium the interface with the simulator/phone.

- Install the appium desktop

https://github.com/appium/appium-desktop/releases/tag/v1.8.2

- Open the appium desktop and start the appium server

- Build the app for iphone

```bash
npm run build:ios-sim
```

- Close any open (also called booted) ios simulators

- to start the e2e tests, enter the command:

```bash
npm run e2e
```
Appium will automatically start the simulator, install the app and run the tests
