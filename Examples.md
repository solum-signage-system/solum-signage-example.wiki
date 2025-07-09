# Purpose

This section provides specific scenarios and code hints for using SoluM's Device API through the SoluM Signage Feature Examples Android application. These examples illustrate how to achieve common device operations typically needed for digital signage devices.

---

## 1. Display Attribute Change

### Goal
To programmatically control visual display attributes such as brightness, contrast, and saturation of the SoluM Signage device's screen.

### Scenario
When deploying the signage device or optimizing content visibility, you might need to adjust visual properties to match ambient lighting conditions, content type, or specific brand guidelines (e.g., setting optimal brightness for daylight, adjusting contrast for clarity, enhancing color vibrancy with saturation).

### Understanding Display Operations and Multi-Display Control

Each device possesses a set of unique `DisplayOperation` objects, each corresponding to a controllable display attribute. These operations define what can be adjusted on which display(s).

Due to hardware and software considerations, the specific display attributes supported by a device, and the individual displays to which each attribute setting can be applied, may differ. Therefore, before attempting to change any display attribute, it is crucial to first determine whether the device actually supports that specific display attribute change, and identify which `DisplayOperation` is linked to the display(s) you wish to modify.

For example, let's consider a device that might support the following scenarios:
* A `DisplayOperation` with `DisplayAttribute.BRIGHTNESS` associated with `DisplayId {0, 1}`.
* A separate `DisplayOperation` with `DisplayAttribute.CONTRAST` associated with `DisplayId {0}`.

Consequently, this configuration leads to the following control behavior:
* When you adjust the brightness using the `DisplayOperation` for `DisplayAttribute.BRIGHTNESS` (associated with `DisplayId {0, 1}`), it will control **both Display 0 and Display 1 concurrently**.
* However, when you adjust the contrast using its `DisplayOperation` (associated with `DisplayId {0}`), it will apply **only to Display 0**.

### Code Hint
#### 1) Search for Supported DisplayAttributes on the Device
First, retrieve a list of display attributes that the current SoluM device actually supports. This is crucial as supported attributes can vary by device model or firmware.

```kotlin
import com.solum.display.manager.Display
import com.solum.display.manager.Display.DisplayOperation

val listOfSupportedDisplayOperations: List<DisplayOperation> = Display.getSupportedDisplayOperations(context)
```

#### 2) Determine the Appropriate DisplayAttribute
Once you have the list, you need to identify the specific attribute you want to control (e.g., "Brightness", "Contrast", "Saturation").


```kotlin
val defaultScreenBrightnessOperation = listOfSupportedDisplayOperations.first{ displayOperation ->
    displayOperation.attribute == DisplayAttribute.BRIGHTNESS && displayOperation.displayId.contains(android.view.Display.DEFAULT_DISPLAY)
}
```

#### 3) Understand the Current State of the DisplayAttribute
Before changing an attribute, it's often useful to know its current value.

```kotlin
val maximum = defaultScreenBrightnessOperation.maximum
val minimum = defaultScreenBrightnessOperation.minimum
val value = defaultScreenBrightnessOperation.value
```

#### 4) Control the DisplayAttribute
Finally, set the desired value for the chosen attribute. Always check if the value is within the supported range (min/max values obtained in step 1).

```kotlin
defaultScreenBrightnessOperation.value = minimum + ((maximum - minimum) * 0.6).toInt()
```

