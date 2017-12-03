**EasyTranslate** has only one translator one, it's called **"SeleniumClassicGoogleTranslator"** which uses the [classic Google Translate webpage](https://translate.google.com/). <br /> <br />
So the first thing you gotta do is to create that translator. 
 
```cs
ITranslator translator = new SeleniumClassicGoogleTranslator();
```
This translator has 2 optional parameters (you don't have to create those variables, that's just for demonstration, are:
```cs
//Maximum time repeating the operation if it failed (default is 3)
int maxMethodLoop = 3;
//Maximum time letting the Google Translate webpage work on the result.
int timeFailsMilliseconds = 10000;
```  
Anyway, after that you gotta create a driver for Selenium.
First, you need a driverFactory, "RemoteWebDriverFactory":
```cs
var driverFactory = new RemoteWebDriverFactory();
```  
Then create a driver, to specify which type of Selenium driver you want to use, you can use the DriverTypes enum (example: ``DriverTypes.PhantomJSDriver``), or you can specify the type of the driver object (example: ``typeof(ChromeDriver)``), and if for some reason the factory can't understand what driver have you meant, it will generate the PhantomJSDriver.
I personally recommend using the PhantomJS and Chrome drivers only.
```cs
IRemoteWebDriver driver = driverFactory.Create(DriverTypes.ChromeDriver);
```  
Now if you want to translate a word, you gotta create a new TranslateWord that it's word property is your word / sentence, and specify the language you want to translate to, and the driver:
```cs
TranslateWord result = translator.Translate(new TranslateWord("Bonjour"), TranslateLanguages.English, driver)
```

Let's say you want to detect a word / sentence, you've gotta create a new TranslateWord, specify it and your driver.
After that the method should return you a TranslateWord which includes your word, and it's (detected) language!
```cs
TranslateWord result  = translator.Detect(new TranslateWord("Hello there"), result.Driver);
```  
So that's it! Hope you have fun using my package, and please contact me if you find any issue / suggestion!