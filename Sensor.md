# Tutorial for Developing a New Sensor
You can add a new sensor as built-in sensors to AWARE iOS. AWARE can manage to save and upload the sensor data if you follow our strategies. In this section, I'll describe how to develop a new sensor(SampleSensor) on AWARE iOS.

## Process 
1. Prepare to develop the AWARE iOS on your Xcode
2. Make a new sensor class with AWARESensor class
3. Implement delegates of AWARESensor class
4. Fill out the delegates
5. Regist the sensor to AWARESensorManager and Start it on ViewController

### 1. Prepare to develop the AWARE iOS on you Xcode
First of all, you should download the source code of AWARE iOS from GitHub using a git command. You can download Xcode project as `aware-client-ios`.

```
git clone https://github.com/tetujin/aware-client-ios
```

As a next, you have to update libraries on AWARE iOS by using CocoaPods which is a library manager on Xcode projects. You can update the libraries with the following command. If you didn't install the Pod command, please install the command from [their website](https://guides.cocoapods.org/using/getting-started.html).

```
pod install
```

Finally, please open the `AWARE.xcworkspace` file in the `aware-client-ios` directory. 

_(NOTE: Please don't open the AWARE.xcodeproj)_


### 2. Make a new sensor class with AWARESensor class
At first, please create a new **Cocoa Touch class** for SampleSensor in the project with following steps. 

1. Click `a right click` on the Xcode project, and select `New File...` file from the appeared list
3. Make a new `Cocoa Touch class` with following step: `iOS -> Source -> Cocoa Touch Class`
4. Edit the new sensor name as **SampleSensor** and select AWARESensor as a super class of the sensor
5. Push `Next` button for creating the file

A sample of a header file(SampleSensor.h):

```
#import <UIKit/UIKit.h>
#import "AWARESensor.h"

@interface SampleSensor : AWARESensor <AWARESensorDelegate>

@end

```



### 3. Implement delegates of AWARESensor class
The AWARESensor has two delegates for start/stop the sensor and sync stored data with a database on an AWARE server. 

The delegates are as follows:

```
- (BOOL) startSensor:(double)upInterval withSettings:(NSArray *)settings;
- (BOOL) stopSensor;
```

A sample SampleSensor.h:

```
#import <UIKit/UIKit.h>
#import "AWARESensor.h"

@interface SampleSensor : AWARESensor <AWARESensorDelegate>

@end

```

A sample SampleSensor.m:

```
#import "SampleSensor.h"

@implementation SampleSensor {
    NSTimer * uploadTimer;
    NSTimer * sensingTimer;
}

/** initializer */
- (instancetype) initWithSensorName:(NSString *)sensorName withAwareStudy:(AWAREStudy *)study{
    self = [super initWithSensorName:sensorName withAwareStudy:study];
    if (self) {
    }
    return self;
}

- (BOOL)startSensor:(double)upInterval withSettings:(NSArray *)settings{
    return YES;
}

- (BOOL)stopSensor{
    return YES;
}

@end

```


### 4. Fill out the delegates
After implementing the delegates, please fill out the initializer and the delegates.

- initializer:
    - When SampleSensor class is initialized, this method is called with arguments. 
    - As an initialize, you have to call `-initWithSensorName:withAwareStudy` method of super class for initializing AWARESensor class. When you call the super's initialize method, the superclass initializes local storage and uploader in AWARESensor.
- startSensor:
    - This is a common method to start a sensor. You should do following operations on this method:
        - Send a table to create query using `-createTable:` method on a superclass.
        - Start an upload timer with an upload interval
        - Start a sensing timer and save the sensed data to local storage with `-saveData:` method
        - (Option) Get sensing frequency from settings
        - (Option) Set a buffer size for reducing file access
    - Please check real subclasses of AWARESensor if you need more detail information and samples. You can get these in `aware-client-ios/AWARE` directory.
- stopSensor:
    - In this method, you should write to stop sensor operations (e.g., invalidate the sensor and the data upload timer.)

For example: 

```
@implementation SampleSensor {
    NSTimer * sensingTimer;
    NSTimer * uploadTimer;
}

- (instancetype) initWithSensorName:(NSString *)sensorName withAwareStudy:(AWAREStudy *)study{
    self = [super initWithSensorName:sensorName withAwareStudy:study];
    if (self) {
    }
    return self;
}

-(BOOL)startSensor:(double)upInterval withSettings:(NSArray *)settings{
    // Send a table create query
    NSLog(@"[%@] Create Telephony Sensor Table", [self getSensorName]);
    [self createTable];
    
    // Start a data uploader
    uploadTimer = [NSTimer scheduledTimerWithTimeInterval:upInterval
                                             target:self
                                           selector:@selector(syncAwareDB)
                                           userInfo:nil
                                            repeats:YES];
    
    // Set a buffer size for sensing
    [self setBufferSize:100];
    
    // Start a sensing timer
    uploadTimer = [NSTimer scheduledTimerWithTimeInterval:0.1f
                                             target:self
                                           selector:@selector(getData)
                                           userInfo:nil
                                            repeats:YES];
    // Set and start a call sensor
    return YES;
}

- (void) getData{
    // Get data
    NSNumber * value = @100;

    // Save data to NSMutableDictionary object
    NSMutableDictionary* dic = [[NSMutableDictionary alloc] init];
    [dic setObject:[AWAREUtils getUnixTimestamp:[NSDate new]] forKey:@"timestamp"];
    [dic setObject:[super getDeviceId] forKey:@"device_id"];
    [dic setObject:value forKey:@"value"];
    
    // Set latest sensor data
    [super setLatestValue: [NSString stringWithFormat@"%@", value]];
    
    // Save a call event
    [super saveData:dic];
}

-(BOOL) stopSensor{
    [uploadTimer invalidate];
    [sensingTimer invalidate];
    return YES;
}
```

### 5. Regist the Sensor to AWARESensorManager and Start It on ViewController
Finally, you should start your sensor and register it to ViewController. 
You need following steps to start the sensor.

- Import the header of SampleSensor class (`SampleSensor.h`) to `ViewController.m`.


The head of the `ViewController.m`

```
#import "SampleSensor.h"
```

Initialize the sensor at `-initSensors` method in the `ViewController.m` and register the sensor to `AWARESensorManager.m` class which is already initialized as `_sensorManager`.

```
AWAREStudy *awareStudy = [[AWAREStudy alloc] init];
AWARESensor * sampleSensor = [[SampleSensor alloc] initWithSensorName:@"SampleSensor" withAwareStudy:awareStudy]; // The sensor name is "SampleSensor"
[sampleSensor startSensor:60*15 withSettings:nil]; // upload sensor data each 15 min
[_sensorManager addNewSensor:sampleSensor];

```



## Related Classes
### AWARESensor.h and .m
The AWARESensor class manages to store and upload sensor data. 
And also, the class is composed of LocalFileStorageHelper and AWAREDataUploader classes.
The LocalFileStorageHelper controls input/output of sensor data. Furthermore, AWAREDataUploader manages data upload and error handlings.

You can use following methods on the AWARESensor.

```
// save debug events
- (void) trackDebugEvents;
- (bool) saveDebugEventWithText:(NSString *)eventText type:(NSInteger)type label:(NSString *)label;

// get condition
- (NSString *) getNetworkReachabilityAsText;
- (NSString *) getLatestValue;
- (NSString *) getDeviceId;
- (NSString *) getSensorName;
- (double) getSensorSetting:(NSArray *)settings withKey:(NSString *)key;
- (bool) isUploading;

// create table
- (void) createTable:(NSString *)query withTableName:(NSString*) tableName;
- (void) createTable:(NSString *)query;

// clear table
- (BOOL) clearTable;

// store data
- (void) setBufferSize:(int)size;
- (bool) isDebug;
- (bool) saveData:(NSDictionary *) data;
- (bool) saveData:(NSDictionary *) data toLocalFile:(NSString*) fileName;
- (bool) saveDataWithArray:(NSArray*) array;
- (void) setLatestValue:(NSString *) valueStr;

// sync data
- (void) syncAwareDB;
- (BOOL) syncAwareDBInForeground;
- (BOOL) syncAwareDBWithData:(NSDictionary *) dictionary;

// show progress of uploading
- (NSString *) getSyncProgressAsText;
- (NSString *) getSyncProgressAsText:(NSString*) sensorName;

// lock
- (void) sensorLock;
- (void) sensorUnLock;

// Utils
- (double) convertMotionSensorFrequecyFromAndroid:(double)frequency;
- (void) sendLocalNotificationForMessage:(NSString *)message soundFlag:(BOOL)soundFlag;
```

### AWAREStudy.h and .m
The AWAREStudy class manages study configurations that are downloaded from an AWARE dashboard. 

```
- (BOOL) setStudyInformationWithURL:(NSString*)url;
- (BOOL) refreshStudy;
- (BOOL) clearAllSetting;

// Getter
- (NSString *) getDeviceId;
- (NSString* ) getMqttServer;
- (NSString* ) getMqttUserName;
- (NSString* ) getMqttPassowrd;
- (NSNumber* ) getMqttPort;
- (NSNumber* ) getMqttKeepAlive;
- (NSNumber* ) getMqttQos;
- (NSString* ) getStudyId;
- (NSString* ) getWebserviceServer;

// Sensor and plugin infromation
- (NSArray *) getSensors;
- (NSArray *) getPlugins;

// Check some thing
- (BOOL) isAvailable;
- (bool) isWifiReachable;
- (NSString *) getNetworkReachabilityAsText;
```