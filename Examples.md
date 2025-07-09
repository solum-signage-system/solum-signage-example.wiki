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