### How to Find in Project
You might find relevant code in a file like [ChangeDisplayAttributeExample.kt](https://github.com/solum-signage-system/solum-signage-example/blob/main/app/src/main/java/com/solum/display/example/example/ChangeDisplayAttributeExample.kt)

---

## 2. Find Audio Output Devices

### Goal
To programmatically list and identify all available audio output devices connected to the SoluM Signage device, including general outputs and those specific to certain audio stream types (e.g., music).

### Scenario
A digital signage application might need to determine what audio hardware is connected (e.g., HDMI, built-in speaker, Bluetooth) to verify capabilities, route audio content appropriately, or provide diagnostic information. This example demonstrates how to discover these outputs.

### Code Hint
This example utilizes Android's `AudioManager` to retrieve information about connected audio output devices. It covers both a general discovery method and an API-level-specific method for querying devices capable of handling particular audio streams.

#### 1) Get General Audio Output Devices
Use `AudioManager.getDevices` with the `AudioManager.GET_DEVICES_OUTPUTS` flag to obtain a list of all currently recognized audio output devices. This provides a broad overview of available hardware.

```kotlin
import android.content.Context
import android.media.AudioManager
import android.media.AudioDeviceInfo

// Assuming 'context' is available (e.g., from an Activity or Application)
val audioManager = context.getSystemService(Context.AUDIO_SERVICE) as AudioManager

// Retrieve all connected audio output devices
val outputDevices: Array<AudioDeviceInfo> = audioManager.getDevices(AudioManager.GET_DEVICES_OUTPUTS)

Log.d("AudioOutputDiscovery", "General Audio Output Devices Found:")
if (outputDevices.isNotEmpty()) {
    for (device in outputDevices) {
        // Log basic information: device type (converted to readable string) and product name
        // 'toAudioOutputTypeString()' is an extension function defined in the example file for readability.
        Log.d("AudioOutputDiscovery", "  Type: ${device.type.toAudioOutputTypeString()}, Name: ${device.productName}, ID: ${device.id}")
    }
} else {
    Log.d("AudioOutputDiscovery", "  No general audio output devices found.")
}
```

#### 2) Get Audio Output Devices for a Specific Stream Type (API 33+)
For Android Tiramisu (API Level 33) and above, you can refine your search by querying for devices specifically capable of handling particular `AudioAttributes` (e.g., for playing music, alarms, or notifications). This is done using `AudioManager.getAudioDevicesForAttributes`.

```kotlin
import android.media.AudioAttributes
import android.os.Build
import androidx.annotation.RequiresApi

// This helper function (as seen in the example file) maps stream types to AudioAttributes
@RequiresApi(Build.VERSION_CODES.TIRAMISU)
private fun getOutputDeviceForStreamType(context: Context, streamType: Int = AudioManager.STREAM_MUSIC): List<AudioDeviceInfo> {
    val audioManager = context.getSystemService(AudioManager::class.java)

    val usage = when (streamType) {
        AudioManager.STREAM_MUSIC -> AudioAttributes.USAGE_MEDIA
        // ... other stream type mappings like ALARM, RING, VOICE_CALL
        else -> AudioAttributes.USAGE_UNKNOWN
    }
    val contentType = when (streamType) {
        AudioManager.STREAM_MUSIC -> AudioAttributes.CONTENT_TYPE_MUSIC
        // ... other content type mappings
        else -> AudioAttributes.CONTENT_TYPE_UNKNOWN
    }

    val audioAttributes = AudioAttributes.Builder()
        .setUsage(usage)
        .setContentType(contentType)
        .build()

    // Retrieve devices matching the specified audio attributes
    return audioManager.getAudioDevicesForAttributes(audioAttributes).toList()
}

// How this might be called in your application's logic:
// (Ensure this call is wrapped in an API level check if not using @RequiresApi at the call site)
 if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
     val mediaOutputDevices = getOutputDeviceForStreamType(context, AudioManager.STREAM_MUSIC)
     Log.d("AudioOutputDiscovery", "Media-specific Audio Output Devices (API 33+):")
     if (mediaOutputDevices.isNotEmpty()) {
         mediaOutputDevices.forEach { device ->
             Log.d("AudioOutputDiscovery", "  Type: ${device.type.toAudioOutputTypeString()}, Name: ${device.productName}")
         }
     } else {
         Log.d("AudioOutputDiscovery", "  No specific audio output devices found for media.")
     }
 }
```

### How to Find in Project
You might find relevant code in a file like [FindAudioOutputDeviceExample.kt](https://github.com/solum-signage-system/solum-signage-example/blob/main/app/src/main/java/com/solum/display/example/example/FindAudioOutputDeviceExample.kt)