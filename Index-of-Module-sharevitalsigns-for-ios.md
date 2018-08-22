# ShareVitalSigns Usage on iOS

As of commit [2a86238](https://github.com/part-cw/LNhealth/commit/2a86238c291f5534dce2425dd16aa063d2ab11f5), the functions in the `sharevitalsigns` module have been implemented for iOS 6+; a conscious decision was made to support older devices, and so some features used may currently be deprecated. The functionality is implemented by using custom URL schemes to open apps and UIPasteboard to share data. For LambdaNative apps, only `IOS_xml_additions` files need to be added to begin using the `svs-*` Scheme functions.

## `Info.plist` Properties
In order for the requester app to open the provider and for the provider app to return to the requester app, they need to have registered URL schemata specific to ShareVitalSigns.

### Requester
In the requester app's `Info.plist` file, add its bundle identifier as a URL scheme.
```plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
        ...
        <key>CFBundleIdentifier</key>
        <string>[app bundle ID]</string>
        ...
        <key>CFBundleURLTypes</key>
        <array>
            <dict>
                <key>CFBundleURLName</key>
                <string>[app bundle URL name]</string>
                <key>CFBundleURLSchemes</key>
                <array>
                    <string>[app bundle ID]</string>
                </array>
            </dict>
        </array>
    </dict>
</plist>
```
If the app is a LambdaNative app, in your main app folder, add the file `IOS_xml_additions` with the `CFBundleURLTypes` key and its array value as the file's contents.
```plist
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLName</key>
        <string>[app bundle URL name]</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>[app bundle ID]</string>
        </array>
    </dict>
</array>
```

### Provider
In the provider app's `Info.plist` or `IOS_xml_additions` app, add the following as URL schemes according to the vital signs that it can provide:

| URL Scheme | Vital Sign(s) |
|------------|---------------|
| `svs-hr`     | Heart rate                     |
| `svs-rr`     | Respiratory rate               |
| `svs-spo2`   | Oxygen saturation              |
| `svs-temp`   | Temperature                    |
| `svs-bpsys`  | Blood pressure (systolic)      |
| `svs-bpdia`  | Blood pressure (diastolic)     |
| `svs-rrtaps` | Respiratory rate taps          |
| `svs-bp`     | Blood pressure (BPSYS & BPDIA) |
| `svs-po`     | Pulse oximetry (SPO2 & HR)     |
| `svs-rrate`  | Respiratory rate (RR & RRTAPS) |

For instance, the RRate app can provide just RR, just RRTAPS, or both as RRATE, so its URL schemata are as follows:

```plist
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLName</key>
        <string>org.ecemgroup.sharevitalsigns</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>svs-rr</string>
            <string>svs-rrtaps</string>
            <string>svs-rrate</string>
        </array>
    </dict>
</array>
```

## Implementation Details
The way the vital signs are shared between iOS apps roughly follows [this](http://www.enharmonichq.com/sharing-data-locally-between-ios-apps/) tutorial. The following describes what happens in the background of the [example workflow](Index-of-Module-sharevitalsigns#example-workflow). This assumes that both the requester and provider apps are LambdaNative apps. See [Designing ShareVitalSigns for iOS](https://github.com/part-cw/LNhealth/wiki/Designing-ShareVitalSigns-for-iOS) for a more in-depth discussion.

### Requester actions
1. `svs-add-extras`: The state is saved in a local variable.
2. `svs-request-vitalsign`: A `UIPasteboard` is created with the name `svsPasteboard`. The sign and state are inserted into the pasteboard as a dictionary of key-value pairs. For instance, if we request sign 1 with state 2, the pasteboard will contain the entries `sign: 1` and `state: 2`. Finally, we open the appropriate custom URL scheme to open the provider app. In this example, sign 1 is heart rate, so it will open the URL `"svs-hr://"`.
3. `svs-retrieve-vitalsign(-string)`: The vital sign value is retrieved from the dictionary stored in `UIPasteboard` under the entry `sign exponent: vital`. Note that for vital sign codes that are combinations of other vital signs, it will return the vital with the larger code. For example, if we ask for sign `RRATE`, we expect the pasteboard dictionary to contain the entries `1: [rrate in breaths/min as a integer]` and `6: [rrate taps as a string]` (since `RR` = 2^1 and `RRTAPS` = 2^6), and we will get back `[rrate in breaths/min as a integer]`. It is entirely up to the requester app to also poll for sign `RR`.

### Provider actions
0. When the provider app's associated URL scheme is opened, it will call:
   1. `application:didFinishLaunchingWithOptions:` if the app is newly launched, which first saves the bundle ID in a local variable (as can be seen from the `IOS_launcherappdelegate_didfinishlaunching` file), then send the `EVENT_INIT` event to the Scheme side; then
   2. `application:openURL:sourceApplication:annotation:`, which also saves the bundle ID (as can be seen from the `IOS_launcherappdelegate_additions` file); and finally
   3. `applicationDidBecomeActive:`, which sends the `EVENT_RESUME` event to the Scheme side.
1. `svs-register-vitalsign`: The sign and state are retrieved from the `UIPasteboard` dictionary and saved in local variables, and checked against the registered sign.
2. `svs-get-vitalsign` and `svs-get-extras`: The saved sign and state respectively will be returned.
3. `svs-pass-vitalsign`: The vital sign value will be saved under the base-2 logarithm of its sign. For instance, a measured heart rate of 70 beats/min will be saved at index `lg(1) = 0` and an oxygen saturation of of 99% will be saved at index `lg(4) = 2`.
4. `svs-finish`: The vital signs passed in will be inserted into the pasteboard as a dictionary of `sign exponent: vital` entries. For the above examples, the entries `0: 70` and `2: 99` will be inserted.

## Using ShareVitalSigns in non-LambdaNative Apps
I don't recommend this because it hasn't been tested. However, adding the contents of [`IOS_objc_additions`](../blob/master/modules/sharevitalsigns/IOS_objc_additions) to your app _should_ work as outlined below.

In a `appDelegate.h` file:
```objective-c
#import <UIKit/UIKit.h>

@interface AppDelegate : NSObject <UIApplicationDelegate>
@end
```

In a `appDelegate.m` file:
```objective-c
#import <UIKit/UIKit.h>
#import <Foundation/Foundation.h>
#import "appDelegate.h"

// contents of IOS_objc_additions can go here or be imported

@implementation AppDelegate

extern NSString *sourceBundleID;

- (BOOL)application:(UIApplication *)application 
        openURL:(NSURL *)url 
        sourceApplication:(NSString *)sourceApplication 
        annotation:(id)annotation {
    sourceBundleID = [sourceApplication copy];
    // ...other things you want to do here
    return YES;
}

- (BOOL)application:(UIApplication *)application 
        didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    sourceBundleID = [[launchOptions objectForKey:UIApplicationLaunchOptionsSourceApplicationKey] copy];
    // ...other things you want to do here
    return YES;
}

// ...other methods you want to override

@end
```

In your `main.m` file:
```objective-c
#import "appDelegate.h"

int main(int argc, char *argv[]) {
    // ...other things you want to do first
    return UIApplicationMain(argc, argv, nil, NSStringFromClass([appDelegate class]));
}
```

## References
* "Inter-App Communication" from Apple's Documentation Archive: https://developer.apple.com/library/archive/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Inter-AppCommunication/Inter-AppCommunication.html
* "Tutorial: Sharing Data Locally Between iOS Apps" by Dillan Laughlin: http://www.enharmonichq.com/sharing-data-locally-between-ios-apps/