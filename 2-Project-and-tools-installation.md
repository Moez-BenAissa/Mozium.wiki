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

Step 1 : You can clone Mozium and use it directlly as reference or put it in company Nexus to deploy it and then uses it as librery. To do this second option you have to do two steps.

* Add to the poom.xml of Mozium folowing lines:

 ```xml
	<distributionManagement>
		<repository>
			<id>YourRepo-release-Name</id>
			<url>http://NexusHost/nexus/content/repositories/YourRepo/</url>
		</repository>
		<snapshotRepository>
			<id>YourRepo-snapshots-Name</id>
			<url>http://NexusHost:9090/nexus/content/repositories/YourRepo/</url>
		</snapshotRepository>
		<site>
			<id>SiteName-sftp-repository</id>
			<url>scp://NexusName/local/tools/maven-stuff/maven-reports</url>
		</site>
	</distributionManagement>	
 ```
* Add the setting.xml in your .m2 reporsitory. Here an example : [setting.xml](https://github.com/Ben-MBA/Mozium/wiki/setting.xml)

Step 2 : Create a Maven project in your eclipse.

Step 3 : Add dependecy of Mozium in your pom.xml
      > <dependency>
>       <groupId>com.mozium</groupId>
>       <artifactId>Mozium</artifactId>
>       <version>1.0.3</version>
>       </dependency>

And then add the right settig.xml 

Step 4 : Enjoy developping tests with Mozium API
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

#### Set up 
Before all, you should have an SDK in your environement to be able to run tests.

#### Toolkit development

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


#### Appium & NodeJs

Install desktop version : http://appium.io/downloads.html

This is a good references :

 * https://nishantverma.gitbooks.io/appium-for-android/content/system_installation/installing_android.html

 * http://software-testing-tutorials-automation.blogspot.fr/2015/10/run-appium-android-automation-test-in.html

To accelerate the emulator of android, I advice to you to install : 

*  https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager

The best solution for Android emulator is to install Genymotion (works for Mac too) : 
Go to https://www.genymotion.com/download/ to download the package if you got Virtual box, just get the genymotion. You need to sign up to download and use genymotion.


You have also to install ARM transaltion : 
Go to http://www.techbae.com/download-install-arm-translation-v1-1-zip-genymotion/ to get package and install it. The package help to install the application onto the intel chip x86.

Now you have only to drag and drop your application in your emulator and emulator is ready for some fun :)
(This sptep is not used for IOS in fact Appium install the app alone)
(You need usually the debug mode application to run them on emulator simulator)

### IOS

####1. Set up java and maven
Download and install java, here's link: https://support.apple.com/kb/DL1572?locale=en_US 
Do the same for maven http://maven.apache.org/download.cgi  (maven is needed when run test locally on iOS)

####2. Install Xcode
Xcode version 7.1 is recommended by Appium.
https://developer.apple.com/downloads/?name=Xcode  You will need Apple account to download.

####3. Set up installation location
Open terminal and type the command

    cd ~
    mkdir ~/local
    mkdir ~/node-latest-install
    cd ~/node-latest-isntall
    curl http://nodejs.org/dist/node-latest.tar.gz | tar xz --strip-components=1
    ./configure --prefix=~/local
    make install

####4. Create your own file .bash_profile
Our file .bash_profile should look like this.

    if [ -f /etc/.bashrc ]; then
        . /etc/.bashrc
    fi

    export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_45.jdk/Contents/Home
    export PATH=$HOME/local/bin:$PATH
and run it
 
    . ~/.bash_profile

####5. Install npm
    curl https://www.npmjs.com/install.sh | sh

####6. Install grunt cli
    npm install -g grunt-cli

####7. Install WD
    npm install wd

####8. Install appium source
    npm install -g appium

####9. Install appium-doctor
The current appium doesn't include appium-doctor, so we need to get it ourselves by command:

    npm install -g appium-doctor

####10. Use appium-doctor to check environment dependencies.
    Ekinos-Mac-mini:~ ekinoffy$ appium-doctor --ios
    info AppiumDoctor ### Diagnostic starting ###
    info AppiumDoctor  ✔ Xcode is installed at: /Applications/Xcode.app/Contents/Developer
    info AppiumDoctor  ✔ Xcode Command Line Tools are installed.
    info AppiumDoctor  ✔ DevToolsSecurity is enabled.
    info AppiumDoctor  ✔ The Authorization DB is set up properly.
    info AppiumDoctor  ✔ The Node.js binary was found at: /Users/ekinoffy/local/bin/node
    info AppiumDoctor  ✔ HOME is set to: /Users/ekinoffy
    info AppiumDoctor ### Diagnostic completed, no fix needed. ###
    info AppiumDoctor
    info AppiumDoctor Everything looks good, bye!
    info AppiumDoctor

Appium is capable to fix it for you, but in worst case you need to get your hand dirty :) by download and install the missing one. 

####11. Run appium server from source
By command:

    appium --command-timeout "9999" --pre-launch --debug-log-spacing --platform-version "9.3" --platform-name "iOS" --app "/Users/YourUser/Downloads/YourApplication.app" --device-name "iPhone 6" --session-override --no-reset

I advice to visit this video that shows how to launch Appium : https://help.testobject.com/docs/guides/appium-osx-ios

Please change the app location, device name, platform version according to your configuration.

####12. Configure from client for the remote case.
Since appium is running and listening to his own host (the iOS machine). We're going to configure our client to drive the appium.
From the json file , just modify the field   "hubUrl":"http://yourHost:4723/wd/hub" to point to the OS machine.
That's it now your can have fun on iOS. 

Note: We need to install Appium App to be able to inspect element.
