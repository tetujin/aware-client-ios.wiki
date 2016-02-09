# About AWARE Client iOS
Welcome to the aware-client-ios wiki! 
In this wiki, we would like to describe how to use and develop AWARE Client iOS.

# Quick Install
1. Download AWARE Client iOS from [GitHub](https://github.com/tetujin/aware-client-ios) and unzip the file.
2. Open the AWARE.xcworkspace in the file by Xcode. (NOTE: Don't open the AWARE.xcworkspace.)
3. Our project is using CocoaPods. Please update Podfile with pod command.
 - Move to the project directory, and try 'pod install' command on your terminal application.
 - All required application will be installed. 
 - More detail information can be gotten from (CocoaPods's)[https://guides.cocoapods.org/using/using-cocoapods.html] website.

4. Connect your iOS device (iPhone and iPad ) to your Mac.
5. Push "Run" button on the Xcode to install AWARE Client iOS to your device.
6. That's it!

# How To Use It
1. Make a study on AWARE Dashboard
2. Read a QR code for joining your study on the AWARE Dashboard by using AWARE iOS
3. Check latest sensing data on AWARE iOS 

# Supported Sensors and Platform
In this section, we will describe supported sensors and platforms. The below table is a comparison between the AWARE iOS and [Android](https://github.com/denzilferreira/aware-client) Client.

|Sensor Name | Android |iOS | Note | Documents |
|------|:------:|:------:|------|------|
|Accelerometer|	○ | ○ |	|[link](http://www.awareframework.com/accelerometer/)|
|Ambient Noise|	○ | × | with an attention |[link](http://www.awareframework.com/plugin/20/)|
|Android Wear (Apple Watch)|○|△| | [link](http://www.awareframework.com/plugin/116/)|
|Applications|○|×||[link](http://www.awareframework.com/applications/)|
|Barometer |○|○*| *iPhone 6 or later | [link](http://www.awareframework.com/barometer/)|
|Battery |○|○| | [link](http://www.awareframework.com/battery/)|
|Bluetooth |○|○|Only Bluetooth LE| [link](http://www.awareframework.com/bluetooth/)|
|Communication|○|×||[link](http://www.awareframework.com/communication/)|
|Device Usage|○|○|screen on/off|[link](http://www.awareframework.com/plugin/19/)|
|ESM|○|△|Basic functions are compleated|[link](http://www.awareframework.com/esm/)|
|Activity Recognition|○|○| useing iOS Motion API ** iPhone5 or later | [link](http://www.awareframework.com/plugin/13/)|
|Google Fused Location|○|△|| [link](http://www.awareframework.com/plugin/82/)|
|Google Login|○|○||[link](http://www.awareframework.com/plugin/158/)|
|Gravity|○|○||[link](http://www.awareframework.com/gravity/)|
|Gyroscope|○|○||[link](http://www.awareframework.com/gyroscope/)|
|Installations|○|×||[link](http://www.awareframework.com/installations/)|
|Keyboard|○|×||[link](http://www.awareframework.com/keyboard/)|
|Light|○|×||[link](http://www.awareframework.com/light/)|
|Linear Accelerometer|○|○||[link](http://www.awareframework.com/linear-accelerometer/)|
|Locations|○|○||[link](http://www.awareframework.com/locations/)|
|Lux Meter|○|×||[link](http://www.awareframework.com/plugin/50/)|
|Magnetometer|○|○||[link](http://www.awareframework.com/magnetometer/)|
|MQTT|○|△|but, it is not working in the background.|[link](http://www.awareframework.com/mqtt/)|
|Netwrok|○|○||[link](http://www.awareframework.com/network/)|
|NTPTime|○|○||[link](http://www.awareframework.com/plugin/21/)|
|OpenWeather|○|○||[link](http://www.awareframework.com/plugin/17/)|
|Processor|○|○||[link](http://www.awareframework.com/processor/)|
|Proximity|○|×|Only binary, and it is not working in the background.|[link](http://www.awareframework.com/proximity/)|
|Rotation|○|○||[link](http://www.awareframework.com/rotation/)|
|Scheduler|○|△||[link](http://www.awareframework.com/scheduler/)|
|Screen|○|○|on/off/lock/unlock|[link](http://www.awareframework.com/screen/)|
|Telephony|○|×||[link](http://www.awareframework.com/telephony/)|
|Temperature|○|×||[link](http://www.awareframework.com/temperature/)|
|Timezone|○|○||[link](http://www.awareframework.com/timezone/)|
|Webservices|○|△||[link](http://www.awareframework.com/aware/)|
|Wi-Fi|○|○||[link](http://www.awareframework.com/wi-fi/)|
|Pedometer|△|△|||	
|Microsoft Band|○|○|||	

## Support Functions of AWARE Platform
- Joining a study via QR-Code
- Study management from AWARE Dashboard
- Background sensing and upload the data
- ESMs

# How To Develop It
Currently, AWARE ios does not support plugin function. However, we can add plugins or sensors as built-in sensors.
In this section, we'll write same hit for developing it on AWARE iOS.

## Overview

## Add a new sensor 
AWARESensor.* are the basic classes of AWARE sensor.

## Add a new plugin
AWAREPlugin.* are the basic classes of AWARE Plugin.

# Tips