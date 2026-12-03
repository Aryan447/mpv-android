# mpv-android-lib

[![Build Status](https://github.com/Aryan447/mpv-android/actions/workflows/build.yml/badge.svg?branch=library)](https://github.com/Aryan447/mpv-android/actions/workflows/build.yml)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.aryan447/mpv-android-lib.svg)](https://central.sonatype.com/artifact/io.github.aryan447/mpv-android-lib)

A repackaging of [mpv-android](https://github.com/mpv-android/mpv-android) as a reusable library, exposing [libmpv](https://github.com/mpv-player/mpv) to Android applications. It was built with [mpvium](https://github.com/Aryan447/mpvium) in mind as its first consumer.

## What you get

* Run several mpv players side by side
* Read and write `mpv_node` values
* Play DASH streams
* Hardware-accelerated and software video decoding
* Styled subtitles through libass
* A second subtitle track alongside the main one
* Fine-grained rendering controls (scalers, debanding, interpolation, and more)

## Adding the dependency

Declare the artifact in your `build.gradle`:

```groovy
dependencies {
    implementation "io.github.aryan447:mpv-android-lib:<version>"
}
```

## First steps

### Extending BaseMPVView

`BaseMPVView` is the quickest way to get a player on screen:

```kotlin
class MyPlayerView(context: Context, attrs: AttributeSet?) : BaseMPVView(context, attrs) {

    override fun initOptions() {
        // Runs before mpv.init(), so options set here apply from the start
        mpv.setOptionString("hwdec", "auto")
    }

    override fun postInitOptions() {
        // Runs after mpv.init()
        mpv.setOptionString("sub-auto", "fuzzy")
    }
}

val playerView = MyPlayerView(context, null)
playerView.initialize(configDir = filesDir.path, cacheDir = cacheDir.path)
playerView.playFile("/path/to/video.mp4")
```

### Driving MPV() yourself

If you need full control, create an `MPV()` instance and wire it up manually:

```kotlin
val mpv = MPV()

mpv.create(context)
mpv.setOptionString("config", "yes")
mpv.init()

// Render into a surface
mpv.attachSurface(surface)

// Start playback
mpv.command("loadfile", "/path/to/video.mp4")

// Read and change properties
val paused: Boolean? = mpv.prop["pause"]
mpv.prop["pause"] = false

// Work with nodes
val node: MPVNode? = mpv.getPropertyNode("track-list")
mpv.setPropertyNode("chapter-list", myCustomChaptersList)

// Observe properties as Kotlin flows
val pauseState: StateFlow<Boolean?> = mpv.propFlow("pause")
val volume: StateFlow<Int> = mpv.propFlow("volume", default = 100)

// Tear down
mpv.detachSurface()
mpv.destroy()
```

### Running more than one player

Every `MPV()` and `BaseMPVView` is self-contained, so multiple players can run at once:

```kotlin
val player1 = MPV()
val player2 = MPV()

player1.create(context)
player2.create(context)

// Both can play different media simultaneously
```

## Building from source

See the [README](buildscripts/README.md) in the `buildscripts` directory for the native build steps.

Additional documentation lives at [this link](http://mpv-android.github.io/mpv-android/).

## Publishing

Releases are published to Maven Central under the `io.github.aryan447` namespace.
Refer to [PUBLISHING.md](PUBLISHING.md) for credentials and the release procedure.
