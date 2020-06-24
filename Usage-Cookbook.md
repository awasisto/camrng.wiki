Generate an Integer Between 21 (inclusive) to 42 (exclusive)
------------------------------------------------------------

#### Asynchronous

```kotlin
val from = 21
val until = 42

camRng.getInt(until - from)
    .map {
        it + from
    }
    .subscribeOn(Schedulers.newThread())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe { generatedInteger ->
        // Use generatedInteger
    }
```

#### Synchronous

_Not recommended to be done on the foreground/UI thread_

```kotlin
val from = 21
val until = 42

val generatedInteger = camRng.getInt(bound = until - from).blockingGet() + from
```

Continuously Generate Integers Between 21 (inclusive) to 42 (exclusive)
-----------------------------------------------------------------------

#### Asynchronous

```kotlin
val from = 21
val until = 42

camRng.getInts(until - from)
    .map {
        it + from
    }
    .subscribeOn(Schedulers.newThread())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe { generatedInteger ->
        // Use generatedInteger
    }
```

#### Synchronous

_Not recommended to be done on the foreground/UI thread_

```kotlin
val from = 21
val until = 42

val iterator = camRng.getInts(until - from)
    .map {
        it + from
    }
    .blockingNext()
    .iterator()

// Use iterator.next()
```

Generate a Double Between 11.25 (inclusive) to 22.50 (exclusive)
----------------------------------------------------------------

#### Asynchronous

```kotlin
val from = 11.25
val until = 22.50

camRng.getDouble()
    .map {
        it * (until - from) + from
    }
    .subscribeOn(Schedulers.newThread())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe { generatedDouble ->
        // Use generatedDouble
    }

```

#### Synchronous

_Not recommended to be done on the foreground/UI thread_

```kotlin
val from = 11.25
val until = 22.50

val generatedDouble = camRng.getDouble().blockingGet() * (until - from) + from
```

Continuously Generate Doubles Between 11.25 (inclusive) to 22.50 (exclusive)
----------------------------------------------------------------------------

#### Asynchronous

```kotlin
val from = 11.25
val until = 22.50

camRng.getDoubles()
    .map {
        it * (until - from) + from
    }
    .subscribeOn(Schedulers.newThread())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe { generatedDouble ->
        // Use generatedDouble
    }
```

#### Synchronous

_Not recommended to be done on the foreground/UI thread_

```kotlin
val from = 11.25
val until = 22.50

val iterator = camRng.getDoubles()
    .map {
        it * (until - from) + from
    }
    .blockingNext()
    .iterator()

// Use iterator.next()
```

Filling a Byte Array
--------------------

#### Asynchronous

```kotlin
val bytes = ByteArray(size = 2048)

camRng.getBytes()
    .buffer(bytes.size)
    .map {
        var i = 0
        it.forEach { b ->
            bytes[i++] = b
        }
    }
    .firstElement()
    .ignoreElement()
    .subscribeOn(Schedulers.newThread())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe {
        // Use the bytes here
    }
```

#### Synchronous

_not recommended to be done on the foreground/UI thread_

```kotlin
val bytes = ByteArray(size = 2048)

val iterator = camRng.getBytes().blockingNext().iterator()

for (i in 0 until bytes.size) {
    bytes[i] = iterator.next()
}
```

Displaying Bitrate
------------------

```kotlin
camRng.getBooleans()
    .buffer(1, TimeUnit.SECONDS)
    .subscribeOn(Schedulers.newThread())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe {
        bitrateTextView.text = "${it.size} bits/s"
    }
```

Determining Which Pixels Are Used by a NoiseBasedCamRng Instance
----------------------------------------------------------------

```kotlin
val pixel_0 = noiseBasedCamRng.pixels[0]
val pixel_0_x = pixel_0.first
val pixel_0_y = pixel_0.second

val pixel_1 = noiseBasedCamRng.pixels[1]
val pixel_1_x = pixel_1.first
val pixel_1_y = pixel_1.second

val pixel_2 = noiseBasedCamRng.pixels[2]
val pixel_2_x = pixel_2.first
val pixel_2_y = pixel_2.second
```

Obtaining NoiseBasedCamRng Raw Noise
------------------------------------

```kotlin
noiseBasedCamRng.rawNoise
    .subscribeOn(Schedulers.newThread())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe {
        val pixel_0_brightness = it[0] // The brightness of noiseBasedCamRng.pixels[0] on the scale of 0.0 to 1.0
        val pixel_1_brightness = it[1]
        val pixel_2_brightness = it[2]
    }
```

Displaying the Camera Stream on a TextureView (EXPERIMENTAL)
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
        NoiseBasedCamRng.addSurfaceTextures(surfaceTexture)
        NoiseBasedCamRng.getInstance(context = this@SurfaceActivity)
    }
}
```