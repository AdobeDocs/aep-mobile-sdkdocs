---
title: Identity for Edge Network API reference
description: An API reference for the Identity for Edge Network mobile extension.
keywords:
- API reference
- Edge Network
- Identity for Edge Network
---

# API Reference

## extensionVersion

The extensionVersion() API returns the version of the Identity for Edge Network extension.

### Android Java

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```java
public static String extensionVersion()
```

#### Example

```java
String extensionVersion = Identity.extensionVersion();
```

### Android Kotlin

<CodeBlock slots="heading, code" repeat="1" />

#### Example

```java
val extensionVersion = Identity.extensionVersion()
```

### iOS Swift

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```swift
static var extensionVersion: String
```

#### Example

```swift
let extensionVersion = EdgeIdentity.extensionVersion
```

### iOS Objective-C

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```objectivec
+ (nonnull NSString*) extensionVersion;
```

#### Example

```objectivec
NSString *extensionVersion = [AEPMobileEdgeIdentity extensionVersion];
```

## getExperienceCloudId

This API retrieves the Experience Cloud ID (ECID) that was generated when the app was initially launched. This ID is preserved between app upgrades, is saved and restored during the standard application backup process, and is removed at uninstall.

<InlineAlert variant="info" slots="text"/>

The ECID value is returned via the [AdobeCallback](../../home/base/mobile-core/api-reference.md#public-classes). When [AdobeCallbackWithError](../../home/base/mobile-core/api-reference.md#public-classes) is provided to this API, the timeout value is 500ms. If the operation times out or an unexpected error occurs, the `fail` method is called with the appropriate [AdobeError](../../home/base/mobile-core/api-reference.md#public-classes).

### Android Java

* _callback_ is invoked after the ECID is available. The callback may be invoked on a different thread.

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```java
public static void getExperienceCloudId(final AdobeCallback<String> callback);
```

#### Example

```java
Identity.getExperienceCloudId(new AdobeCallback<String>() {    
    @Override    
    public void call(String id) {        
         // Handle the ID returned here    
    }
});
```

### Android Kotlin

<CodeBlock slots="heading, code" repeat="1" />

#### Example

```java
Identity.getExperienceCloudId { id ->
    // Handle the ID returned here
}
```

### iOS Swift

* _completion_ is invoked after the ECID is available. The default timeout is 1000ms.

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```swift
static func getExperienceCloudId(completion: @escaping (String?, Error?) -> Void)
```

#### Example

```swift
Identity.getExperienceCloudId { (ecid, error) in
  if let error = error {
    // Handle the error here
  } else {
    // Handle the retrieved ID here
  }
}
```

### iOS Objective-C

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```objectivec
+ (void) getExperienceCloudId:^(NSString * _Nullable ecid, NSError * _Nullable error)completion
```

#### Example

```objectivec
[AEPMobileEdgeIdentity getExperienceCloudId:^(NSString *ecid, NSError *error) {   
    // handle the error and the retrieved ID here    
}];
```

## getIdentities

Get all identities in the Identity for Edge Network extension, including customer identifiers which were previously added.

<InlineAlert variant="info" slots="text"/>

When [AdobeCallbackWithError](../../home/base/mobile-core/api-reference.md#public-classes) is provided, and you are fetching the identities from the Mobile SDK, the timeout value is 500ms. If the operation times out or an unexpected error occurs, the `fail` method is called with the appropriate [AdobeError](../../home/base/mobile-core/api-reference.md#public-classes).

### Android Java

* _callback_ is invoked after the identities are available. The return format is an instance of [IdentityMap](#identitymap). The callback may be invoked on a different thread.

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```java
public static void getIdentities(final AdobeCallback<IdentityMap> callback);
```

#### Example

```java
Identity.getIdentities(new AdobeCallback<IdentityMap>() {    
    @Override    
    public void call(IdentityMap identityMap) {        
         // Handle the IdentityMap returned here    
    }
});
```

### Android Kotlin

<CodeBlock slots="heading, code" repeat="1" />

#### Example

```java
Identity.getIdentities { identityMap ->
  // Handle the IdentityMap returned here        
}
```

### iOS Swift

* _completion_ is invoked after the identities are available.  The default timeout is 1000ms. The return format is an instance of [IdentityMap](#identitymap).

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```swift
static func getIdentities(completion: @escaping (IdentityMap?, Error?) -> Void)
```

#### Example

```swift
Identity.getIdentities { (identityMap, error) in
  if let error = error {
    // Handle the error here
  } else {
    // Handle the retrieved identitites here
  }
}
```

### iOS Objective-C

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```objectivec
+ (void) getIdentities:^(AEPIdentityMap * _Nullable map, NSError * _Nullable error)completion
```

#### Example

```objectivec
[AEPMobileEdgeIdentity getIdentities:^(AEPIdentityMap *map, NSError *error) {   
    // handle the error and the retrieved ID here
}];
```

## getUrlVariables

<InlineAlert variant="info" slots="text"/>

This API is available with version 1.1.0 and above.

Returns the identifiers in a URL's query parameters for consumption in **hybrid mobile applications**. The response will **not** return any leading `&` or `?`, since the caller is responsible for placing the variables in the resulting URL in the correct locations. If an error occurs while retrieving the URL variables, the callback handler will return a `null` value. Otherwise, the encoded string is returned.

An example of an encoded string is as follows: `"adobe_mc=TS%3DTIMESTAMP_VALUE%7CMCMID%3DYOUR_ECID%7CMCORGID%3D9YOUR_EXPERIENCE_CLOUD_ID"`

* `MCMID`: This is also known as the Experience Cloud ID (ECID).
* `MCORGID`: This is also known as the Experience Cloud Organization ID.
* `TS`: The timestamp that is taken when the request was made.

<InlineAlert variant="info" slots="text"/>

When `AdobeCallbackWithError` is provided and you are fetching the URL variables from the Mobile SDK, the timeout value is 500ms. If the operation times out or an unexpected error occurs, the `fail` method is called with the appropriate `AdobeError`.

### Android Java

* `callback` has a String value that contains the visitor identifiers as a query string after the service request is complete.

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```java
public static void getUrlVariables(final AdobeCallback<String> callback);
```

#### Example

```java
Identity.getUrlVariables(new AdobeCallback<String>() {    
    @Override    
    public void call(String urlVariablesString) {        
        // Handle the URL query parameter string here
        // For example, open the URL in a webView  
        WebView webView;
        webView = (WebView)findViewById(R.id.your_webview); // Initialize with your webView
        webview.loadUrl("https://example.com?" + urlVariablesString);
    }
});
```

### Android Kotlin

<CodeBlock slots="heading, code" repeat="1" />

#### Example

```java
Identity.getUrlVariables { urlVariablesString ->
  // Handle the URL query parameter string here
  // For example, open the URL in a webView      
  val webView = findViewById<WebView>(R.id.your_webview) // Initialize with your webView
  webView.loadUrl("http://www.example.com?" + urlVariablesString)    
}
```

### iOS Swift

* `completion` is invoked with `urlVariables` containing the visitor identifiers as a query string, or with `error` if an unexpected error occurs or the request times out. The returned `Error` contains the [AEPError](../../home/base/mobile-core/api-reference.md#public-classes) code of the specific error. The default timeout is 1000ms.

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```swift
static func getUrlVariables(completion: @escaping (String?, Error?) -> Void)
```

#### Example

```swift
Identity.getUrlVariables { (urlVariables, error) in
  if let error = error {
    // Handle the error here
  } else {
    var urlStringWithVisitorData: String = "https://example.com"
    if let urlVariables: String = urlVariables {
      urlStringWithVisitorData.append("?" + urlVariables)
    }

    guard let urlWithVisitorData: URL = URL(string: urlStringWithVisitorData) else {
      // Handle the error, unable to construct URL
      return
    }

    // Handle the retrieved urlVariables encoded string here
    // APIs which update the UI must be called from main thread
    DispatchQueue.main.async {
        self.webView.load(URLRequest(url: urlWithVisitorData))
    }
  }
}
```

### iOS Objective-C

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```objectivec
+ (void) getUrlVariables:^(NSString * _Nullable urlVariables, NSError * _Nullable error)completion
```

#### Example

```objectivec
[AEPMobileEdgeIdentity getUrlVariables:^(NSString *urlVariables, NSError *error){
  if (error) {
  // Handle the error here
  } else {
    // Handle the URL query parameter string here
    NSString* urlString = @"https://example.com";
    NSString* urlStringWithVisitorData = [NSString stringWithFormat:@"%@?%@", urlString, urlVariables];
    NSURL* urlWithVisitorData = [NSURL URLWithString:urlStringWithVisitorData];

    // APIs which update the UI must be called from main thread
    dispatch_async(dispatch_get_main_queue(), ^{
      [[self webView] loadRequest:[NSURLRequest requestWithURL:urlWithVisitorData]];
    }
  }
}];
```

## registerExtension

<InlineAlert variant="warning" slots="text1, text2"/>

This API has been deprecated starting in v2.0.0 and removed in v3.0.0 of the Android mobile extension.

Use [`MobileCore.registerExtensions()`](../../home/base/mobile-core/api-reference.md#registerextensions) API instead.

### Android Java

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```java
public static void registerExtension()
```

#### Example

```java
import com.adobe.marketing.mobile.edge.identity.Identity

...
Identity.registerExtension();
```

## removeIdentity

Remove the identity from the stored client-side [IdentityMap](#identitymap). The Identity extension will stop sending the identifier to the Edge Network. Using this API does not remove the identifier from the server-side User Profile Graph or Identity Graph.

Identities with an empty _id_ or _namespace_ are not allowed and are ignored.

Removing identities using a reserved namespace is not allowed using this API. The reserved namespaces are:

* ECID
* IDFA
* GAID

### Android Java

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```java
public static void removeIdentity(final IdentityItem item, final String namespace);
```

#### Example

```java
IdentityItem item = new IdentityItem("user@example.com");
Identity.removeIdentity(item, "Email");
```

### Android Kotlin

<CodeBlock slots="heading, code" repeat="1" />

#### Example

```java
val item = IdentityItem("user@example.com")
Identity.removeIdentity(item, "Email")
```

### iOS Swift

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```swift
static func removeIdentity(item: IdentityItem, withNamespace: String)
```

#### Example

```swift
Identity.removeIdentity(item: IdentityItem(id: "user@example.com"), withNamespace: "Email")
```

### iOS Objective-C

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```objectivec
+ (void) removeIdentityItem:(AEPIdentityItem * _Nonnull) item
                             withNamespace: (NSString * _Nonnull) namespace
```

#### Example

```objectivec
AEPIdentityItem *item = [[AEPIdentityItem alloc] initWithId:@"user@example.com" authenticatedState:AEPAuthenticatedStateAuthenticated primary:false];
[AEPMobileEdgeIdentity removeIdentityItem:item withNamespace:@"Email"];
```

## resetIdentities

Clears all identities stored in the Identity extension and generates a new Experience Cloud ID (ECID). Using this API does not remove the identifiers from the server-side User Profile Graph or Identity Graph.

This is a destructive action, since once an ECID is removed it cannot be reused. The new ECID generated by this API can increase metrics like unique visitors when a new user profile is created.

Some example use cases for this API are:

* During debugging, to see how new ECIDs (and other identifiers paired with it) behave with existing rules and metrics.
* A last-resort reset for when an ECID should no longer be used.

This API is **not** recommended for:

* Resetting a user's consent and privacy settings; see [Privacy and GDPR](../../resources/privacy-and-gdpr.md).
* Removing existing custom identifiers; use the [`removeIdentity`](#removeidentity) API instead.
* Removing a previously synced advertising identifier after the advertising tracking settings were changed by the user; use the [`setAdvertisingIdentifier`](../../home/base/mobile-core/identity/api-reference.md#setadvertisingidentifier) API instead.

<InlineAlert variant="warning" slots="text"/>

The Identity for Edge Network extension does not read the Mobile SDK's privacy status, and therefore setting the SDK's privacy status to opt-out will not automatically clear the identities from the Identity for Edge Network extension.

See [`MobileCore.resetIdentities`](../../home/base/mobile-core/api-reference.md#resetidentities) for more details.

## setAdvertisingIdentifier

When this API is called with a valid advertising identifier, the Identity for Edge Network extension includes the advertising identifier in the XDM Identity Map using the namespace `GAID` (Google Advertising ID) in Android and `IDFA` (Identifier for Advertisers) in iOS. If the API is called with the empty string (`""`), `null`/`nil`, or the all-zeros UUID string values, the advertising identifier is removed from the XDM Identity Map (if previously set).

The advertising identifier is preserved between app upgrades, is saved and restored during the standard application backup process, and is removed at uninstall.

<InlineAlert variant="warning" slots="text"/>

In order to enable collection of the user's current advertising tracking authorization selection for the provided advertising identifier, you need to install and register the [AEPEdgeConsent](../consent-for-edge-network/index.md) extension and update the [AEPEdge](../edge-network/index.md) dependency to minimum 1.3.2.

<InlineAlert variant="info" slots="text"/>

These examples require Google Play Services to be configured in your mobile application and use the Google Mobile Ads Lite SDK. For instructions on how to import the SDK and configure your `ApplicationManifest.xml` file see [Google Mobile Ads Lite SDK setup](https://developers.google.com/admob/android/lite-sdk). For more information about advertising identifiers and how to handle them correctly in your mobile application see [Google Play Services documentation about AdvertisingIdClient](https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient).

### Android Java

* _advertisingIdentifier_ is an ID string that provides developers with a simple, standard system to continue to track ads throughout their apps.

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```java
public static void setAdvertisingIdentifier(final String advertisingIdentifier);
```

#### Example

```java
import com.google.android.gms.ads.identifier.AdvertisingIdClient;
import com.google.android.gms.common.GooglePlayServicesNotAvailableException;
import com.google.android.gms.common.GooglePlayServicesRepairableException;
import java.io.IOException;
import android.util.Log;

...
@Override
public void onResume() {
    super.onResume();
    ...
    new Thread(new Runnable() {
        @Override
        public void run() {
            String advertisingIdentifier = null;

            try {
                AdvertisingIdClient.Info adInfo = AdvertisingIdClient.getAdvertisingIdInfo(getApplicationContext());
                if (adInfo != null) {
                    if (!adInfo.isLimitAdTrackingEnabled()) {
                        advertisingIdentifier = adInfo.getId();
                    } else {
                        Log.d("ExampleActivity", "Limit Ad Tracking is enabled by the user, cannot process the advertising identifier");
                    }
                }
            } catch (IOException e) {
                // Unrecoverable error connecting to Google Play services (e.g.,
                // the old version of the service doesn't support getting AdvertisingId).
                Log.d("ExampleActivity", "IOException while retrieving the advertising identifier " + e.getLocalizedMessage());
            } catch (GooglePlayServicesNotAvailableException e) {
                // Google Play services is not available entirely.
                Log.d("ExampleActivity", "GooglePlayServicesNotAvailableException while retrieving the advertising identifier " + e.getLocalizedMessage());
            } catch (GooglePlayServicesRepairableException e) {
                // Google Play services is not installed, up-to-date, or enabled.
                Log.d("ExampleActivity", "GooglePlayServicesRepairableException while retrieving the advertising identifier " + e.getLocalizedMessage());
            }
            MobileCore.setAdvertisingIdentifier(advertisingIdentifier);
        }
    }).start();
}
```

### Android Kotlin

* _advertisingIdentifier_ is an ID string that provides developers with a simple, standard system to continue to track ads throughout their apps.

<CodeBlock slots="heading, code" repeat="1" />

#### Example

```java
import android.content.Context
import android.util.Log
import com.google.android.gms.ads.identifier.AdvertisingIdClient
import com.google.android.gms.common.GooglePlayServicesNotAvailableException
import com.google.android.gms.common.GooglePlayServicesRepairableException
import java.io.IOException
...

suspend fun getGAID(applicationContext: Context): String {
    var adID = ""
    try {
        val idInfo = AdvertisingIdClient.getAdvertisingIdInfo(applicationContext)
        if (idInfo.isLimitAdTrackingEnabled) {
            Log.d("ExampleActivity", "Limit Ad Tracking is enabled by the user, setting ad ID to \"\"")
            return adID
        }
        Log.d("ExampleActivity", "Limit Ad Tracking disabled; ad ID value: ${idInfo.id}")
        adID = idInfo.id
    } catch (e: GooglePlayServicesNotAvailableException) {
        Log.d("ExampleActivity", "GooglePlayServicesNotAvailableException while retrieving the advertising identifier ${e.localizedMessage}")
    } catch (e: GooglePlayServicesRepairableException) {
        Log.d("ExampleActivity", "GooglePlayServicesRepairableException while retrieving the advertising identifier ${e.localizedMessage}")
    } catch (e: IOException) {
        Log.d("ExampleActivity", "IOException while retrieving the advertising identifier ${e.localizedMessage}")
    }
    Log.d("ExampleActivity", "Returning ad ID value: $adID")
    return adID
}
```

Call site:

```java
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
...

 // Create background coroutine scope to fetch ad ID value
val scope = CoroutineScope(Dispatchers.IO).launch {
    val adID = sharedViewModel.getGAID(context.applicationContext)
    Log.d("ExampleActivity", "Sending ad ID value: $adID to MobileCore.setAdvertisingIdentifier")
    MobileCore.setAdvertisingIdentifier(adID)
}
```

### iOS Swift

In order to enable the collection of current advertising tracking user's selection based on the provided advertising identifier, you need to install and register the [Consent for Edge Network](../consent-for-edge-network/index.md) extension and update the [Edge Network extension](../edge-network/index.md) dependency to minimum 1.4.1.

Starting from iOS 14+, applications must use the [App Tracking Transparency](https://developer.apple.com/documentation/apptrackingtransparency) framework to request user authorization before using the Identifier for Advertising (IDFA). To access IDFA and handle it correctly in your mobile application, see the [Apple developer documentation about IDFA](https://developer.apple.com/documentation/adsupport/asidentifiermanager).

* _identifier_ is an ID string that provides developers with a simple, standard system to continue to track ads throughout their apps.

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```swift
@objc(setAdvertisingIdentifier:)
public static func setAdvertisingIdentifier(_ identifier: String?)
```

#### Example

```swift
import AdSupport
import AppTrackingTransparency
...

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    ...
    if #available(iOS 14, *) {
       setAdvertisingIdentifierUsingTrackingManager()
    } else {
       // Fallback on earlier versions
       setAdvertisingIdentifierUsingIdentifierManager()
    }

}

func setAdvertisingIdentifierUsingIdentifierManager() {
    var idfa:String = "";
        if (ASIdentifierManager.shared().isAdvertisingTrackingEnabled) {
            idfa = ASIdentifierManager.shared().advertisingIdentifier.uuidString;
        } else {
            Log.debug(label: "AppDelegateExample",
                      "Advertising Tracking is disabled by the user, cannot process the advertising identifier.");
        }
        MobileCore.setAdvertisingIdentifier(idfa);
}

@available(iOS 14, *)
func setAdvertisingIdentifierUsingTrackingManager() {
    ATTrackingManager.requestTrackingAuthorization { (status) in
        var idfa: String = "";

        switch (status) {
        case .authorized:
            idfa = ASIdentifierManager.shared().advertisingIdentifier.uuidString
        case .denied:
            Log.debug(label: "AppDelegateExample",
                      "Advertising Tracking is denied by the user, cannot process the advertising identifier.")
        case .notDetermined:
            Log.debug(label: "AppDelegateExample",
                      "Advertising Tracking is not determined, cannot process the advertising identifier.")
        case .restricted:
            Log.debug(label: "AppDelegateExample",
                      "Advertising Tracking is restricted by the user, cannot process the advertising identifier.")
        }

        MobileCore.setAdvertisingIdentifier(idfa)
    }
}
```

### iOS Objective-C

* _identifier_ is an ID string that provides developers with a simple, standard system to continue to track ads throughout their apps.

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```objectivec
+ (void) setAdvertisingIdentifier: (NSString * _Nullable identifier);
```

#### Example

```objectivec
#import <AdSupport/ASIdentifierManager.h>
#import <AppTrackingTransparency/ATTrackingManager.h>
...

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
-   ...
-   
    if (@available(iOS 14, *)) {
        [self setAdvertisingIdentifierUsingTrackingManager];
    } else {
        // fallback to earlier versions
        [self setAdvertisingIdentifierUsingIdentifierManager];
    }

}

- (void) setAdvertisingIdentifierUsingIdentifierManager {
    // setup the advertising identifier
    NSString *idfa = nil;
    if ([[ASIdentifierManager sharedManager] isAdvertisingTrackingEnabled]) {
        idfa = [[[ASIdentifierManager sharedManager] advertisingIdentifier] UUIDString];
    } else {
        [AEPLog debugWithLabel:@"AppDelegateExample"
                       message:@"Advertising Tracking is disabled by the user, cannot process the advertising identifier"];
    }
    [AEPMobileCore setAdvertisingIdentifier:idfa];

}

- (void) setAdvertisingIdentifierUsingTrackingManager API_AVAILABLE(ios(14)) {
    [ATTrackingManager requestTrackingAuthorizationWithCompletionHandler:
    ^(ATTrackingManagerAuthorizationStatus status){
        NSString *idfa = nil;
        switch(status) {
            case ATTrackingManagerAuthorizationStatusAuthorized:
                idfa = [[[ASIdentifierManager sharedManager] advertisingIdentifier] UUIDString];
                break;
            case ATTrackingManagerAuthorizationStatusDenied:
                [AEPLog debugWithLabel:@"AppDelegateExample"
                               message:@"Advertising Tracking is denied by the user, cannot process the advertising identifier"];
                break;
            case ATTrackingManagerAuthorizationStatusNotDetermined:
                [AEPLog debugWithLabel:@"AppDelegateExample"
                               message:@"Advertising Tracking is not determined, cannot process the advertising identifier"];
                break;
            case ATTrackingManagerAuthorizationStatusRestricted:
                [AEPLog debugWithLabel:@"AppDelegateExample"
                               message:@"Advertising Tracking is restricted by the user, cannot process the advertising identifier"];
                break;
        }

        [AEPMobileCore setAdvertisingIdentifier:idfa];
    }];
}
```

## updateIdentities

Update the currently known identities within the SDK. The Identity extension will merge the received identifiers with the previously saved ones in an additive manner; no identities are removed by this API.

Identities with an empty _id_ or _namespace_ are not allowed and are ignored.

Updating identities using a reserved namespace is not allowed using this API. The reserved namespaces are:

* ECID
* IDFA
* GAID

### Android Java

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```java
public static void updateIdentities(final IdentityMap identityMap);
```

#### Example

```java
IdentityItem item = new IdentityItem("user@example.com");
IdentityMap identityMap = new IdentityMap();
identityMap.addItem(item, "Email")
Identity.updateIdentities(identityMap);
```

### Android Kotlin

<CodeBlock slots="heading, code" repeat="1" />

#### Example

```java
val item = IdentityItem("user@example.com")
val identityMap = IdentityMap()
identityMap.addItem(item, "Email")
Identity.updateIdentities(identityMap)
```

### iOS Swift

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```swift
static func updateIdentities(with map: IdentityMap)
```

#### Example

```swift
let identityMap = IdentityMap()
identityMap.addItem(item: IdentityItem(id: "user@example.com"), withNamespace: "Email")
Identity.updateIdentities(with: identityMap)
```

### iOS Objective-C

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```objectivec
+ (void) updateIdentities:(AEPIdentityMap * _Nonnull)map
```

#### Example

```objectivec
AEPIdentityItem *item = [[AEPIdentityItem alloc] initWithId:@"user@example.com" authenticatedState:AEPAuthenticatedStateAuthenticated primary:false];
AEPIdentityMap *map = [[AEPIdentityMap alloc] init];
[map addItem:item withNamespace:@"Email"];
[AEPMobileEdgeIdentity updateIdentities:map];
```

## updateOperationalData

Sends operational data, such as the device timezone and push tokens, to the Edge Network **independently of collect consent**. Use this API for operational data that must reach the user's profile even when the user has not consented to data collection. See the [operational data sync tutorial](tutorials/operational-data-consent-independent.md) for rule setup and end-to-end examples.

<InlineAlert variant="info" slots="text"/>

This API is available starting from **Identity for Edge Network** version **3.2.0** on Android and **AEPEdgeIdentity** version **5.2.0** on iOS.

This API also requires the following minimum versions of the other extensions:

| Extension | Android | iOS |
| --- | --- | --- |
| Mobile Core | 3.11.0 | 5.13.0 |
| Edge Network | 3.2.0 | 5.3.0 |
| Messaging | 3.14.0 | 5.18.0 |

If your app also uses the Messaging extension, use the version listed above or later. This prevents the same push token from being sent twice when both the Messaging APIs and this API are used.

The provided attributes are forwarded to the rules engine, and only the values returned by a Tags rule with a [**forward operational data**](../../resources/user-guides/forward-operational-data.md) consequence are sent to the Edge Network. If no rule matches, nothing is sent. Requests are sent one at a time.

The timezone (`timezone`) and push token (`tokens.pushNotification`) are sent only when they change; all other values are sent on every call.

A value is not sent again if it matches:

* The value the Edge Network last confirmed through this API.
* When collect consent is `y` or the [Consent for Edge Network](../consent-for-edge-network/index.md) extension is not registered, the timezone set through the [`updateProfileAttributes`](../../home/base/mobile-core/api-reference.md#updateprofileattributes) API or the push tokens held by the Messaging extension.

[`resetIdentities`](#resetidentities) clears the confirmed values from the shared state and local storage.

To send every value on every call, clear **Optimize syncing operational profile data** in the Identity extension settings in the Data Collection UI, or set `edgeidentity.optimizeOperationalProfileDataSync` to `false` using the [`updateConfiguration`](../../home/base/mobile-core/api-reference.md#updateconfiguration) API (default is `true`).

<InlineAlert variant="info" slots="text"/>

Attribute values are not validated by the SDK and are sent as provided. Calling this API with an empty map has no effect.

### Android Java

* _attributes_ is a map of attribute keys to JSON-compatible values (`String`, `Number`, `Boolean`, or lists and maps of those).

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```java
public static void updateOperationalData(@NonNull final Map<String, Object> attributes);
```

#### Example

```java
Map<String, Object> tokens = new HashMap<>();
tokens.put("pushNotification", "<push token>");

Map<String, Object> attributes = new HashMap<>();
attributes.put("timezone", "America/Los_Angeles");
attributes.put("tokens", tokens);

Identity.updateOperationalData(attributes);
```

### Android Kotlin

<CodeBlock slots="heading, code" repeat="1" />

#### Example

```java
Identity.updateOperationalData(
    mapOf(
        "timezone" to "America/Los_Angeles",
        "tokens" to mapOf("pushNotification" to "<push token>")
    )
)
```

### iOS Swift

* _attributes_ is a map of attribute keys to JSON-compatible values (`String`, `NSNumber`/`Bool`, or arrays and dictionaries of those).

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```swift
static func updateOperationalData(_ attributes: [String: Any])
```

#### Example

```swift
Identity.updateOperationalData([
    "timezone": "America/Los_Angeles",
    "tokens": [
        "pushNotification": "<push token>"
    ]
])
```

### iOS Objective-C

* _attributes_ is a map of attribute keys to JSON-compatible values (`NSString`, `NSNumber`, or arrays and dictionaries of those).

<CodeBlock slots="heading, code" repeat="2" />

#### Syntax

```objectivec
+ (void) updateOperationalData:(NSDictionary<NSString *, id> * _Nonnull)attributes;
```

#### Example

```objectivec
[AEPMobileEdgeIdentity updateOperationalData:@{
    @"timezone": @"America/Los_Angeles",
    @"tokens": @{@"pushNotification": @"<push token>"}
}];
```

## Public Classes

### IdentityMap

Defines a map containing a set of end user identities, keyed on either namespace integration code or the namespace ID of the identity. The values of the map are an array, meaning that more than one identity of each namespace may be carried.

The format of the IdentityMap class is defined by the [XDM Identity Map Schema](https://github.com/adobe/xdm/blob/master/docs/reference/mixins/shared/identitymap.schema.md).

For more information, please read an overview of the [Identity Service](https://experienceleague.adobe.com/docs/experience-platform/identity/home.html).

```json
"identityMap" : {
    "Email" : [
      {
        "id" : "user@example.com",
        "authenticatedState" : "authenticated",
        "primary" : false
      }
    ],
    "Phone" : [
      {
        "id" : "1234567890",
        "authenticatedState" : "ambiguous",
        "primary" : false
      },
      {
        "id" : "5557891234",
        "authenticatedState" : "ambiguous",
        "primary" : false
      }
    ],
    "ECID" : [
      {
        "id" : "44809014977647551167356491107014304096",
        "authenticatedState" : "ambiguous",
        "primary" : true
      }
    ]
  }
```

#### Android Java

```java
// Construct
IdentityMap identityMap = new IdentityMap();

// Add an item
IdentityItem item = new IdentityItem("user@example.com");
identityMap.addItem(item, "Email");

// Remove an item
IdentityItem item = new IdentityItem("user@example.com");
identityMap.removeItem(item, "Email");

// Get a list of items for a given namespace
List<IdentityItem> items = identityMap.getIdentityItemsForNamespace("Email");

// Get a list of all namespaces used in current IdentityMap
List<String> namespaces = identityMap.getNamespaces();

// Check if IdentityMap has no identities
boolean hasNotIdentities = identityMap.isEmpty();
```

#### Android Kotlin

```java
// Construct
val identityMap = IdentityMap()

// Add an item
val item = IdentityItem("user@example.com")
identityMap.addItem(item, "Email")

// Remove an item
val item = IdentityItem("user@example.com")
identityMap.removeItem(item, "Email")

// Get a list of items for a given namespace
val items = identityMap.getIdentityItemsForNamespace("Email")

// Get a list of all namespaces used in current IdentityMap
val namespaces = identityMap.getNamespaces()

// Check if IdentityMap has no identities
val hasNotIdentities = identityMap.isEmpty()
```

#### iOS Swift

```swift
// Initialize
let identityMap: IdentityMap = IdentityMap()

// Add an item
identityMap.add(item: IdentityItem(id: "user@example.com"), withNamespace: "Email")

// Remove an item
identityMap.remove(item: IdentityItem(id: "user@example.com", withNamespace: "Email"))

// Get a list of items for a given namespace
let items: [IdentityItem] = identityMap.getItems(withNamespace: "Email")

// Get a list of all namespaces used in current IdentityMap
let namespaces: [String] = identityMap.namespaces

// Check if IdentityMap has no identities
let hasNoIdentities: Bool = identityMap.isEmpty
```

#### iOS Objective-C

```objectivec
// Initialize
AEPIdentityMap* identityMap = [[AEPIdentityMap alloc] init];

// Add an item
AEPIdentityItem* item = [[AEPIdentityItem alloc] initWithId:@"user@example.com" authenticatedState:AEPAuthenticatedStateAuthenticated primary:false];
[identityMap addItem:item withNamespace:@"Email"];

// Remove an item
AEPIdentityItem* item = [[AEPIdentityItem alloc] initWithId:@"user@example.com" authenticatedState:AEPAuthenticatedStateAuthenticated primary:false];
[identityMap removeItem:item withNamespace:@"Email"];

// Get a list of items for a given namespace
NSArray<AEPIdentityItem*>* items = [identityMap getItemsWithNamespace:@"Email"];

// Get a list of all namespaces used in current IdentityMap
NSArray<NSString*>* namespaces = identityMap.namespaces;

// Check if IdentityMap has no identities
bool hasNoIdentities = identityMap.isEmpty;
```

### IdentityItem

Defines an identity to be included in an [IdentityMap](#identitymap).

The format of the IdentityItem class is defined by the [XDM Identity Item Schema](https://github.com/adobe/xdm/blob/master/docs/reference/datatypes/identityitem.schema.md).

#### Android Java

```java
// Construct
IdentityItem item = new IdentityItem("identifier");

IdentityItem item = new IdentityItem("identifier", AuthenticatedState.AUTHENTICATED, false);


// Getters
String id = item.getId();

AuthenticatedState state = item.getAuthenticatedState();

boolean primary = item.isPrimary();
```

#### Android Kotlin

```java
// Construct
val item = IdentityItem("identifier")

val item = IdentityItem("identifier", AuthenticatedState.AUTHENTICATED, false)

// Getters
val id = item.id

val state = item.authenticatedState

val primary = item.isPrimary
```

#### iOS Swift

```swift
// Initialize
let item = IdentityItem(id: "identifier")

let item = IdentityItem(id: "identifier", authenticatedState: .authenticated, primary: false)

// Getters
let id: String = item.id

let state: AuthenticatedState = item.authenticatedState

let primary: Bool = item.primary
```

#### iOS Objective-C

```objectivec
// Initialize
AEPIdentityItem* item = [[AEPIdentityItem alloc] initWithId:@"identity" authenticatedState:AEPAuthenticatedStateAuthenticated primary:false];

// Getters
NSString* id = primaryEmail.id;

long state = primaryEmail.authenticatedState;

bool primary = primaryEmail.primary;
```

### AuthenticatedState

Defines the state an [Identity Item](#identityitem) is authenticated for.

The possible authenticated states are:

* Ambiguous - the state is ambiguous or not defined
* Authenticated - the user is identified by a login or similar action
* LoggedOut - the user was identified by a login action at a previous time, but is not logged in now

#### Android Java

<CodeBlock slots="heading, code" repeat="1" />

#### Syntax

```java
public enum AuthenticatedState {
    AMBIGUOUS("ambiguous"),
    AUTHENTICATED("authenticated"),
    LOGGED_OUT("loggedOut");
}
```

#### Android Kotlin

<CodeBlock slots="heading, code" repeat="1" />

#### Syntax

```java
enum class AuthenticatedState(val name: String) {
    AMBIGUOUS("ambiguous"),
    AUTHENTICATED("authenticated"),
    LOGGED_OUT("loggedOut")
}
```

#### iOS Swift

<CodeBlock slots="heading, code" repeat="1" />

#### Syntax

```swift
@objc(AEPAuthenticatedState)
public enum AuthenticatedState: Int, RawRepresentable, Codable {
    case ambiguous = 0
    case authenticated = 1
    case loggedOut = 2
}
```
