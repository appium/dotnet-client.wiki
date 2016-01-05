- You need to add the following namespace line: `using OpenQA.Selenium.Appium;`.
- Use the `AppiumDriver` class/subclass to construct the driver. It works the same as the Selenium Webdriver, except that
 the ports are defaulted to Appium values, and the driver does not know how to start the Appium on its own.
- To use the Appium methods on Element, you need to specify the parameter of `AppiumDriver` or its subclasses.

[Let's get it started!](https://github.com/appium/appium-dotnet-driver/wiki/Let's-get-it-started!)

[Android Sample](https://github.com/appium/appium-dotnet-driver/wiki/Android-Sample)

[iOS Samples](https://github.com/appium/appium-dotnet-driver/wiki/iOS-Sample)

[Touch action samples](https://github.com/appium/appium-dotnet-driver/wiki/Touch-action-samples)

[Page objects](https://github.com/appium/appium-dotnet-driver/wiki/Page-objects)

