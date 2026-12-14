---
title: Sync operational data independently of collect consent
description: Learn how to configure and send allow-listed mobile device operational data, such as timezone and push tokens, independently of collect consent.
keywords:
- Edge Network
- Identity for Edge Network
- Operational data
- Collect consent
- Push notifications
- Tutorial
---

# Sync operational data independently of collect consent

This tutorial explains how to configure and send selected operational data from a mobile app to Adobe Experience Platform Edge Network while collect consent is pending or set to `no`.

This capability is limited to operational data that is explicitly allowed by a Data Collection rule using the **Forward Operational Data to Edge Network** action. It does not change the user's consent preference, enable consent-independent Experience Events, or provide a general mechanism for sending arbitrary data without consent. Use it only for approved operational-data use cases.

## How it works

```text
Mobile app (Identity.updateOperationalData / iOS Messaging Live Activity)
  └─ Dispatches Sync Operational Data event
       ↓
Data Collection rule (Mobile Core Rules Engine: forward-operational-data)
  ├─ Matches Sync Operational Data
  └─ Copies only the enabled attribute paths
       ↓
Edge Network
  └─ Sends allowed values (+ App ID and platform) to the mobile device attributes endpoint
```

The [Mobile Core Rules Engine](https://developer.adobe.com/client-sdks/home/base/mobile-core/rules-engine/consequence-details#forward-operational-data-to-edge-network-consequence) evaluates the rule against the triggering event and copies only explicitly enabled paths into a chained event without modifying the original event. If no matching rule is published, or if matching rules allow none of the supplied fields, no device attributes request is sent.

## Prerequisites

Before you begin:

* Create a mobile property in Data Collection.
* Install the **Edge Network** and **Identity for Edge Network** extensions (Tags extension version **2.1.1** or later) in the mobile property.
* For Messaging token synchronization, also install the **Adobe Journey Optimizer (Messaging)** extension in the mobile property.
* Add the extensions as dependencies and register them with Mobile Core.
* Create and publish the Data Collection rule described below.

### Minimum SDK versions

Use the following minimum versions for the extensions included in your app (older SDKs ignore the configuration key, rule event, and action):

| Extension | Android | iOS | Required for |
| --- | --- | --- | --- |
| Core | 3.11.0 | 5.13.0 | Operational-data synchronization (`forward-operational-data` consequence) |
| Edge Network | 3.2.0 | 5.3.0 | Operational-data synchronization |
| Identity for Edge Network | 3.2.0 | 5.2.0 | `Identity.updateOperationalData` API |
| Messaging | 3.14.0 | 5.18.0 | Deduplicating push tokens with Messaging and automatic Live Activity tokens on iOS |
| Messaging Live Activity | Not applicable | 5.7.0 | Automatic Live Activity token synchronization on iOS |

On Android, Core 3.11.0, Edge Network 3.2.0, and Identity for Edge Network 3.2.0 are included in [Android BOM 3.25.0](https://developer.adobe.com/client-sdks/home/release-notes/#android-bom-3250).

Messaging is optional for direct calls to `Identity.updateOperationalData`, but if your app uses Messaging, use the minimum version above so the same push token is not sent twice. For automatic Live Activity token synchronization, include both Messaging and Messaging Live Activity on iOS.

For dependency and SDK initialization instructions, see [Identity for Edge Network](https://developer.adobe.com/client-sdks/edge/identity-for-edge-network/).

## Configure operational-data sync optimization

In your mobile property's **Extensions** tab, open the **Identity** extension configuration and select or clear **Optimize syncing operational profile data** (selected by default). Save the configuration and include it in the library you publish.

This setting maps to the Boolean configuration key `edgeidentity.optimizeOperationalProfileDataSync`, which defaults to `true` and can also be updated from your app using `MobileCore.updateConfiguration` (Android) or `MobileCore.updateConfigurationWith(configDict:)` (iOS). See [Optimize syncing operational profile data](https://developer.adobe.com/client-sdks/edge/identity-for-edge-network/#optimize-syncing-operational-profile-data) for configuration examples.

| Setting | Behavior |
| --- | --- |
| Enabled (`true`, default) | Skip unchanged `timezone` and `tokens.pushNotification` strings. On iOS, also skip unchanged `tokens.liveActivityStart` lists. |
| Disabled (`false`) | Disable operational-data deduplication and send every rule-approved value on every sync. |

When optimization is enabled, Identity does not resend a value if it matches:

* The value Edge Network last confirmed through `updateOperationalData`.
* When collect consent is `y` (or the Consent for Edge Network extension is not registered), the timezone set through `updateProfileAttributes` or the push tokens held by the Messaging extension.

With collect consent set to `no` or pending, Messaging's cached token alone does not suppress an operational-data sync; Identity's own confirmed value can still suppress it. Calling `Identity.resetIdentities` clears confirmed values from shared state and local storage.

iOS Live Activity update tokens (`tokens.liveActivityUpdate`) are not deduplicated by this setting and are sent on every sync. Disabling optimization does not bypass rule allowlisting, change consent, or trigger a sync by itself.

## Configure the Data Collection rule

Follow the [Forward Operational Data to Edge Network tutorial](https://developer.adobe.com/client-sdks/resources/user-guides/forward-operational-data) to create and publish the rule. It includes step-by-step screenshots using the **Identity** extension's **Sync Operational Data** event (under **Attributes**) and **Forward Operational Data to Edge Network** action.

Select only the operational data approved for your use case (**App ID** and **platform** are always included by Edge):

| Data Collection selection | Initial state | Operational-data path | Platform |
| --- | --- | --- | --- |
| **Timezone** | Selected | `timezone` | Android and iOS |
| **Push token** | Not selected | `tokens.pushNotification` | Android and iOS |
| **Live Activity tokens** | Not selected | `tokens.liveActivityStart` and `tokens.liveActivityUpdate` | iOS only |

You can use separate rules for each selection to make reviews easier, or a single rule with the required selections. Saving a rule with no fields selected is valid, and a field left unselected in one rule is not a global denial if another matching rule allows it.

Include the **Optimize syncing operational profile data** extension setting in the library you publish. The rule only forwards values supplied by `Identity.updateOperationalData` or Messaging's iOS Live Activity integration; it does not collect values on its own. For the underlying `forward-operational-data` consequence contract, see [Rules Engine consequence details](https://developer.adobe.com/client-sdks/home/base/mobile-core/rules-engine/consequence-details#forward-operational-data-to-edge-network-consequence).

## Call the API

Pass the fields that your rule is configured to allow using `Identity.updateOperationalData`. Requests are sent one at a time, attribute values are not validated by the SDK, and calling the API with an empty map has no effect. See the [`updateOperationalData` API reference](https://developer.adobe.com/client-sdks/edge/identity-for-edge-network/api-reference#updateoperationaldata) for full syntax and behavior.

### Android Kotlin

```kotlin
import com.adobe.marketing.mobile.edge.identity.Identity
import java.util.TimeZone

// Obtain this value from Firebase Cloud Messaging.
val pushToken = "FCM_TOKEN"

val operationalData = mapOf(
    "timezone" to TimeZone.getDefault().id,
    "tokens" to mapOf("pushNotification" to pushToken)
)

Identity.updateOperationalData(operationalData)
```

### Android Java

```java
import com.adobe.marketing.mobile.edge.identity.Identity;
import java.util.HashMap;
import java.util.Map;
import java.util.TimeZone;

// Obtain this value from Firebase Cloud Messaging.
String pushToken = "FCM_TOKEN";

Map<String, Object> tokens = new HashMap<>();
tokens.put("pushNotification", pushToken);

Map<String, Object> operationalData = new HashMap<>();
operationalData.put("timezone", TimeZone.getDefault().getID());
operationalData.put("tokens", tokens);

Identity.updateOperationalData(operationalData);
```

### iOS Swift

```swift
import AEPEdgeIdentity

let operationalData: [String: Any] = [
    "timezone": TimeZone.current.identifier,
    "tokens": [
        "pushNotification": "APNS_TOKEN",
        "liveActivityStart": [
            ["attributeType": "GameScoreLiveActivityAttributes", "value": "PUSH_TO_START_TOKEN"]
        ],
        "liveActivityUpdate": [
            ["liveActivityID": "live-activity-id", "token": "UPDATE_TOKEN"]
        ]
    ]
]

Identity.updateOperationalData(operationalData)
```

### iOS Objective-C

```objectivec
@import AEPEdgeIdentity;

NSDictionary *operationalData = @{
    @"timezone": [NSTimeZone localTimeZone].name,
    @"tokens": @{
        @"pushNotification": @"APNS_TOKEN",
        @"liveActivityStart": @[
            @{@"attributeType": @"GameScoreLiveActivityAttributes", @"value": @"PUSH_TO_START_TOKEN"}
        ],
        @"liveActivityUpdate": @[
            @{@"liveActivityID": @"live-activity-id", @"token": @"UPDATE_TOKEN"}
        ]
    }
};

[AEPMobileEdgeIdentity updateOperationalData:operationalData];
```

The iOS `liveActivityStart` entries contain an ActivityKit attribute type and push-to-start token. The `liveActivityUpdate` entries contain a Live Activity ID and update token. Replace the example values with values supplied by your app's Live Activity and push-notification implementations. Omit fields that are not available.

## Automatically sync Live Activity tokens on iOS

When the app uses the iOS Messaging and Messaging Live Activity extensions, Messaging produces operational-data events for Live Activity tokens:

* Push-to-start tokens are sent as entries in `tokens.liveActivityStart`, each with `attributeType` and `value`.
* Update tokens are sent as entries in `tokens.liveActivityUpdate`, each with `liveActivityID` and `token`.

With collect consent set to `no` or pending, Messaging emits these values on the operational-data path, and the published rule decides whether they are forwarded to Edge Network. This is additive: the normal consent-gated token flow remains in place. When collect consent is `yes`, Messaging does not emit the operational-data event for these tokens; the existing consent-gated flow handles them instead. If the Consent extension is not registered, Edge defaults collect consent to `yes`, so the operational-data path is not used for this automatic integration.

The app does not need to call `Identity.updateOperationalData` to forward tokens already emitted by Messaging. Configure and publish a matching rule that allows the relevant Live Activity token paths. Without that rule, the event does not result in a device attributes request.

Live Activity tokens are an iOS capability. Android Edge Identity accepts JSON-compatible values through `updateOperationalData`, but this SDK does not generate or manage Live Activity tokens; do not use the iOS-only token producer guidance as an Android implementation.

## Consent, deduplication, and troubleshooting

* The API does not update or override the user's collect-consent setting. Other consent-controlled data flows remain subject to their existing behavior.
* Only values returned by a matching **Forward Operational Data to Edge Network** rule are sent. If the rule is missing, unpublished, or does not allow a field, that field is not forwarded.
* Identity can skip unchanged timezone, push-token, and iOS Live Activity push-to-start-token values that it has already confirmed. iOS Live Activity update-token values are not deduplicated. A skipped duplicate does not necessarily indicate a rule or network failure. Calling `Identity.resetIdentities` clears confirmed values.
* Pass a valid, non-empty push token. The SDK does not validate attribute values and can dispatch an empty token, which the service may reject as invalid.
* If a request fails, do not treat the value as successfully synchronized. Check the Assurance network response and the SDK logs, then retry with a valid value after addressing the failure.
* Treat device tokens and other operational data according to your organization's privacy requirements. This feature is intentionally limited to operational data selected by your Data Collection rule; do not use it to send analytics, personalization, or other data outside the approved use case.

For API details, see [`Identity.updateOperationalData`](https://developer.adobe.com/client-sdks/edge/identity-for-edge-network/api-reference#updateoperationaldata).
