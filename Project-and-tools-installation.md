# Project Instalation

## Prerequisites

Mozium is multi operating system.
You should jsut have : 
* Java 7 or more
* Eclipse
* Plugin eclipse: TestNG
* Maven 3
Mozium should be deployed in the entreprise Nexus.  

## Instalations steps
Step 1 : Create a Maven project in your eclipse.

Step 2 : Add dependecy of Mozium in your pom.xml
      > <dependency>
>       <groupId>com.mozium</groupId>
>       <artifactId>Mozium</artifactId>
>       <version>1.0.3</version>
>       </dependency>

And then add the right settig.xml 

Step 3 : Enjoy developping tests with Mozium API
The project of test should be composed in three parts : 
 1. main/java : to add all the pages of your test projects. This pages will be like a librery to build your test steps
 2. main/resources : this part contains three parts too : 
     * data : to set in all the data of the project
     * execution : to set all the testNg xml files where you add all the execution configuration that includes the stack of tests to be run. 
     * onfiguration : to add in the repo com.mozium.configuration you execution configuration related to Mozium and Selenium or Appium configuration.

You find more details in the user guide document.

# Tools Installation

Mozium is a layer built above Selenium and Appium. In local execution, you don't have any extra effort to do. In fact, Mozium will setup the Selenium grid and your will be concentrated on writing or debugging your test. Appium local management is not dont yet.
For remote execution you should have a test plateform lissening to launch tests on. For this purpose you should build your remote test plateform with your chosen architecture.
Mozium provide an instalation project where you find all what you need with command line executable to make this task easier.
For the mobile, you need more tools when you want to run tests on emulator/simulator.
## Grid Instalation
The grid need two things: hub and node configurations. You find in the Mozium resource grid an instalation files. you have only to run them one by one.
to be sure that your grid is lessening, use this link : http://yourhubURL:4444/grid/console

## Appium Installation

Appium is based on Selenium so you can setup it above Selenium grid using a simple configuration. 
Appium can run tests on real devices or sumulator/emulator.
It's server is base on NodeJs. It's installation is different betwen Windows and Mac.
In the instalation I will use Windows for Android and Mac for Ios. 
Appium on Mac support both of Ios and Android.

### Android

# Set up 
Before all, you should have an SDK in your environement to be able to run tests.

### Toolkit development

**SDK**

Download sdk tools only (not need android studio)

Run sdk manager : {sdkRootFolder}/tools/android.bat

Update packages
* Tools/Android SDK Tools
* Tools/Android SDK Platform-tools
* Tools/Android SDK Build-tools
* Android X.X (API YY) : the last API available

Set the environment variable ANDROID_HOME={sdkRootFolder}
Add %ANDROID_HOME%/platfrom_tools to your path

* cmd: adb version to check if your sdk is installed
**XCode (only for mac)**

### Appium & NodeJs

Install desktop version : http://appium.io/downloads.html

This is a good references :

 * https://nishantverma.gitbooks.io/appium-for-android/content/system_installation/installing_android.html

 * http://software-testing-tutorials-automation.blogspot.fr/2015/10/run-appium-android-automation-test-in.html

To accelerate the emulator of android, I advice to you to install : 

*  https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager

The most solution for Android is install Genymotion : 
*  https://www.genymotion.com/