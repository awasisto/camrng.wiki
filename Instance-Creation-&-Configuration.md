Creating a NoiseBasedCamRng instance with Maximum Number of Pixels
------------------------------------------------------------------

```kotlin
try {
    NoiseBasedCamRng.minimumDistanceBetweenPixels = 50  // Optional. Default value: 100
    NoiseBasedCamRng.maximumPixelFindingAttempts = 100  // Optional. Default value: 10
    NoiseBasedCamRng.lensFacing = LensFacing.BACK       // Optional. Default value: LensFacing.UNSPECIFIED
    NoiseBasedCamRng.useRawIfPossible = false           // Optional. Default value: true

    camRng = NoiseBasedCamRng.newInstance(context = this)
} catch (e: CameraInitializationFailedException) {
    Toast.makeText(this, e.message, Toast.LENGTH_LONG).show()
}
```

Creating Multiple NoiseBasedCamRng instances with Specified Numbers of Pixels
-----------------------------------------------------------------------------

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

Creating a NoiseBasedCamRng instance with a Specified Whitening Method
----------------------------------------------------------------------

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

Creating an ImageBasedCamRng instance
-------------------------------------

```kotlin
try {
    camRng = ImageBasedCamRng.getInstance(context = this)
} catch (e: CameraInitializationFailedException) {
    Toast.makeText(this, e.message, Toast.LENGTH_LONG).show()
}
```

Creating a CamRng instance with a TextureView (EXPERIMENTAL)
------------------------------------------------------------

```kotlin
textureView.surfaceTextureListener = object : TextureView.SurfaceTextureListener {
    override fun onSurfaceTextureSizeChanged(surfaceTexture: SurfaceTexture, width: Int, height: Int) {
    }

    override fun onSurfaceTextureUpdated(surfaceTexture: SurfaceTexture) {
    }

    override fun onSurfaceTextureDestroyed(surfaceTexture: SurfaceTexture): Boolean {
        return true
    }

    override fun onSurfaceTextureAvailable(surfaceTexture: SurfaceTexture, width: Int, height: Int) {
        NoiseBasedCamRng.addSurfaceTextures(surfaceTexture) // Works with ImageBasedCamRng as well
        NoiseBasedCamRng.newInstance(context = this@SurfaceActivity)
    }
}
```