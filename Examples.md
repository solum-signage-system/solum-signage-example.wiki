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

---

## 3. Controlling Device Volume

### Goal
To programmatically control the audio volume of the SoluM Signage device for a specific audio stream (e.g., music), and understand how to manage associated system UI feedback.

### Scenario
A digital signage application needs to dynamically adjust audio output levels for background music, video content, or announcements. This adjustment might be based on ambient noise, time of day, or remote management commands. Sometimes it's desirable to show the standard Android volume UI, while other times it should be suppressed.

### Code Hint
This example demonstrates fetching current volume levels, setting new levels, and responding to user input (like keyboard arrows or a slider) to modify the volume of the `STREAM_MUSIC` audio stream.

#### 1) Get AudioManager and Current Volume State
First, obtain an instance of `AudioManager` and retrieve the current, maximum, and minimum volume levels for the desired stream type (e.g., `AudioManager.STREAM_MUSIC`).

```kotlin
import android.content.Context
import android.media.AudioManager
import androidx.compose.runtime.remember
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.setValue
import androidx.compose.ui.platform.LocalContext

@Composable // Context for Compose example
fun VolumeControlSetup(initialContext: Context) {
    val context = LocalContext.current // For Compose environment
    val audioManager = remember { context.getSystemService(AudioManager::class.java) }

    // State for the current volume level, initialized with the current music stream volume
    var volumeLevel by remember { mutableIntStateOf(audioManager.getStreamVolume(AudioManager.STREAM_MUSIC)) }
    // State for the maximum volume level for the music stream
    val maxVolume = remember { audioManager.getStreamMaxVolume(AudioManager.STREAM_MUSIC) }
    // State for the minimum volume level for the music stream (usually 0)
    val minVolume = remember { audioManager.getStreamMinVolume(AudioManager.STREAM_MUSIC) }
}
```

#### 2) Set Device Volume for a Stream
To change the volume, use `AudioManager.setStreamVolume()`. This method takes the stream type, the new volume level, and a `flags` parameter to control UI feedback.

```kotlin
import android.media.AudioManager

/**
 * Sets the volume for a specific audio stream.
 * @param audioManager The AudioManager instance.
 * @param volumeLevel The desired volume level (must be within min/max range).
 */
private fun setVolume(audioManager: AudioManager, volumeLevel: Int) {
    var flags = 0 // Initialize flags to 0 (no special behavior)

    // Example: condition to show the system volume UI, default in this example is true
    val showSystemUi = true
    if (showSystemUi) {
        flags = flags or AudioManager.FLAG_SHOW_UI // Add flag to show the system volume UI
    }

    // Set the volume for the music stream
    audioManager.setStreamVolume(
        AudioManager.STREAM_MUSIC, // Stream type (e.g., music, ring, alarm, etc.)
        volumeLevel,               // Volume level to set
        flags                      // Additional flags to control UI/sound feedback
    )
}

// How it might be called in your app's logic (e.g., from a Slider's onValueChange or a button click):
// val newVolume = (currentVolume + 1).coerceIn(minVolume..maxVolume) // Example of incrementing and clamping
// setVolume(audioManager, newVolume)
```

#### 3) Understanding `flags` in `setStreamVolume`
The `flags` parameter in `AudioManager.setStreamVolume()` allows for fine-grained control over the user experience when the volume changes. You can combine multiple flags using the bitwise OR (`|`) operator.

* **`AudioManager.FLAG_SHOW_UI` (Default in example: `true`)**
    * **Purpose:** Displays the system's standard volume UI (e.g., a volume slider overlay) when the volume is changed.
    * **Use Case:** Ideal when users need visual feedback of volume adjustment. Set to `0` or omit if you want to silently adjust volume (e.g., for background processes or specific signage scenarios where UI should not pop up).

* **`AudioManager.FLAG_PLAY_SOUND`**
    * **Purpose:** Plays a sound effect (e.g., a "tick" sound) as the volume is adjusted.
    * **Use Case:** Provides auditory feedback.

* **`AudioManager.FLAG_BLUETOOTH_ABS_VOLUME`**
    * **Purpose:** Used to set volume for Bluetooth A2DP devices using absolute volume control.

By setting `flags = 0` (or omitting all flags), you can perform silent volume adjustments without any visual or auditory feedback to the user.

### How to Find in Project
The full implementation for this example can be found in the project at:
[ChangeVolumeExample](https://github.com/solum-signage-system/solum-signage-example/blob/main/app/src/main/java/com/solum/display/example/example/ChangeVolumeExample.kt)

For comprehensive documentation on `AudioManager` and its methods like `setStreamVolume`, `getStreamVolume`, and `getStreamMaxVolume`, refer to the official Android Developers documentation for the [AudioManager class](https://developer.android.com/reference/android/media/AudioManager).