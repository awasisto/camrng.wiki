#### Creating an ImageBasedCamRng

```kotlin
try {
    camRng = ImageBasedCamRng.getInstance(context = this)
} catch (e: CameraInitializationFailedException) {
    Toast.makeText(this, e.message, Toast.LENGTH_LONG).show()
}
```

#### Creating a NoiseBasedCamRng instance with Maximum Number of Pixels

```kotlin
try {
    camRng = NoiseBasedCamRng.newInstance(context = this)
} catch (e: CameraInitializationFailedException) {
    Toast.makeText(this, e.message, Toast.LENGTH_LONG).show()
}
```

#### Creating Multiple NoiseBasedCamRng instances with Specified Numbers of Pixels

```kotlin
try {
    camRng1 = NoiseBasedCamRng.newInstance(context = this, numberOfPixels = 500)
    camRng2 = NoiseBasedCamRng.newInstance(context = this, numberOfPixels = 300)
    camRng3 = NoiseBasedCamRng.newInstance(context = this, numberOfPixels = 200)
} catch (e: CameraInitializationFailedException) {
    Toast.makeText(this, e.message, Toast.LENGTH_LONG).show()
} catch (e: NotEnoughUnusedPixelsException) {
    Toast.makeText(this, "Unable to find enough unused pixels", Toast.LENGTH_LONG).show()
}
```

#### Creating a NoiseBasedCamRng instance with a Specified Whitening Method

```kotlin
try {
    camRng = NoiseBasedCamRng.newInstance(context = this).apply {
        whiteningMethod = NoiseBasedCamRng.WhiteningMethod.XOR_WITH_A_CSPRNG
    }
} catch (e: CameraInitializationFailedException) {
    Toast.makeText(this, e.message, Toast.LENGTH_LONG).show()
}
```

Possible `whiteningMethod` values:
- INTERPIXEL_VON_NEUMANN _(default)_
- INTERFRAME_VON_NEUMANN
- XOR_WITH_CSPRNG
- NONE