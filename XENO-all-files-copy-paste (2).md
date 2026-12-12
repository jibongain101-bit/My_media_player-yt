# XENO Media Player - সব ফাইল (কপি-পেস্ট)
এই ফাইলটা repo-তে থাকলে GitHub Actions বিল্ডের সময় নিজে থেকে সব ফাইল বানিয়ে নেয়। মোট 42 টা ফাইল।
## ফাইলের তালিকা
```
.github/workflows/build.yml
.gitignore
README.md
build.gradle.kts
gradle.properties
settings.gradle.kts
app/build.gradle.kts
app/proguard-rules.pro
app/src/main/AndroidManifest.xml
app/src/main/java/com/jibon/xeno/AppLock.kt
app/src/main/java/com/jibon/xeno/MainActivity.kt
app/src/main/java/com/jibon/xeno/ScreenOff.kt
app/src/main/java/com/jibon/xeno/VideoPlayerActivity.kt
app/src/main/java/com/jibon/xeno/XenoApp.kt
app/src/main/java/com/jibon/xeno/data/MainViewModel.kt
app/src/main/java/com/jibon/xeno/data/MediaRepository.kt
app/src/main/java/com/jibon/xeno/data/Models.kt
app/src/main/java/com/jibon/xeno/data/PlaylistStore.kt
app/src/main/java/com/jibon/xeno/data/Prefs.kt
app/src/main/java/com/jibon/xeno/data/Vault.kt
app/src/main/java/com/jibon/xeno/playback/EqEngine.kt
app/src/main/java/com/jibon/xeno/playback/MusicController.kt
app/src/main/java/com/jibon/xeno/playback/PlaybackService.kt
app/src/main/java/com/jibon/xeno/ui/Components.kt
app/src/main/java/com/jibon/xeno/ui/EqScreen.kt
app/src/main/java/com/jibon/xeno/ui/HomeScreen.kt
app/src/main/java/com/jibon/xeno/ui/JibonPhoto.kt
app/src/main/java/com/jibon/xeno/ui/LibraryScreens.kt
app/src/main/java/com/jibon/xeno/ui/Neu.kt
app/src/main/java/com/jibon/xeno/ui/PinScreens.kt
app/src/main/java/com/jibon/xeno/ui/PlayerScreen.kt
app/src/main/java/com/jibon/xeno/ui/PlaylistScreens.kt
app/src/main/java/com/jibon/xeno/ui/Root.kt
app/src/main/java/com/jibon/xeno/ui/SearchScreen.kt
app/src/main/java/com/jibon/xeno/ui/SettingsScreen.kt
app/src/main/java/com/jibon/xeno/ui/SimpleScreen.kt
app/src/main/java/com/jibon/xeno/ui/Thumb.kt
app/src/main/java/com/jibon/xeno/ui/VaultScreen.kt
app/src/main/res/drawable/ic_launcher_foreground.xml
app/src/main/res/mipmap-anydpi/ic_launcher.xml
app/src/main/res/values/themes.xml
app/src/main/res/xml/device_admin.xml
```

---

## 1. `.github/workflows/build.yml`

```yaml
name: Build XENO APK
on:
  push:
    branches: [main, master]
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.9
      - name: Build release APK
        run: gradle assembleRelease --no-daemon --stacktrace
      - uses: actions/upload-artifact@v4
        with:
          name: XENO-Media-Player-APK
          path: app/build/outputs/apk/release/*.apk
```

---

## 2. `.gitignore`

```
*.iml
.gradle/
build/
local.properties
.idea/
captures/
```

---

## 3. `README.md`

```
# XENO Media Player — Made by Jibon

Kotlin + Jetpack Compose + Media3. Two app types (Full / Simple Playit-style), 7 themes, automatic media scanning.

Build: push to GitHub, open Actions > Build XENO APK, download the APK from Artifacts.
If XENO-all-files-copy-paste.md is in the repo, the workflow rebuilds every project file from it.
```

---

## 4. `build.gradle.kts`

```kotlin
plugins {
    id("com.android.application") version "8.5.2" apply false
    id("org.jetbrains.kotlin.android") version "2.0.20" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.0.20" apply false
}
```

---

## 5. `gradle.properties`

```
org.gradle.jvmargs=-Xmx3g -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
```

---

## 6. `settings.gradle.kts`

```kotlin
pluginManagement {
    repositories { google(); mavenCentral(); gradlePluginPortal() }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { google(); mavenCentral() }
}
rootProject.name = "XenoMediaPlayer"
include(":app")
```

---

## 7. `app/build.gradle.kts`

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
}

android {
    namespace = "com.jibon.xeno"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.jibon.xeno"
        minSdk = 29
        targetSdk = 34
        versionCode = 1
        versionName = "1.0.0"
    }
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
            // Signed with the debug key so the release APK installs directly on a phone.
            signingConfig = signingConfigs.getByName("debug")
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
    buildFeatures { compose = true }
    lint {
        checkReleaseBuilds = false
        abortOnError = false
    }
    packaging { resources.excludes += "/META-INF/{AL2.0,LGPL2.1}" }
}

dependencies {
    implementation(platform("androidx.compose:compose-bom:2024.09.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.foundation:foundation")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-extended")
    implementation("androidx.activity:activity-compose:1.9.2")
    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.5")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.5")
    implementation("androidx.navigation:navigation-compose:2.8.0")
    implementation("androidx.media3:media3-exoplayer:1.4.1")
    implementation("androidx.media3:media3-session:1.4.1")
    implementation("androidx.media3:media3-ui:1.4.1")
    implementation("io.coil-kt:coil-compose:2.7.0")
}
```

---

## 8. `app/proguard-rules.pro`

```
# Media3 and Coil ship their own consumer rules.
```

---

## 9. `app/src/main/AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
    <uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />

    <application
        android:name=".XenoApp"
        android:allowBackup="false"
        android:icon="@mipmap/ic_launcher"
        android:label="XENO Media Player"
        android:supportsRtl="true"
        android:theme="@style/Theme.Xeno">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTask"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity
            android:name=".VideoPlayerActivity"
            android:exported="true"
            android:configChanges="orientation|screenSize|smallestScreenSize|screenLayout|keyboardHidden|keyboard|navigation|uiMode"
            android:supportsPictureInPicture="true"
            android:theme="@style/Theme.Xeno.Video">
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <data android:scheme="content" />
                <data android:scheme="file" />
                <data android:mimeType="video/*" />
            </intent-filter>
        </activity>

        <receiver
            android:name=".XenoAdmin"
            android:exported="true"
            android:permission="android.permission.BIND_DEVICE_ADMIN">
            <meta-data
                android:name="android.app.device_admin"
                android:resource="@xml/device_admin" />
            <intent-filter>
                <action android:name="android.app.action.DEVICE_ADMIN_ENABLED" />
            </intent-filter>
        </receiver>

        <service
            android:name=".playback.PlaybackService"
            android:exported="true"
            android:foregroundServiceType="mediaPlayback">
            <intent-filter>
                <action android:name="androidx.media3.session.MediaSessionService" />
            </intent-filter>
        </service>
    </application>
</manifest>
```

---

## 10. `app/src/main/java/com/jibon/xeno/AppLock.kt`

```kotlin
package com.jibon.xeno

import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import com.jibon.xeno.data.Prefs
import java.security.MessageDigest
import java.util.UUID

/** PIN storage (salted SHA-256, never the PIN itself) and lock state. */
object AppLock {
    var locked by mutableStateOf(false)
    /** True after the decoy PIN was used: the vault then looks empty. */
    var decoy by mutableStateOf(false)
    var startChecked = false

    fun hasPin(): Boolean = Prefs.str("pin_hash").isNotEmpty()
    fun hasDecoy(): Boolean = Prefs.str("decoy_hash").isNotEmpty()

    private fun salt(): String {
        var s = Prefs.str("pin_salt")
        if (s.isEmpty()) { s = UUID.randomUUID().toString(); Prefs.putStr("pin_salt", s) }
        return s
    }

    private fun hash(pin: String): String =
        MessageDigest.getInstance("SHA-256").digest((salt() + pin).toByteArray()).joinToString("") { "%02x".format(it) }

    fun setPin(pin: String) = Prefs.putStr("pin_hash", hash(pin))
    fun setDecoy(pin: String) = Prefs.putStr("decoy_hash", hash(pin))
    fun isRealPin(pin: String): Boolean = hash(pin) == Prefs.str("pin_hash")

    /** 1 = real PIN, 2 = decoy PIN, 0 = wrong. */
    fun check(pin: String): Int {
        val h = hash(pin)
        if (h == Prefs.str("pin_hash")) return 1
        val d = Prefs.str("decoy_hash")
        if (d.isNotEmpty() && h == d) return 2
        return 0
    }
}
```

---

## 11. `app/src/main/java/com/jibon/xeno/MainActivity.kt`

```kotlin
package com.jibon.xeno

import android.content.Context
import android.graphics.Color
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.SystemBarStyle
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.activity.viewModels
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.ui.Gate
import com.jibon.xeno.ui.XenoTheme
import kotlin.math.sqrt

class MainActivity : ComponentActivity() {
    private val vm: MainViewModel by viewModels()
    private var sensorManager: SensorManager? = null
    private var lastShake = 0L
    private var shakes = 0

    private val shakeListener = object : SensorEventListener {
        override fun onSensorChanged(e: SensorEvent) {
            val g = sqrt(e.values[0] * e.values[0] + e.values[1] * e.values[1] + e.values[2] * e.values[2]) / SensorManager.GRAVITY_EARTH
            if (g > 2.7f) {
                val now = System.currentTimeMillis()
                if (now - lastShake > 400) {
                    shakes = if (now - lastShake < 1500) shakes + 1 else 1
                    lastShake = now
                    if (shakes >= 2) { shakes = 0; AppLock.locked = true }
                }
            }
        }
        override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge(
            statusBarStyle = SystemBarStyle.light(Color.TRANSPARENT, Color.TRANSPARENT),
            navigationBarStyle = SystemBarStyle.light(Color.TRANSPARENT, Color.TRANSPARENT),
        )
        // Ask for the PIN once when the app process starts.
        if (!AppLock.startChecked) {
            AppLock.startChecked = true
            if (Prefs.settings.value.appLock && AppLock.hasPin()) AppLock.locked = true
        }
        setContent { XenoTheme { Gate(vm) } }
        // Connect to the music service only after the first frame so cold start stays fast.
        window.decorView.post { xeno.music.connect() }
    }

    override fun onResume() {
        super.onResume()
        val st = Prefs.settings.value
        if (st.appLock && st.shakeLock && AppLock.hasPin()) {
            val sm = getSystemService(Context.SENSOR_SERVICE) as SensorManager
            sensorManager = sm
            sm.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)?.let {
                sm.registerListener(shakeListener, it, SensorManager.SENSOR_DELAY_UI)
            }
        }
    }

    override fun onPause() {
        sensorManager?.unregisterListener(shakeListener)
        sensorManager = null
        super.onPause()
    }

    override fun onDestroy() {
        if (isFinishing) xeno.music.release()
        super.onDestroy()
    }
}
```

---

## 12. `app/src/main/java/com/jibon/xeno/ScreenOff.kt`

```kotlin
package com.jibon.xeno

import android.app.admin.DeviceAdminReceiver
import android.app.admin.DevicePolicyManager
import android.content.ComponentName
import android.content.Context
import android.content.Intent
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue

/** Needed only for the real "turn screen off" action (lockNow). The user grants it once from Settings. */
class XenoAdmin : DeviceAdminReceiver()

object ScreenOff {
    /** Fallback when device-admin is not granted: black overlay + minimum brightness. */
    var blackout by mutableStateOf(false)

    private fun comp(ctx: Context) = ComponentName(ctx, XenoAdmin::class.java)

    fun isAdmin(ctx: Context): Boolean =
        ctx.getSystemService(DevicePolicyManager::class.java).isAdminActive(comp(ctx))

    fun requestIntent(ctx: Context): Intent =
        Intent(DevicePolicyManager.ACTION_ADD_DEVICE_ADMIN)
            .putExtra(DevicePolicyManager.EXTRA_DEVICE_ADMIN, comp(ctx))
            .putExtra(
                DevicePolicyManager.EXTRA_ADD_EXPLANATION,
                "Lets XENO turn the screen off with a double tap while music keeps playing. It cannot access your data.",
            )

    /** Real screen-off if allowed, otherwise the black overlay. Music keeps playing either way. */
    fun turnOff(ctx: Context) {
        if (isAdmin(ctx)) {
            try { ctx.getSystemService(DevicePolicyManager::class.java).lockNow(); return } catch (_: Exception) { }
        }
        blackout = true
    }
}
```

---

## 13. `app/src/main/java/com/jibon/xeno/VideoPlayerActivity.kt`

```kotlin
@file:OptIn(UnstableApi::class)

package com.jibon.xeno

import android.app.PictureInPictureParams
import android.content.Intent
import android.content.pm.ActivityInfo
import android.media.AudioManager
import android.os.Bundle
import android.provider.OpenableColumns
import android.util.Rational
import android.view.WindowManager
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.animation.AnimatedVisibility
import androidx.compose.animation.fadeIn
import androidx.compose.animation.fadeOut
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.gestures.detectTapGestures
import androidx.compose.foundation.gestures.detectVerticalDragGestures
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.rounded.ArrowBack
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.AlertDialog
import androidx.compose.material3.Icon
import androidx.compose.material3.TextButton
import androidx.compose.material3.Slider
import androidx.compose.material3.SliderDefaults
import androidx.compose.material3.Text
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.compose.ui.viewinterop.AndroidView
import androidx.core.view.WindowCompat
import androidx.core.view.WindowInsetsCompat
import androidx.core.view.WindowInsetsControllerCompat
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.common.MediaMetadata
import androidx.media3.common.PlaybackException
import androidx.media3.common.Player
import androidx.media3.common.VideoSize
import androidx.media3.common.util.UnstableApi
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.ui.AspectRatioFrameLayout
import androidx.media3.ui.PlayerView
import com.jibon.xeno.data.PlayItem
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.data.VideoQueue
import com.jibon.xeno.ui.Neu
import com.jibon.xeno.ui.XenoTheme
import com.jibon.xeno.ui.fmtTime
import kotlinx.coroutines.delay
import kotlin.math.roundToInt

class VideoPlayerActivity : ComponentActivity() {
    private lateinit var player: ExoPlayer
    private var queue: List<PlayItem> = emptyList()
    private val durations = HashMap<Int, Long>()
    private var title by mutableStateOf("")
    private var playingState by mutableStateOf(true)
    private var userRotated = false
    private var landscape = true
    private var bright = -1f
    private var inPip by mutableStateOf(false)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val data = intent?.data
        queue = if (data != null && intent.action == Intent.ACTION_VIEW) {
            listOf(PlayItem(-1L, "u${data.hashCode()}", data, displayName(data)))
        } else VideoQueue.items
        if (queue.isEmpty()) { finish(); return }
        val start = if (data != null) 0 else VideoQueue.start.coerceIn(0, queue.lastIndex)
        val st = Prefs.settings.value

        WindowCompat.setDecorFitsSystemWindows(window, false)
        WindowInsetsControllerCompat(window, window.decorView).apply {
            hide(WindowInsetsCompat.Type.systemBars())
            systemBarsBehavior = WindowInsetsControllerCompat.BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE
        }
        window.attributes = window.attributes.apply {
            layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES
        }
        if (st.keepAwake) window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
        requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_SENSOR_LANDSCAPE

        player = ExoPlayer.Builder(this)
            .setAudioAttributes(
                AudioAttributes.Builder().setUsage(C.USAGE_MEDIA).setContentType(C.AUDIO_CONTENT_TYPE_MOVIE).build(), true,
            )
            .setSeekBackIncrementMs(10_000).setSeekForwardIncrementMs(10_000)
            .build()
        player.setMediaItems(
            queue.map {
                MediaItem.Builder().setUri(it.uri).setMediaId(it.key)
                    .setMediaMetadata(MediaMetadata.Builder().setTitle(it.title).build()).build()
            },
            start, if (st.resume) savedPos(start) else 0L,
        )
        player.setPlaybackSpeed(st.speed)
        title = queue[start].title
        player.addListener(object : Player.Listener {
            override fun onIsPlayingChanged(isPlaying: Boolean) { playingState = isPlaying }
            override fun onMediaItemTransition(mediaItem: MediaItem?, reason: Int) {
                title = queue.getOrNull(player.currentMediaItemIndex)?.title.orEmpty()
            }
            override fun onPlaybackStateChanged(state: Int) {
                if (state == Player.STATE_READY) durations[player.currentMediaItemIndex] = player.duration
            }
            override fun onVideoSizeChanged(videoSize: VideoSize) {
                if (userRotated || videoSize.width == 0) return
                landscape = videoSize.width >= videoSize.height
                requestedOrientation = if (landscape) ActivityInfo.SCREEN_ORIENTATION_SENSOR_LANDSCAPE
                else ActivityInfo.SCREEN_ORIENTATION_SENSOR_PORTRAIT
            }
            override fun onPositionDiscontinuity(old: Player.PositionInfo, new: Player.PositionInfo, reason: Int) {
                if (old.mediaItemIndex == new.mediaItemIndex) return
                val key = queue.getOrNull(old.mediaItemIndex)?.key ?: return
                if (!mayRemember(key)) return
                if (reason == Player.DISCONTINUITY_REASON_AUTO_TRANSITION) Prefs.clearPos(key)
                else Prefs.setPos(key, old.positionMs, durations[old.mediaItemIndex] ?: 0L)
                if (Prefs.settings.value.resume && new.positionMs < 1000) {
                    val saved = savedPos(new.mediaItemIndex)
                    if (saved > 0) player.seekTo(new.mediaItemIndex, saved)
                }
            }
            override fun onPlayerError(error: PlaybackException) {
                android.widget.Toast.makeText(this@VideoPlayerActivity, "Can't play this video", android.widget.Toast.LENGTH_SHORT).show()
            }
        })
        player.prepare()
        player.playWhenReady = true

        setContent { XenoTheme { Screen() } }
    }

    /** No history is written in Incognito mode or for Secret Vault files. */
    private fun mayRemember(key: String) = !Prefs.settings.value.incognito && !key.startsWith("vault:")

    private fun savedPos(index: Int): Long {
        val key = queue.getOrNull(index)?.key ?: return 0L
        if (!mayRemember(key)) return 0L
        val p = Prefs.pos(key)
        val d = Prefs.dur(key)
        return if (p > 5000 && (d == 0L || p < d - 5000)) p else 0L
    }

    private fun displayName(uri: android.net.Uri): String = try {
        contentResolver.query(uri, arrayOf(OpenableColumns.DISPLAY_NAME), null, null, null)?.use {
            if (it.moveToFirst()) it.getString(0)?.substringBeforeLast('.') else null
        } ?: uri.lastPathSegment.orEmpty()
    } catch (_: Exception) { uri.lastPathSegment.orEmpty() }

    private fun saveCurrent() {
        if (!::player.isInitialized) return
        val i = player.currentMediaItemIndex
        val item = queue.getOrNull(i) ?: return
        if (!mayRemember(item.key)) return
        val d = player.duration
        if (d <= 0) return
        val p = player.currentPosition
        if (p >= d - 5000) Prefs.clearPos(item.key) else if (p > 5000) Prefs.setPos(item.key, p, d)
        if (item.mediaId > 0) Prefs.lastVideoId = item.mediaId
    }

    override fun onPictureInPictureModeChanged(isInPictureInPictureMode: Boolean, newConfig: android.content.res.Configuration) {
        super.onPictureInPictureModeChanged(isInPictureInPictureMode, newConfig)
        inPip = isInPictureInPictureMode
    }

    private fun enterPip() {
        try {
            enterPictureInPictureMode(PictureInPictureParams.Builder().setAspectRatio(Rational(16, 9)).build())
        } catch (_: Exception) { }
    }

    private fun markerKey() = "mk_" + (queue.getOrNull(player.currentMediaItemIndex)?.key ?: "")
    private fun loadMarkers(): List<Long> = Prefs.str(markerKey()).split(",").mapNotNull { it.toLongOrNull() }.sorted()
    private fun saveMarkers(list: List<Long>) = Prefs.putStr(markerKey(), list.joinToString(","))

    override fun onStop() {
        if (::player.isInitialized) { player.pause(); saveCurrent() }
        super.onStop()
    }

    override fun onDestroy() {
        if (::player.isInitialized) player.release()
        super.onDestroy()
    }

    private fun seekBy(ms: Long) {
        val d = player.duration.takeIf { it > 0 } ?: Long.MAX_VALUE
        player.seekTo((player.currentPosition + ms).coerceIn(0L, d))
    }

    private val SPEEDS = listOf(0.5f, 0.75f, 1f, 1.25f, 1.5f, 2f)
    private val RESIZES = listOf(
        AspectRatioFrameLayout.RESIZE_MODE_FIT, AspectRatioFrameLayout.RESIZE_MODE_ZOOM, AspectRatioFrameLayout.RESIZE_MODE_FILL,
    )

    @Composable
    private fun Screen() {
        val st = Prefs.settings.value
        val am = remember { getSystemService(AudioManager::class.java) }
        val maxVol = remember { am.getStreamMaxVolume(AudioManager.STREAM_MUSIC) }
        var volF by remember { mutableFloatStateOf(am.getStreamVolume(AudioManager.STREAM_MUSIC).toFloat()) }
        var show by remember { mutableStateOf(true) }
        var locked by remember { mutableStateOf(false) }
        var touch by remember { mutableIntStateOf(0) }
        var pos by remember { mutableLongStateOf(0L) }
        var dur by remember { mutableLongStateOf(0L) }
        var seeking by remember { mutableStateOf(false) }
        var seekValue by remember { mutableFloatStateOf(0f) }
        var speed by remember { mutableFloatStateOf(player.playbackParameters.speed) }
        var fit by remember { mutableIntStateOf(0) }
        var hud by remember { mutableStateOf("") }
        var leftSide by remember { mutableStateOf(true) }
        var subsOn by remember { mutableStateOf(true) }
        var markerDialog by remember { mutableStateOf(false) }
        var markers by remember { mutableStateOf(emptyList<Long>()) }

        LaunchedEffect(show, playingState) {
            while (show) {
                if (!seeking) { pos = player.currentPosition; dur = player.duration.coerceAtLeast(0) }
                delay(300)
            }
        }
        LaunchedEffect(show, playingState, touch, seeking) {
            if (show && playingState && !seeking) { delay(3500); show = false }
        }
        LaunchedEffect(hud) { if (hud.isNotEmpty()) { delay(800); hud = "" } }

        Box(Modifier.fillMaxSize().background(Color.Black)) {
            AndroidView(
                factory = { ctx ->
                    PlayerView(ctx).apply {
                        useController = false
                        this.player = this@VideoPlayerActivity.player
                    }
                },
                update = { it.resizeMode = RESIZES[fit] },
                modifier = Modifier.fillMaxSize(),
            )
            if (!inPip) {
                Box(
                    Modifier.fillMaxSize()
                        .pointerInput(locked) {
                            detectTapGestures(
                                onTap = { show = !show; touch++ },
                                onDoubleTap = { o ->
                                    if (!locked) {
                                        if (o.x < size.width / 2) { seekBy(-10_000); hud = "−10s" } else { seekBy(10_000); hud = "+10s" }
                                    }
                                },
                            )
                        }
                        .pointerInput(locked) {
                            if (!locked) detectVerticalDragGestures(
                                onDragStart = { leftSide = it.x < size.width / 2 },
                            ) { _, dy ->
                                val delta = -dy / size.height
                                if (leftSide) {
                                    bright = ((if (bright < 0) 0.5f else bright) + delta).coerceIn(0.02f, 1f)
                                    window.attributes = window.attributes.apply { screenBrightness = bright }
                                    hud = "Brightness ${(bright * 100).roundToInt()}%"
                                } else {
                                    volF = (volF + delta * maxVol * 1.3f).coerceIn(0f, maxVol.toFloat())
                                    am.setStreamVolume(AudioManager.STREAM_MUSIC, volF.roundToInt(), 0)
                                    hud = "Volume ${(volF / maxVol * 100).roundToInt()}%"
                                }
                            }
                        },
                )

                AnimatedVisibility(show && !locked, enter = fadeIn(), exit = fadeOut()) {
                    Box(Modifier.fillMaxSize().background(Brush.verticalGradient(listOf(Color(0x99000000), Color.Transparent, Color(0xB3000000))))) {
                        // Top bar: back, title, lock (all small)
                        Row(
                            Modifier.align(Alignment.TopCenter).fillMaxWidth().statusBarsPadding().padding(horizontal = 12.dp, vertical = 4.dp),
                            verticalAlignment = Alignment.CenterVertically,
                        ) {
                            CBtn(Icons.AutoMirrored.Rounded.ArrowBack, "Back", 36.dp) { finish() }
                            Spacer(Modifier.width(10.dp))
                            Text(title, color = Color.White, fontSize = 14.sp, fontWeight = FontWeight.SemiBold, maxLines = 1, modifier = Modifier.weight(1f))
                            CBtn(Icons.Rounded.Lock, "Lock controls", 36.dp) { locked = true; show = true }
                        }
                        // Centre: small previous / play / next
                        Row(Modifier.align(Alignment.Center), horizontalArrangement = Arrangement.spacedBy(26.dp), verticalAlignment = Alignment.CenterVertically) {
                            CBtn(Icons.Rounded.SkipPrevious, "Previous", 38.dp) { touch++; player.seekToPreviousMediaItem() }
                            CBtn(if (playingState) Icons.Rounded.Pause else Icons.Rounded.PlayArrow, "Play or pause", 52.dp) {
                                touch++; if (player.isPlaying) player.pause() else player.play()
                            }
                            CBtn(Icons.Rounded.SkipNext, "Next", 38.dp) { touch++; player.seekToNextMediaItem() }
                        }
                        // Bottom: seek bar, then a small row of tools
                        Column(Modifier.align(Alignment.BottomCenter).fillMaxWidth().navigationBarsPadding().padding(horizontal = 18.dp, vertical = 4.dp)) {
                            Row(verticalAlignment = Alignment.CenterVertically) {
                                Text(fmtTime(if (seeking) (seekValue * dur).toLong() else pos), color = Color.White, fontSize = 11.sp)
                                Slider(
                                    value = if (seeking) seekValue else if (dur > 0) (pos.toFloat() / dur).coerceIn(0f, 1f) else 0f,
                                    onValueChange = { seeking = true; seekValue = it },
                                    onValueChangeFinished = { player.seekTo((seekValue * dur).toLong()); pos = (seekValue * dur).toLong(); seeking = false },
                                    modifier = Modifier.weight(1f).padding(horizontal = 6.dp).height(24.dp),
                                    colors = SliderDefaults.colors(
                                        thumbColor = Neu.accent, activeTrackColor = Neu.accent, inactiveTrackColor = Color(0x55FFFFFF),
                                    ),
                                )
                                Text(fmtTime(dur), color = Color.White, fontSize = 11.sp)
                            }
                            Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(10.dp, Alignment.CenterHorizontally), verticalAlignment = Alignment.CenterVertically) {
                                Chip("${speed}x") {
                                    touch++
                                    speed = SPEEDS[(SPEEDS.indexOf(speed).coerceAtLeast(0) + 1) % SPEEDS.size]
                                    player.setPlaybackSpeed(speed)
                                }
                                Chip(listOf("Fit", "Zoom", "Stretch")[fit]) { touch++; fit = (fit + 1) % RESIZES.size }
                                CBtn(Icons.Rounded.ScreenRotation, "Rotate", 30.dp) {
                                    touch++
                                    userRotated = true; landscape = !landscape
                                    requestedOrientation = if (landscape) ActivityInfo.SCREEN_ORIENTATION_SENSOR_LANDSCAPE
                                    else ActivityInfo.SCREEN_ORIENTATION_SENSOR_PORTRAIT
                                }
                                if (st.videoExtras) {
                                    CBtn(Icons.Rounded.BookmarkAdd, "Add scene marker", 30.dp) {
                                        touch++
                                        val p = player.currentPosition
                                        saveMarkers((loadMarkers() + p).distinct().sorted())
                                        hud = "Marker added ${fmtTime(p)}"
                                    }
                                    CBtn(Icons.Rounded.Bookmarks, "Scene markers", 30.dp) { touch++; markers = loadMarkers(); markerDialog = true }
                                    CBtn(if (subsOn) Icons.Rounded.Subtitles else Icons.Rounded.SubtitlesOff, "Subtitles", 30.dp) {
                                        touch++
                                        subsOn = !subsOn
                                        player.trackSelectionParameters = player.trackSelectionParameters.buildUpon()
                                            .setTrackTypeDisabled(C.TRACK_TYPE_TEXT, !subsOn).build()
                                        hud = if (subsOn) "Subtitles on" else "Subtitles off"
                                    }
                                    CBtn(Icons.Rounded.PictureInPictureAlt, "Picture in picture", 30.dp) { enterPip() }
                                }
                            }
                        }
                    }
                }
                if (locked && show) {
                    Box(Modifier.align(Alignment.CenterEnd).padding(24.dp)) {
                        CBtn(Icons.Rounded.LockOpen, "Unlock controls", 40.dp) { locked = false; touch++ }
                    }
                }
                if (hud.isNotEmpty()) {
                    Box(
                        Modifier.align(Alignment.Center).background(Color(0x99000000), RoundedCornerShape(14.dp))
                            .padding(horizontal = 18.dp, vertical = 10.dp),
                    ) { Text(hud, color = Color.White, fontSize = 16.sp, fontWeight = FontWeight.SemiBold) }
                }
            }
        }

        if (markerDialog) {
            AlertDialog(
                onDismissRequest = { markerDialog = false },
                title = { Text("Scene markers") },
                text = {
                    if (markers.isEmpty()) Text("No markers yet. Use the bookmark button while watching.")
                    else LazyColumn(Modifier.heightIn(max = 280.dp)) {
                        items(markers.size) { i ->
                            Row(Modifier.fillMaxWidth().clickable { player.seekTo(markers[i]); markerDialog = false }.padding(vertical = 12.dp), verticalAlignment = Alignment.CenterVertically) {
                                Text(fmtTime(markers[i]), modifier = Modifier.weight(1f))
                                TextButton({ val n = markers.toMutableList().also { it.removeAt(i) }; saveMarkers(n); markers = n }) { Text("Delete") }
                            }
                        }
                    }
                },
                confirmButton = { TextButton({ markerDialog = false }) { Text("Close") } },
                containerColor = Neu.surface,
            )
        }
    }

    @Composable
    private fun CBtn(icon: ImageVector, desc: String, size: androidx.compose.ui.unit.Dp = 36.dp, onClick: () -> Unit) {
        Box(
            Modifier.size(size).clip(CircleShape).background(Color(0x55000000)).clickable(onClick = onClick),
            contentAlignment = Alignment.Center,
        ) { Icon(icon, desc, tint = Color.White, modifier = Modifier.size(size * 0.5f)) }
    }

    @Composable
    private fun Chip(label: String, onClick: () -> Unit) {
        Box(
            Modifier.clip(RoundedCornerShape(16.dp)).background(Color(0x55000000)).clickable(onClick = onClick)
                .padding(horizontal = 12.dp, vertical = 5.dp),
        ) { Text(label, color = Color.White, fontSize = 12.sp, fontWeight = FontWeight.SemiBold) }
    }
}
```

---

## 14. `app/src/main/java/com/jibon/xeno/XenoApp.kt`

```kotlin
package com.jibon.xeno

import android.app.Application
import android.content.Context
import android.content.Intent
import coil.ImageLoader
import coil.ImageLoaderFactory
import coil.memory.MemoryCache
import com.jibon.xeno.data.PlayItem
import com.jibon.xeno.data.PlaylistStore
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.data.VideoItem
import com.jibon.xeno.data.VideoQueue
import com.jibon.xeno.data.toPlayItem
import com.jibon.xeno.playback.MusicController
import com.jibon.xeno.ui.Thumb
import com.jibon.xeno.ui.ThemeManager
import com.jibon.xeno.ui.ThumbFetcher

class XenoApp : Application(), ImageLoaderFactory {
    lateinit var music: MusicController
        private set

    override fun onCreate() {
        super.onCreate()
        Prefs.init(this)
        PlaylistStore.load()
        ThemeManager.apply(Prefs.settings.value.themeMode)
        music = MusicController(this)
    }

    override fun newImageLoader(): ImageLoader = ImageLoader.Builder(this)
        .components { add(ThumbFetcher.Factory(this@XenoApp), Thumb::class.java) }
        .memoryCache { MemoryCache.Builder(this@XenoApp).maxSizePercent(0.15).build() }
        .allowRgb565(true)
        .crossfade(false)
        .build()
}

val Context.xeno: XenoApp get() = applicationContext as XenoApp

fun Context.openVideos(list: List<VideoItem>, index: Int) {
    VideoQueue.items = list.map { it.toPlayItem() }
    VideoQueue.start = index
    startActivity(Intent(this, VideoPlayerActivity::class.java))
}
```

---

## 15. `app/src/main/java/com/jibon/xeno/data/MainViewModel.kt`

```kotlin
package com.jibon.xeno.data

import android.app.Application
import android.database.ContentObserver
import android.os.Handler
import android.os.Looper
import android.provider.MediaStore
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableLongStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.FlowPreview
import kotlinx.coroutines.Job
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.debounce
import kotlinx.coroutines.flow.flowOn
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext

class MainViewModel(app: Application) : AndroidViewModel(app) {
    val videos = MutableStateFlow<List<VideoItem>>(emptyList())
    val audios = MutableStateFlow<List<AudioItem>>(emptyList())
    val folders = MutableStateFlow<List<FolderInfo>>(emptyList())
    val scanning = MutableStateFlow(false)
    val loaded = MutableStateFlow(false)
    val tick = MutableStateFlow(0)

    var selectedFolder by mutableStateOf<String?>(null)
    var selectedPlaylist by mutableLongStateOf(-1L)
    var addTarget by mutableStateOf<Long?>(null)

    val query = MutableStateFlow("")
    private var lastScan = 0L
    private var lastDeep = 0L

    @OptIn(FlowPreview::class)
    val results: StateFlow<SearchResults> =
        combine(query.debounce(200), videos, audios) { q, v, a ->
            val s = q.trim().lowercase()
            if (s.isEmpty()) SearchResults()
            else SearchResults(
                v.filter { it.title.lowercase().contains(s) || it.folder.lowercase().contains(s) }.take(100),
                a.filter {
                    it.title.lowercase().contains(s) || it.artist.lowercase().contains(s) ||
                        it.album.lowercase().contains(s)
                }.take(100),
            )
        }.flowOn(Dispatchers.Default)
            .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), SearchResults())

    fun bumpTick() = tick.update { it + 1 }

    /** Any change in MediaStore (new download, copied file, deleted file) triggers a quiet rescan. */
    private val observer = object : ContentObserver(Handler(Looper.getMainLooper())) {
        override fun onChange(selfChange: Boolean) { requestRescan() }
    }
    private var rescanJob: Job? = null

    init {
        val cr = app.contentResolver
        cr.registerContentObserver(MediaStore.Video.Media.EXTERNAL_CONTENT_URI, true, observer)
        cr.registerContentObserver(MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, true, observer)
    }

    private fun requestRescan() {
        rescanJob?.cancel()
        rescanJob = viewModelScope.launch {
            delay(1500)
            while (scanning.value) delay(500)
            scan(force = true, deep = true)
        }
    }

    /** Called on app start and every time the app comes to the front. Cheap; the storage walk runs at most every 30 s. */
    fun autoScan() {
        val deep = System.currentTimeMillis() - lastDeep > 30_000
        scan(force = true, deep = deep)
    }

    override fun onCleared() {
        getApplication<Application>().contentResolver.unregisterContentObserver(observer)
        super.onCleared()
    }

    /**
     * @param deep also look for media files on storage that are not in MediaStore yet and hand them to the system scanner.
     */
    fun scan(force: Boolean = false, deep: Boolean = false) {
        if (scanning.value) return
        if (!force && System.currentTimeMillis() - lastScan < 15_000) return
        scanning.value = true
        if (deep) lastDeep = System.currentTimeMillis()
        viewModelScope.launch {
            val app = getApplication<Application>()
            val minMs = Prefs.settings.value.minAudioSec * 1000L
            val r = withContext(Dispatchers.IO) {
                try {
                    if (deep) MediaRepository.indexNewFiles(app)
                    val v = MediaRepository.videos(app.contentResolver)
                    val a = MediaRepository.audios(app.contentResolver, minMs)
                    Triple(v, a, MediaRepository.folders(v, a))
                } catch (e: Exception) {
                    null
                }
            }
            if (r != null) {
                videos.value = r.first
                audios.value = r.second
                folders.value = r.third
            }
            lastScan = System.currentTimeMillis()
            loaded.value = true
            scanning.value = false
        }
    }
}
```

---

## 16. `app/src/main/java/com/jibon/xeno/data/MediaRepository.kt`

```kotlin
package com.jibon.xeno.data

import android.content.ContentResolver
import android.content.Context
import android.media.MediaScannerConnection
import android.os.Environment
import java.io.File
import android.provider.MediaStore
import android.provider.MediaStore.Audio.Media as AM
import android.provider.MediaStore.Video.Media as VM

/** Real MediaStore scanning. Always call from a background dispatcher. */
object MediaRepository {

    fun videos(cr: ContentResolver): List<VideoItem> {
        val out = ArrayList<VideoItem>(512)
        val proj = arrayOf(VM._ID, VM.DISPLAY_NAME, VM.DURATION, VM.SIZE, VM.RELATIVE_PATH, VM.DATE_ADDED)
        cr.query(VM.EXTERNAL_CONTENT_URI, proj, "${VM.DURATION} > 0", null, "${VM.DATE_ADDED} DESC")?.use { c ->
            val iId = c.getColumnIndexOrThrow(VM._ID)
            val iName = c.getColumnIndexOrThrow(VM.DISPLAY_NAME)
            val iDur = c.getColumnIndexOrThrow(VM.DURATION)
            val iSize = c.getColumnIndexOrThrow(VM.SIZE)
            val iPath = c.getColumnIndexOrThrow(VM.RELATIVE_PATH)
            val iDate = c.getColumnIndexOrThrow(VM.DATE_ADDED)
            while (c.moveToNext()) {
                val name = c.getString(iName) ?: "Video"
                out.add(
                    VideoItem(
                        id = c.getLong(iId),
                        title = name.substringBeforeLast('.'),
                        durationMs = c.getLong(iDur),
                        sizeBytes = c.getLong(iSize),
                        folder = c.getString(iPath) ?: "",
                        dateAdded = c.getLong(iDate),
                    )
                )
            }
        }
        return out
    }

    fun audios(cr: ContentResolver, minMs: Long): List<AudioItem> {
        val out = ArrayList<AudioItem>(1024)
        val proj = arrayOf(
            AM._ID, AM.TITLE, AM.ARTIST, AM.ALBUM, AM.ALBUM_ID, AM.DURATION, AM.RELATIVE_PATH, AM.DATE_ADDED,
        )
        val sel = "${AM.IS_MUSIC} != 0 AND ${AM.DURATION} >= ?"
        cr.query(AM.EXTERNAL_CONTENT_URI, proj, sel, arrayOf(minMs.toString()), null)?.use { c ->
            val iId = c.getColumnIndexOrThrow(AM._ID)
            val iTitle = c.getColumnIndexOrThrow(AM.TITLE)
            val iArtist = c.getColumnIndexOrThrow(AM.ARTIST)
            val iAlbum = c.getColumnIndexOrThrow(AM.ALBUM)
            val iAlbumId = c.getColumnIndexOrThrow(AM.ALBUM_ID)
            val iDur = c.getColumnIndexOrThrow(AM.DURATION)
            val iPath = c.getColumnIndexOrThrow(AM.RELATIVE_PATH)
            val iDate = c.getColumnIndexOrThrow(AM.DATE_ADDED)
            while (c.moveToNext()) {
                val artist = c.getString(iArtist)
                val album = c.getString(iAlbum)
                out.add(
                    AudioItem(
                        id = c.getLong(iId),
                        title = c.getString(iTitle) ?: "Unknown",
                        artist = if (artist == null || artist == MediaStore.UNKNOWN_STRING) "Unknown artist" else artist,
                        album = if (album == null || album == MediaStore.UNKNOWN_STRING) "Unknown album" else album,
                        albumId = c.getLong(iAlbumId),
                        durationMs = c.getLong(iDur),
                        folder = c.getString(iPath) ?: "",
                        dateAdded = c.getLong(iDate),
                    )
                )
            }
        }
        out.sortBy { it.title.lowercase() }
        return out
    }

    fun folders(v: List<VideoItem>, a: List<AudioItem>): List<FolderInfo> {
        val vg = v.groupBy { it.folder }
        val ag = a.groupBy { it.folder }
        return (vg.keys + ag.keys)
            .map { FolderInfo(it, vg[it].orEmpty(), ag[it].orEmpty()) }
            .sortedBy { folderName(it.path).lowercase() }
    }

    private val submitted = HashSet<String>()

    private val MEDIA_EXT = setOf(
        "mp4", "mkv", "avi", "webm", "3gp", "mov", "m4v", "flv", "ts", "wmv",
        "mp3", "m4a", "aac", "wav", "flac", "ogg", "opus", "wma", "amr",
    )

    /**
     * Files that exist on storage but are not in MediaStore yet (copied by a file manager, downloaded, SD card...).
     * They are handed to the system media scanner, which makes them appear in the library automatically.
     */
    fun indexNewFiles(ctx: Context, limit: Int = 400): Int {
        val known = HashSet<String>(4096)
        for (uri in listOf(VM.EXTERNAL_CONTENT_URI, AM.EXTERNAL_CONTENT_URI)) {
            ctx.contentResolver.query(uri, arrayOf(MediaStore.MediaColumns.DATA), null, null, null)?.use { c ->
                while (c.moveToNext()) c.getString(0)?.let { known.add(it) }
            }
        }
        val found = ArrayList<String>()
        fun walk(dir: File, depth: Int) {
            if (depth > 5 || found.size >= limit) return
            val kids = dir.listFiles() ?: return
            if (kids.any { it.name == ".nomedia" }) return
            for (f in kids) {
                if (found.size >= limit) return
                if (f.name.startsWith(".")) continue
                if (f.isDirectory) {
                    if (f.name != "Android") walk(f, depth + 1)
                } else if (f.extension.lowercase() in MEDIA_EXT && f.length() > 0 && f.path !in known && f.path !in submitted) {
                    found.add(f.path)
                }
            }
        }
        try { walk(Environment.getExternalStorageDirectory(), 0) } catch (_: Exception) { }
        submitted.addAll(found)
        if (found.isNotEmpty()) MediaScannerConnection.scanFile(ctx, found.toTypedArray(), null, null)
        return found.size
    }
}
```

---

## 17. `app/src/main/java/com/jibon/xeno/data/Models.kt`

```kotlin
package com.jibon.xeno.data

import android.content.ContentUris
import android.net.Uri
import android.provider.MediaStore
import androidx.compose.runtime.Immutable

private val ALBUM_ART_BASE: Uri = Uri.parse("content://media/external/audio/albumart")

@Immutable
data class VideoItem(
    val id: Long,
    val title: String,
    val durationMs: Long,
    val sizeBytes: Long,
    val folder: String,
    val dateAdded: Long,
) {
    val uri: Uri = ContentUris.withAppendedId(MediaStore.Video.Media.EXTERNAL_CONTENT_URI, id)
}

@Immutable
data class AudioItem(
    val id: Long,
    val title: String,
    val artist: String,
    val album: String,
    val albumId: Long,
    val durationMs: Long,
    val folder: String,
    val dateAdded: Long,
) {
    val uri: Uri = ContentUris.withAppendedId(MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, id)
    val artUri: Uri = ContentUris.withAppendedId(ALBUM_ART_BASE, albumId)
}

@Immutable
data class FolderInfo(val path: String, val videos: List<VideoItem>, val audios: List<AudioItem>)

@Immutable
data class Playlist(val id: Long, val name: String, val ids: List<Long>)

@Immutable
data class SearchResults(val videos: List<VideoItem> = emptyList(), val audios: List<AudioItem> = emptyList())

/** One entry of the fullscreen video queue (MediaStore video or an external Uri). */
data class PlayItem(val mediaId: Long, val key: String, val uri: Uri, val title: String)

object VideoQueue {
    var items: List<PlayItem> = emptyList()
    var start: Int = 0
}

fun VideoItem.toPlayItem() = PlayItem(id, "v$id", uri, title)

fun folderName(path: String): String =
    path.trimEnd('/').substringAfterLast('/').ifEmpty { "Internal storage" }
```

---

## 18. `app/src/main/java/com/jibon/xeno/data/PlaylistStore.kt`

```kotlin
package com.jibon.xeno.data

import kotlinx.coroutines.flow.MutableStateFlow
import org.json.JSONArray
import org.json.JSONObject

object PlaylistStore {
    const val FAV = 0L
    val state = MutableStateFlow<List<Playlist>>(emptyList())

    fun load() {
        val list = ArrayList<Playlist>()
        try {
            val arr = JSONArray(Prefs.str("playlists", "[]"))
            for (i in 0 until arr.length()) {
                val o = arr.getJSONObject(i)
                val ids = o.getJSONArray("ids")
                list.add(Playlist(o.getLong("id"), o.getString("name"), List(ids.length()) { ids.getLong(it) }))
            }
        } catch (_: Exception) { }
        if (list.none { it.id == FAV }) list.add(0, Playlist(FAV, "Favorites", emptyList()))
        state.value = list
    }

    private fun commit(list: List<Playlist>) {
        state.value = list
        val arr = JSONArray()
        list.forEach { p ->
            arr.put(JSONObject().put("id", p.id).put("name", p.name).put("ids", JSONArray(p.ids)))
        }
        Prefs.putStr("playlists", arr.toString())
    }

    fun create(name: String): Long {
        val id = (state.value.maxOfOrNull { it.id } ?: 0L) + 1
        commit(state.value + Playlist(id, name.trim().ifEmpty { "Playlist $id" }, emptyList()))
        return id
    }

    fun delete(id: Long) { if (id != FAV) commit(state.value.filter { it.id != id }) }

    fun add(id: Long, audioId: Long) = if (audioId <= 0L) Unit else commit(state.value.map {
        if (it.id == id && audioId !in it.ids) it.copy(ids = it.ids + audioId) else it
    })

    fun remove(id: Long, audioId: Long) = commit(state.value.map {
        if (it.id == id) it.copy(ids = it.ids - audioId) else it
    })

    fun toggleFav(audioId: Long) {
        val fav = state.value.firstOrNull { it.id == FAV } ?: return
        if (audioId in fav.ids) remove(FAV, audioId) else add(FAV, audioId)
    }
}
```

---

## 19. `app/src/main/java/com/jibon/xeno/data/Prefs.kt`

```kotlin
package com.jibon.xeno.data

import android.app.Application
import android.content.Context
import android.content.SharedPreferences
import kotlinx.coroutines.flow.MutableStateFlow

data class AppSettings(
    val resume: Boolean = true,
    val minAudioSec: Int = 30,
    val speed: Float = 1f,
    val keepAwake: Boolean = true,
    val pauseOnUnplug: Boolean = true,
    val discSpin: Boolean = true,
    val themeMode: Int = 0,          // 0 = Auto (day/night), 1..7 = fixed theme
    val simpleMode: Boolean = false, // Playit-style: only video + audio
    val videoExtras: Boolean = false,// small extra tools in the video player
    val doubleTapOff: Boolean = true,// double-tap on music player turns the screen off
    val appLock: Boolean = false,    // ask for PIN when the app opens
    val shakeLock: Boolean = false,  // shake the phone to lock the app
    val incognito: Boolean = false,  // do not save watch history / resume positions
)

object Prefs {
    lateinit var sp: SharedPreferences
        private set
    val settings = MutableStateFlow(AppSettings())

    fun init(app: Application) {
        sp = app.getSharedPreferences("xeno", Context.MODE_PRIVATE)
        settings.value = AppSettings(
            resume = sp.getBoolean("s_resume", true),
            minAudioSec = sp.getInt("s_minsec", 30),
            speed = sp.getFloat("s_speed", 1f),
            keepAwake = sp.getBoolean("s_awake", true),
            pauseOnUnplug = sp.getBoolean("s_unplug", true),
            discSpin = sp.getBoolean("s_spin", true),
            themeMode = sp.getInt("s_theme", 0),
            simpleMode = sp.getBoolean("s_simple", false),
            videoExtras = sp.getBoolean("s_vextras", false),
            doubleTapOff = sp.getBoolean("s_dtoff", true),
            appLock = sp.getBoolean("s_applock", false),
            shakeLock = sp.getBoolean("s_shake", false),
            incognito = sp.getBoolean("s_incog", false),
        )
    }

    fun update(f: (AppSettings) -> AppSettings) {
        val s = f(settings.value)
        settings.value = s
        sp.edit()
            .putBoolean("s_resume", s.resume).putInt("s_minsec", s.minAudioSec)
            .putFloat("s_speed", s.speed).putBoolean("s_awake", s.keepAwake)
            .putBoolean("s_unplug", s.pauseOnUnplug).putBoolean("s_spin", s.discSpin)
            .putInt("s_theme", s.themeMode).putBoolean("s_simple", s.simpleMode)
            .putBoolean("s_vextras", s.videoExtras).putBoolean("s_dtoff", s.doubleTapOff)
            .putBoolean("s_applock", s.appLock).putBoolean("s_shake", s.shakeLock)
            .putBoolean("s_incog", s.incognito)
            .apply()
    }

    fun pos(key: String): Long = sp.getLong("p_$key", 0L)
    fun dur(key: String): Long = sp.getLong("d_$key", 0L)
    fun setPos(key: String, pos: Long, dur: Long) {
        sp.edit().putLong("p_$key", pos).putLong("d_$key", dur).apply()
    }
    fun clearPos(key: String) { sp.edit().remove("p_$key").remove("d_$key").apply() }
    fun progress(id: Long): Float {
        val d = dur("v$id")
        return if (d > 0) (pos("v$id") / d.toFloat()).coerceIn(0f, 1f) else 0f
    }
    fun clearHistory() {
        val e = sp.edit()
        sp.all.keys.filter { it.startsWith("p_") || it.startsWith("d_") }.forEach { e.remove(it) }
        e.remove("last_video").apply()
    }

    var lastVideoId: Long
        get() = sp.getLong("last_video", -1L)
        set(v) { sp.edit().putLong("last_video", v).apply() }

    fun str(key: String, def: String = ""): String = sp.getString(key, def) ?: def
    fun putStr(key: String, v: String) { sp.edit().putString(key, v).apply() }
    fun bool(key: String, def: Boolean): Boolean = sp.getBoolean(key, def)
    fun putBool(key: String, v: Boolean) { sp.edit().putBoolean(key, v).apply() }
}
```

---

## 20. `app/src/main/java/com/jibon/xeno/data/Vault.kt`

```kotlin
package com.jibon.xeno.data

import android.content.ContentValues
import android.content.Context
import android.content.Intent
import android.net.Uri
import android.provider.MediaStore
import android.provider.OpenableColumns
import android.webkit.MimeTypeMap
import com.jibon.xeno.VideoPlayerActivity
import java.io.File

data class VaultItem(val file: File, val isVideo: Boolean, val title: String, val originalName: String, val sizeBytes: Long)

/** Files are copied into the app's private storage (invisible to gallery and other apps). */
object Vault {
    private fun dir(ctx: Context) = File(ctx.filesDir, "vault").apply { mkdirs() }

    fun list(ctx: Context): List<VaultItem> =
        (dir(ctx).listFiles() ?: emptyArray()).mapNotNull { f ->
            val parts = f.name.split("_", limit = 3)
            if (parts.size < 3 || (parts[1] != "v" && parts[1] != "a")) null
            else VaultItem(f, parts[1] == "v", parts[2].substringBeforeLast('.'), parts[2], f.length())
        }.sortedByDescending { it.file.lastModified() }

    private fun displayName(ctx: Context, uri: Uri): String? =
        ctx.contentResolver.query(uri, arrayOf(OpenableColumns.DISPLAY_NAME), null, null, null)?.use {
            if (it.moveToFirst()) it.getString(0) else null
        }

    fun add(ctx: Context, uri: Uri, isVideo: Boolean): Boolean {
        val name = (displayName(ctx, uri) ?: return false).replace("_", " ")
        val out = File(dir(ctx), "${System.nanoTime()}_${if (isVideo) "v" else "a"}_$name")
        return try {
            val copied = ctx.contentResolver.openInputStream(uri)?.use { i -> out.outputStream().use { o -> i.copyTo(o) } }
            if (copied == null) { out.delete(); false } else true
        } catch (e: Exception) {
            out.delete(); false
        }
    }

    fun delete(item: VaultItem): Boolean = item.file.delete()

    /** Puts the file back into the normal library (Movies/XENO or Music/XENO) and removes it from the vault. */
    fun restore(ctx: Context, item: VaultItem): Boolean {
        return try {
            val ext = item.originalName.substringAfterLast('.', "").lowercase()
            val mime = MimeTypeMap.getSingleton().getMimeTypeFromExtension(ext) ?: if (item.isVideo) "video/mp4" else "audio/mpeg"
            val values = ContentValues().apply {
                put(MediaStore.MediaColumns.DISPLAY_NAME, item.originalName)
                put(MediaStore.MediaColumns.MIME_TYPE, mime)
                put(MediaStore.MediaColumns.RELATIVE_PATH, if (item.isVideo) "Movies/XENO" else "Music/XENO")
            }
            val coll = if (item.isVideo) MediaStore.Video.Media.EXTERNAL_CONTENT_URI else MediaStore.Audio.Media.EXTERNAL_CONTENT_URI
            val uri = ctx.contentResolver.insert(coll, values) ?: return false
            ctx.contentResolver.openOutputStream(uri)?.use { o -> item.file.inputStream().use { it.copyTo(o) } }
            item.file.delete()
            true
        } catch (e: Exception) {
            false
        }
    }
}

fun Context.openVaultVideos(list: List<VaultItem>, index: Int) {
    VideoQueue.items = list.map { PlayItem(-1L, "vault:" + it.file.name, Uri.fromFile(it.file), it.title) }
    VideoQueue.start = index
    startActivity(Intent(this, VideoPlayerActivity::class.java))
}
```

---

## 21. `app/src/main/java/com/jibon/xeno/playback/EqEngine.kt`

```kotlin
package com.jibon.xeno.playback

import android.media.audiofx.Equalizer
import com.jibon.xeno.data.Prefs
import kotlinx.coroutines.flow.MutableStateFlow

/** Real system Equalizer attached to the ExoPlayer audio session. */
object EqEngine {
    data class UiState(
        val available: Boolean = false,
        val enabled: Boolean = true,
        val min: Int = -1500,
        val max: Int = 1500,
        val freqs: List<Int> = emptyList(),
        val levels: List<Int> = emptyList(),
        val presets: List<String> = emptyList(),
        val preset: Int = -1,
    )

    val state = MutableStateFlow(UiState())
    private var eq: Equalizer? = null

    fun attach(sessionId: Int) {
        if (sessionId == 0 || sessionId == -1) return
        release()
        try {
            val e = Equalizer(0, sessionId)
            val bands = e.getNumberOfBands().toInt()
            val range = e.getBandLevelRange()
            val saved = Prefs.str("eq_levels").split(",").mapNotNull { it.toIntOrNull() }
            val enabled = Prefs.bool("eq_enabled", true)
            if (saved.size == bands) {
                saved.forEachIndexed { i, l -> e.setBandLevel(i.toShort(), l.coerceIn(range[0].toInt(), range[1].toInt()).toShort()) }
            }
            e.setEnabled(enabled)
            eq = e
            state.value = UiState(
                available = true, enabled = enabled,
                min = range[0].toInt(), max = range[1].toInt(),
                freqs = List(bands) { e.getCenterFreq(it.toShort()) / 1000 },
                levels = List(bands) { e.getBandLevel(it.toShort()).toInt() },
                presets = List(e.getNumberOfPresets().toInt()) { e.getPresetName(it.toShort()) },
                preset = Prefs.sp.getInt("eq_preset", -1),
            )
        } catch (_: Exception) {
            state.value = UiState()
        }
    }

    fun release() {
        try { eq?.release() } catch (_: Exception) { }
        eq = null
        state.value = UiState()
    }

    fun setEnabled(on: Boolean) {
        eq?.setEnabled(on)
        state.value = state.value.copy(enabled = on)
        Prefs.putBool("eq_enabled", on)
    }

    fun setBand(i: Int, level: Int) {
        val e = eq ?: return
        val l = level.coerceIn(state.value.min, state.value.max)
        e.setBandLevel(i.toShort(), l.toShort())
        state.value = state.value.copy(levels = state.value.levels.toMutableList().also { it[i] = l }, preset = -1)
    }

    fun usePreset(p: Int) {
        val e = eq ?: return
        e.usePreset(p.toShort())
        state.value = state.value.copy(
            levels = List(state.value.freqs.size) { e.getBandLevel(it.toShort()).toInt() }, preset = p,
        )
        save()
    }

    fun reset() {
        val e = eq ?: return
        state.value.freqs.indices.forEach { e.setBandLevel(it.toShort(), 0) }
        state.value = state.value.copy(levels = List(state.value.freqs.size) { 0 }, preset = -1)
        save()
    }

    fun save() {
        Prefs.putStr("eq_levels", state.value.levels.joinToString(","))
        Prefs.sp.edit().putInt("eq_preset", state.value.preset).apply()
    }
}
```

---

## 22. `app/src/main/java/com/jibon/xeno/playback/MusicController.kt`

```kotlin
@file:OptIn(UnstableApi::class)

package com.jibon.xeno.playback

import android.app.Application
import android.content.ComponentName
import android.net.Uri
import androidx.core.content.ContextCompat
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.common.MediaMetadata
import androidx.media3.common.Player
import androidx.media3.common.util.UnstableApi
import androidx.media3.session.MediaController
import androidx.media3.session.SessionToken
import com.google.common.util.concurrent.ListenableFuture
import com.jibon.xeno.data.AudioItem
import com.jibon.xeno.data.VaultItem
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext

data class NowPlaying(
    val hasItem: Boolean = false,
    val id: Long = -1,
    val title: String = "",
    val artist: String = "",
    val isPlaying: Boolean = false,
    val shuffle: Boolean = false,
    val repeat: Int = Player.REPEAT_MODE_OFF,
    val durationMs: Long = 0,
    val sleepEndsAt: Long = 0,
)

/** Talks to [PlaybackService] through a MediaController. UI never touches the ExoPlayer directly. */
class MusicController(private val app: Application) {
    private var future: ListenableFuture<MediaController>? = null
    private var c: MediaController? = null
    private val pending = ArrayList<(MediaController) -> Unit>()
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)
    private var sleepJob: Job? = null
    val state = MutableStateFlow(NowPlaying())

    private val listener = object : Player.Listener {
        override fun onEvents(player: Player, events: Player.Events) { publish(player) }
    }

    fun connect() {
        if (future != null) return
        val token = SessionToken(app, ComponentName(app, PlaybackService::class.java))
        val f = MediaController.Builder(app, token).buildAsync()
        future = f
        f.addListener({
            try {
                val mc = f.get()
                c = mc
                mc.addListener(listener)
                publish(mc)
                pending.forEach { it(mc) }
                pending.clear()
            } catch (_: Exception) {
                future = null
            }
        }, ContextCompat.getMainExecutor(app))
    }

    fun release() {
        c?.removeListener(listener)
        future?.let { MediaController.releaseFuture(it) }
        future = null
        c = null
        pending.clear()
    }

    private fun withController(block: (MediaController) -> Unit) {
        val mc = c
        if (mc != null) block(mc) else { pending.add(block); connect() }
    }

    private fun publish(p: Player) {
        val item = p.currentMediaItem
        state.update {
            it.copy(
                hasItem = item != null,
                id = item?.mediaId?.toLongOrNull() ?: -1,
                title = item?.mediaMetadata?.title?.toString().orEmpty(),
                artist = item?.mediaMetadata?.artist?.toString().orEmpty(),
                isPlaying = p.isPlaying,
                shuffle = p.shuffleModeEnabled,
                repeat = p.repeatMode,
                durationMs = p.duration.coerceAtLeast(0),
            )
        }
    }

    private fun AudioItem.toMediaItem(): MediaItem = MediaItem.Builder()
        .setMediaId(id.toString())
        .setUri(uri)
        .setRequestMetadata(MediaItem.RequestMetadata.Builder().setMediaUri(uri).build())
        .setMediaMetadata(
            MediaMetadata.Builder().setTitle(title).setArtist(artist).setAlbumTitle(album).setArtworkUri(artUri).build()
        ).build()

    fun playAudio(items: List<AudioItem>, start: Int, shuffle: Boolean? = null) {
        if (items.isEmpty()) return
        scope.launch {
            val mi = withContext(Dispatchers.Default) { items.map { it.toMediaItem() } }
            withController {
                if (shuffle != null) it.shuffleModeEnabled = shuffle
                it.setMediaItems(mi, start.coerceIn(0, mi.lastIndex), C.TIME_UNSET)
                it.prepare()
                it.play()
            }
        }
    }

    /** Plays files from the Secret Vault (private storage). */
    fun playFiles(items: List<VaultItem>, start: Int) {
        if (items.isEmpty()) return
        val mi = items.map {
            val u = Uri.fromFile(it.file)
            MediaItem.Builder().setMediaId("-1").setUri(u)
                .setRequestMetadata(MediaItem.RequestMetadata.Builder().setMediaUri(u).build())
                .setMediaMetadata(MediaMetadata.Builder().setTitle(it.title).setArtist("Secret Vault").build())
                .build()
        }
        withController {
            it.setMediaItems(mi, start.coerceIn(0, mi.lastIndex), C.TIME_UNSET)
            it.prepare()
            it.play()
        }
    }

    fun toggle() { c?.let { if (it.isPlaying) it.pause() else it.play() } }
    fun next() { c?.seekToNext() }
    fun prev() { c?.seekToPrevious() }
    fun seek(ms: Long) { c?.seekTo(ms) }
    fun position(): Long = c?.currentPosition ?: 0L
    fun toggleShuffle() { c?.let { it.shuffleModeEnabled = !it.shuffleModeEnabled } }
    fun cycleRepeat() {
        c?.let {
            it.repeatMode = when (it.repeatMode) {
                Player.REPEAT_MODE_OFF -> Player.REPEAT_MODE_ALL
                Player.REPEAT_MODE_ALL -> Player.REPEAT_MODE_ONE
                else -> Player.REPEAT_MODE_OFF
            }
        }
    }

    fun pause() { c?.pause() }

    fun setSleep(minutes: Int) {
        sleepJob?.cancel()
        if (minutes <= 0) { state.update { it.copy(sleepEndsAt = 0) }; return }
        val end = System.currentTimeMillis() + minutes * 60_000L
        state.update { it.copy(sleepEndsAt = end) }
        sleepJob = scope.launch {
            delay(minutes * 60_000L)
            c?.pause()
            state.update { it.copy(sleepEndsAt = 0) }
        }
    }
}
```

---

## 23. `app/src/main/java/com/jibon/xeno/playback/PlaybackService.kt`

```kotlin
@file:OptIn(UnstableApi::class)

package com.jibon.xeno.playback

import android.app.PendingIntent
import android.content.Intent
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.common.Player
import androidx.media3.common.util.UnstableApi
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.session.MediaSession
import androidx.media3.session.MediaSessionService
import com.google.common.util.concurrent.Futures
import com.google.common.util.concurrent.ListenableFuture
import com.jibon.xeno.MainActivity
import com.jibon.xeno.data.Prefs
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.cancel
import kotlinx.coroutines.flow.distinctUntilChanged
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.launch

/** Background music playback with a system media notification, lock-screen controls and headset support. */
class PlaybackService : MediaSessionService() {
    private var session: MediaSession? = null
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main)

    override fun onCreate() {
        super.onCreate()
        val player = ExoPlayer.Builder(this)
            .setAudioAttributes(
                AudioAttributes.Builder().setUsage(C.USAGE_MEDIA).setContentType(C.AUDIO_CONTENT_TYPE_MUSIC).build(),
                true,
            )
            .setHandleAudioBecomingNoisy(Prefs.settings.value.pauseOnUnplug)
            .build()

        player.addListener(object : Player.Listener {
            override fun onAudioSessionIdChanged(audioSessionId: Int) { EqEngine.attach(audioSessionId) }
        })
        EqEngine.attach(player.audioSessionId)

        val open = PendingIntent.getActivity(
            this, 0, Intent(this, MainActivity::class.java),
            PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT,
        )
        session = MediaSession.Builder(this, player)
            .setSessionActivity(open)
            .setCallback(object : MediaSession.Callback {
                override fun onAddMediaItems(
                    mediaSession: MediaSession,
                    controller: MediaSession.ControllerInfo,
                    mediaItems: MutableList<MediaItem>,
                ): ListenableFuture<MutableList<MediaItem>> {
                    val resolved = mediaItems.map { item ->
                        val uri = item.requestMetadata.mediaUri ?: item.localConfiguration?.uri
                        if (uri != null) item.buildUpon().setUri(uri).build() else item
                    }.toMutableList()
                    return Futures.immediateFuture(resolved)
                }
            })
            .build()

        scope.launch {
            Prefs.settings.map { it.pauseOnUnplug }.distinctUntilChanged().collect {
                player.setHandleAudioBecomingNoisy(it)
            }
        }
    }

    override fun onGetSession(controllerInfo: MediaSession.ControllerInfo): MediaSession? = session

    override fun onTaskRemoved(rootIntent: Intent?) {
        val p = session?.player
        if (p == null || !p.playWhenReady || p.mediaItemCount == 0) stopSelf()
    }

    override fun onDestroy() {
        scope.cancel()
        EqEngine.release()
        session?.run {
            player.release()
            release()
        }
        session = null
        super.onDestroy()
    }
}
```

---

## 24. `app/src/main/java/com/jibon/xeno/ui/Components.kt`

```kotlin
package com.jibon.xeno.ui

import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.rounded.ArrowBack
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.Icon
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.compose.runtime.getValue
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.data.AudioItem
import com.jibon.xeno.data.VideoItem
import com.jibon.xeno.data.folderName

fun fmtTime(ms: Long): String {
    val s = (ms / 1000).coerceAtLeast(0)
    val h = s / 3600
    val m = (s % 3600) / 60
    val sec = s % 60
    return if (h > 0) "%d:%02d:%02d".format(h, m, sec) else "%d:%02d".format(m, sec)
}

fun fmtSize(b: Long): String = when {
    b >= 1L shl 30 -> "%.1f GB".format(b / (1L shl 30).toDouble())
    b >= 1L shl 20 -> "%d MB".format(b shr 20)
    else -> "%d KB".format(b shr 10)
}

@Composable
fun ScreenHeader(
    title: String, subtitle: String? = null, onBack: (() -> Unit)? = null,
    titleModifier: Modifier = Modifier,
    actions: @Composable RowScope.() -> Unit = {},
) {
    Row(
        Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 14.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        if (onBack != null) {
            NeuIconButton(Icons.AutoMirrored.Rounded.ArrowBack, "Back", onBack)
            Spacer(Modifier.width(14.dp))
        }
        Column(Modifier.weight(1f)) {
            T(title, 26, FontWeight.Bold, modifier = titleModifier)
            if (subtitle != null) T(subtitle, 13, color = Neu.sub)
        }
        Row(horizontalArrangement = Arrangement.spacedBy(12.dp), verticalAlignment = Alignment.CenterVertically, content = actions)
        // Owner badge: permanent on every main screen (not on sub-screens that already have a back button).
        if (onBack == null) {
            Spacer(Modifier.width(12.dp))
            JibonBadge(42.dp)
        }
    }
}

@Composable
fun SectionTitle(text: String) {
    T(text, 17, FontWeight.SemiBold, modifier = Modifier.padding(start = 20.dp, end = 20.dp, top = 18.dp, bottom = 4.dp))
}

@Composable
fun EmptyState(icon: ImageVector, text: String, modifier: Modifier = Modifier) {
    Column(
        modifier.fillMaxSize().padding(40.dp),
        verticalArrangement = Arrangement.Center, horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        Box(Modifier.size(84.dp).neuInset(CIRCLE), contentAlignment = Alignment.Center) {
            Icon(icon, null, tint = Neu.sub, modifier = Modifier.size(34.dp))
        }
        Spacer(Modifier.height(18.dp))
        T(text, 15, color = Neu.sub, lines = 4, align = TextAlign.Center)
    }
}

@Composable
fun VideoRow(v: VideoItem, progress: Float, onClick: () -> Unit) {
    NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, onClick) {
        Row(Modifier.padding(10.dp), verticalAlignment = Alignment.CenterVertically) {
            Box {
                Thumbnail(v.uri, Modifier.size(112.dp, 66.dp), 256, Icons.Rounded.PlayCircle)
                Box(
                    Modifier.align(Alignment.BottomEnd).padding(4.dp)
                        .background(Color(0xB323262B), RoundedCornerShape(6.dp))
                        .padding(horizontal = 5.dp, vertical = 1.dp),
                ) { T(fmtTime(v.durationMs), 10, color = Color.White) }
            }
            Spacer(Modifier.width(12.dp))
            Column(Modifier.weight(1f)) {
                T(v.title, 15, FontWeight.SemiBold, lines = 2)
                Spacer(Modifier.height(3.dp))
                T("${fmtSize(v.sizeBytes)} • ${folderName(v.folder)}", 12, color = Neu.sub)
                if (progress in 0.02f..0.97f) {
                    Spacer(Modifier.height(6.dp))
                    Box(Modifier.fillMaxWidth().height(4.dp).neuInset(CIRCLE)) {
                        Box(Modifier.fillMaxWidth(progress).fillMaxHeight().background(Neu.accent, RoundedCornerShape(2.dp)))
                    }
                }
            }
        }
    }
}

@Composable
fun AudioRow(
    a: AudioItem, active: Boolean, onClick: () -> Unit,
    trailing: ImageVector = Icons.Rounded.MoreVert, trailingDesc: String = "Add to playlist", onTrailing: () -> Unit,
) {
    NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, onClick) {
        Row(Modifier.padding(10.dp), verticalAlignment = Alignment.CenterVertically) {
            Thumbnail(a.uri, Modifier.size(52.dp), 192)
            Spacer(Modifier.width(12.dp))
            Column(Modifier.weight(1f)) {
                T(a.title, 15, FontWeight.SemiBold, color = if (active) Neu.accent else Neu.ink)
                T("${a.artist} • ${fmtTime(a.durationMs)}", 12, color = Neu.sub)
            }
            if (!(Prefs.settings.value.simpleMode && trailing == Icons.Rounded.MoreVert)) {
                NeuIconButton(trailing, trailingDesc, onTrailing, size = 38.dp)
            }
        }
    }
}

@Composable
fun VideoCard(v: VideoItem, onClick: () -> Unit) {
    NeuCard(Modifier.width(170.dp), 18.dp, 4.dp, onClick) {
        Column(Modifier.padding(8.dp)) {
            Thumbnail(v.uri, Modifier.fillMaxWidth().height(88.dp), 256, Icons.Rounded.PlayCircle)
            Spacer(Modifier.height(6.dp))
            T(v.title, 13, FontWeight.SemiBold, lines = 2)
            T(fmtTime(v.durationMs), 11, color = Neu.sub)
        }
    }
}

@Composable
fun AudioCard(a: AudioItem, onClick: () -> Unit) {
    NeuCard(Modifier.width(130.dp), 18.dp, 4.dp, onClick) {
        Column(Modifier.padding(8.dp)) {
            Thumbnail(a.uri, Modifier.fillMaxWidth().aspectRatio(1f), 256)
            Spacer(Modifier.height(6.dp))
            T(a.title, 13, FontWeight.SemiBold)
            T(a.artist, 11, color = Neu.sub)
        }
    }
}

/** Search shortcut for the main tab screens. */
@Composable
fun RowScope.TabActions(nav: (String) -> Unit) {
    NeuIconButton(Icons.Rounded.Search, "Search", { nav("search") }, size = 42.dp)
}

/** Flat grid tile used by Simple mode (like a classic video player). */
@Composable
fun VideoGridCard(v: VideoItem, progress: Float, onClick: () -> Unit) {
    Column(Modifier.fillMaxWidth().tap { onClick() }) {
        Box {
            Thumbnail(v.uri, Modifier.fillMaxWidth().aspectRatio(16f / 10f), 320, Icons.Rounded.PlayCircle, 12.dp)
            Box(
                Modifier.align(Alignment.BottomEnd).padding(6.dp)
                    .background(Color(0xB323262B), RoundedCornerShape(6.dp)).padding(horizontal = 5.dp, vertical = 1.dp),
            ) { T(fmtTime(v.durationMs), 10, color = Color.White) }
            if (progress in 0.02f..0.97f) {
                Box(Modifier.align(Alignment.BottomStart).fillMaxWidth(progress).height(3.dp).background(Neu.accent))
            }
        }
        Spacer(Modifier.height(6.dp))
        T(v.title, 13, FontWeight.SemiBold, lines = 2)
        T(fmtSize(v.sizeBytes), 11, color = Neu.sub)
    }
}
```

---

## 25. `app/src/main/java/com/jibon/xeno/ui/EqScreen.kt`

```kotlin
package com.jibon.xeno.ui

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.Equalizer
import androidx.compose.material.icons.rounded.RestartAlt
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.playback.EqEngine

@Composable
fun EqScreen(back: () -> Unit) {
    val s by EqEngine.state.collectAsStateWithLifecycle()
    Column(Modifier.fillMaxSize()) {
        ScreenHeader("Equalizer", if (s.available) "System equalizer for music playback" else null, back) {
            if (s.available) {
                NeuIconButton(Icons.Rounded.RestartAlt, "Reset", { EqEngine.reset() })
                NeuSwitch(s.enabled) { EqEngine.setEnabled(it) }
            }
        }
        if (!s.available) {
            EmptyState(Icons.Rounded.Equalizer, "The equalizer starts together with the music engine. Play a song, then come back here.")
            return@Column
        }
        if (s.presets.isNotEmpty()) {
            LazyRow(contentPadding = PaddingValues(horizontal = 20.dp, vertical = 12.dp), horizontalArrangement = Arrangement.spacedBy(12.dp)) {
                itemsIndexed(s.presets) { i, name ->
                    val sel = s.preset == i
                    NeuCard(Modifier, 22.dp, 3.dp, { EqEngine.usePreset(i) }) {
                        Box(Modifier.then(if (sel) Modifier.neuInset(22.dp) else Modifier).padding(horizontal = 18.dp, vertical = 10.dp)) {
                            T(name, 14, if (sel) FontWeight.Bold else FontWeight.Medium, if (sel) Neu.accent else Neu.ink)
                        }
                    }
                }
            }
        }
        NeuCard(Modifier.fillMaxWidth().weight(1f).padding(horizontal = 20.dp, vertical = 12.dp), 28.dp, 6.dp) {
            Row(Modifier.fillMaxSize().padding(horizontal = 8.dp, vertical = 16.dp), horizontalArrangement = Arrangement.SpaceEvenly) {
                s.freqs.forEachIndexed { i, hz ->
                    Column(Modifier.weight(1f).fillMaxHeight(), horizontalAlignment = Alignment.CenterHorizontally) {
                        T("${s.levels[i] / 100}", 12, FontWeight.SemiBold, if (s.enabled) Neu.accent else Neu.sub)
                        NeuSlider(
                            value = (s.levels[i] - s.min).toFloat() / (s.max - s.min).coerceAtLeast(1),
                            onChange = { EqEngine.setBand(i, s.min + (it * (s.max - s.min)).toInt()) },
                            modifier = Modifier.weight(1f).width(44.dp).padding(vertical = 8.dp),
                            vertical = true, onFinish = { EqEngine.save() },
                        )
                        T(if (hz >= 1000) "${hz / 1000}k" else "$hz", 12, color = Neu.sub)
                    }
                }
            }
        }
        Spacer(Modifier.height(8.dp))
    }
}
```

---

## 26. `app/src/main/java/com/jibon/xeno/ui/HomeScreen.kt`

```kotlin
package com.jibon.xeno.ui

import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.Icon
import androidx.compose.material3.LinearProgressIndicator
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.PlaylistStore
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.data.VideoItem
import com.jibon.xeno.openVideos
import com.jibon.xeno.xeno
import java.util.Calendar

@Composable
fun HomeScreen(vm: MainViewModel, nav: (String) -> Unit) {
    val ctx = LocalContext.current
    val music = ctx.xeno.music
    val videos by vm.videos.collectAsStateWithLifecycle()
    val audios by vm.audios.collectAsStateWithLifecycle()
    val scanning by vm.scanning.collectAsStateWithLifecycle()
    val loaded by vm.loaded.collectAsStateWithLifecycle()
    val tick by vm.tick.collectAsStateWithLifecycle()

    val cont: VideoItem? = remember(videos, tick) {
        videos.firstOrNull { it.id == Prefs.lastVideoId }?.takeIf { Prefs.progress(it.id) in 0.02f..0.97f }
    }
    val recentVideos = remember(videos) { videos.take(12) }
    val recentAudio = remember(audios) { audios.sortedByDescending { it.dateAdded }.take(12) }
    val greeting = remember {
        when (Calendar.getInstance().get(Calendar.HOUR_OF_DAY)) {
            in 5..11 -> "Good morning"; in 12..16 -> "Good afternoon"; in 17..21 -> "Good evening"; else -> "Good night"
        }
    }

    LazyColumn(contentPadding = PaddingValues(bottom = 24.dp)) {
        item {
            ScreenHeader(greeting, "Made by Jibon", titleModifier = Modifier.tripleTap { nav("vault") }) {
                NeuIconButton(Icons.Rounded.Search, "Search", { nav("search") })
                NeuIconButton(Icons.Rounded.Settings, "Settings", { nav("settings") })
            }
            if (scanning) {
                LinearProgressIndicator(
                    Modifier.fillMaxWidth().padding(horizontal = 20.dp).height(3.dp),
                    color = Neu.accent, trackColor = Neu.insetTop,
                )
            }
        }
        if (loaded && videos.isEmpty() && audios.isEmpty()) {
            item { Box(Modifier.fillParentMaxHeight(0.7f)) { EmptyState(Icons.Rounded.VideoLibrary, "No videos or music found on this device yet.") } }
            return@LazyColumn
        }
        item {
            Row(Modifier.padding(horizontal = 20.dp, vertical = 8.dp), horizontalArrangement = Arrangement.spacedBy(16.dp)) {
                StatCard(Modifier.weight(1f), Icons.Rounded.VideoLibrary, videos.size, "Videos") { nav("videos") }
                StatCard(Modifier.weight(1f), Icons.Rounded.LibraryMusic, audios.size, "Songs") { nav("music") }
            }
        }
        if (cont != null) {
            item {
                SectionTitle("Continue watching")
                NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 8.dp), 22.dp, 5.dp, {
                    ctx.openVideos(listOf(cont), 0)
                }) {
                    Row(Modifier.padding(12.dp), verticalAlignment = Alignment.CenterVertically) {
                        Thumbnail(cont.uri, Modifier.size(120.dp, 70.dp), 256, Icons.Rounded.PlayCircle)
                        Spacer(Modifier.width(14.dp))
                        Column(Modifier.weight(1f)) {
                            T(cont.title, 15, FontWeight.SemiBold, lines = 2)
                            Spacer(Modifier.height(8.dp))
                            LinearProgressIndicator(
                                { Prefs.progress(cont.id) }, Modifier.fillMaxWidth().height(4.dp),
                                color = Neu.accent, trackColor = Neu.insetTop,
                            )
                        }
                        Spacer(Modifier.width(10.dp))
                        Icon(Icons.Rounded.PlayArrow, "Resume", tint = Neu.accent, modifier = Modifier.size(30.dp))
                    }
                }
            }
        }
        item {
            Row(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 14.dp), horizontalArrangement = Arrangement.SpaceEvenly) {
                Quick(Icons.Rounded.Shuffle, "Shuffle") {
                    if (audios.isNotEmpty()) { music.playAudio(audios, audios.indices.random(), shuffle = true); nav("player") }
                }
                Quick(Icons.Rounded.Equalizer, "Equalizer") { nav("eq") }
                Quick(Icons.Rounded.Favorite, "Favorites") { vm.selectedPlaylist = PlaylistStore.FAV; nav("playlist") }
            }
        }
        if (recentVideos.isNotEmpty()) {
            item {
                SectionTitle("Recent videos")
                LazyRow(contentPadding = PaddingValues(horizontal = 20.dp, vertical = 10.dp), horizontalArrangement = Arrangement.spacedBy(16.dp)) {
                    items(recentVideos.size, key = { recentVideos[it].id }) { i ->
                        VideoCard(recentVideos[i]) { ctx.openVideos(recentVideos, i) }
                    }
                }
            }
        }
        if (recentAudio.isNotEmpty()) {
            item {
                SectionTitle("Recently added music")
                LazyRow(contentPadding = PaddingValues(horizontal = 20.dp, vertical = 10.dp), horizontalArrangement = Arrangement.spacedBy(16.dp)) {
                    items(recentAudio.size, key = { recentAudio[it].id }) { i ->
                        AudioCard(recentAudio[i]) { music.playAudio(recentAudio, i); nav("player") }
                    }
                }
            }
        }
    }
}

@Composable
private fun StatCard(modifier: Modifier, icon: ImageVector, count: Int, label: String, onClick: () -> Unit) {
    NeuCard(modifier, 22.dp, 5.dp, onClick) {
        Row(Modifier.padding(16.dp), verticalAlignment = Alignment.CenterVertically) {
            Box(Modifier.size(44.dp).neuInset(CIRCLE), contentAlignment = Alignment.Center) {
                Icon(icon, null, tint = Neu.accent, modifier = Modifier.size(22.dp))
            }
            Spacer(Modifier.width(12.dp))
            Column {
                T("$count", 22, FontWeight.Bold)
                T(label, 12, color = Neu.sub)
            }
        }
    }
}

@Composable
private fun Quick(icon: ImageVector, label: String, onClick: () -> Unit) {
    Column(horizontalAlignment = Alignment.CenterHorizontally) {
        NeuIconButton(icon, label, onClick, size = 56.dp)
        Spacer(Modifier.height(6.dp))
        T(label, 11, color = Neu.sub)
    }
}
```

---

## 27. `app/src/main/java/com/jibon/xeno/ui/JibonPhoto.kt`

```kotlin
package com.jibon.xeno.ui

import android.graphics.BitmapFactory
import android.util.Base64
import androidx.compose.foundation.Image
import androidx.compose.foundation.border
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.ImageBitmap
import androidx.compose.ui.graphics.asImageBitmap
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp

/**
 * Owner badge. The photo is compiled into the app (no file, no setting, no way to change it from inside the app).
 */
object JibonPhoto {
    private const val DATA = """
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
"""

    val bitmap: ImageBitmap? by lazy {
        try {
            val bytes = Base64.decode(DATA, Base64.DEFAULT)
            BitmapFactory.decodeByteArray(bytes, 0, bytes.size)?.asImageBitmap()
        } catch (e: Exception) {
            null
        }
    }
}

@Composable
fun JibonBadge(size: Dp = 42.dp, modifier: Modifier = Modifier) {
    val bmp = remember { JibonPhoto.bitmap }
    if (bmp != null) {
        Image(
            bmp, "Made by Jibon", contentScale = ContentScale.Crop,
            modifier = modifier.size(size).clip(CircleShape).border(2.dp, Neu.accent, CircleShape),
        )
    }
}
```

---

## 28. `app/src/main/java/com/jibon/xeno/ui/LibraryScreens.kt`

```kotlin
package com.jibon.xeno.ui

import androidx.activity.compose.BackHandler
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.grid.GridCells
import androidx.compose.foundation.lazy.grid.LazyVerticalGrid
import androidx.compose.foundation.lazy.grid.itemsIndexed as gridItemsIndexed
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.DropdownMenu
import androidx.compose.material3.DropdownMenuItem
import androidx.compose.material3.Icon
import androidx.compose.material3.Text
import androidx.compose.runtime.*
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.foundation.background
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.data.AudioItem
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.data.VideoItem
import com.jibon.xeno.data.folderName
import com.jibon.xeno.openVideos
import com.jibon.xeno.xeno

private val SORTS = listOf("Newest", "Name", "Size", "Duration")

@Composable
fun VideosScreen(vm: MainViewModel, nav: (String) -> Unit) {
    val ctx = LocalContext.current
    val videos by vm.videos.collectAsStateWithLifecycle()
    val tick by vm.tick.collectAsStateWithLifecycle()
    var sort by rememberSaveable { mutableIntStateOf(0) }
    var grid by rememberSaveable { mutableStateOf(true) }
    var sortMenu by remember { mutableStateOf(false) }
    val sorted = remember(videos, sort) {
        when (sort) {
            0 -> videos
            1 -> videos.sortedBy { it.title.lowercase() }
            2 -> videos.sortedByDescending { it.sizeBytes }
            else -> videos.sortedByDescending { it.durationMs }
        }
    }
    Column(Modifier.fillMaxSize()) {
        ScreenHeader("Videos", "${videos.size} videos") { TabActions(nav) }
        Row(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 4.dp), verticalAlignment = Alignment.CenterVertically) {
            Box {
                Row(
                    Modifier.neuRaised(CIRCLE, 3.dp).clip(androidx.compose.foundation.shape.CircleShape).tap { sortMenu = true }
                        .padding(start = 16.dp, end = 8.dp, top = 8.dp, bottom = 8.dp),
                    verticalAlignment = Alignment.CenterVertically,
                ) {
                    T("Sort: ${SORTS[sort]}", 13, FontWeight.SemiBold)
                    Icon(Icons.Rounded.ArrowDropDown, null, tint = Neu.sub)
                }
                DropdownMenu(sortMenu, { sortMenu = false }, containerColor = Neu.surface) {
                    SORTS.forEachIndexed { i, name ->
                        DropdownMenuItem(text = { Text(name, color = if (i == sort) Neu.accent else Neu.ink) }, onClick = { sort = i; sortMenu = false })
                    }
                }
            }
            Spacer(Modifier.weight(1f))
            NeuIconButton(if (grid) Icons.Rounded.ViewAgenda else Icons.Rounded.GridView, if (grid) "List view" else "Grid view", { grid = !grid }, size = 40.dp)
        }
        if (sorted.isEmpty()) EmptyState(Icons.Rounded.VideoLibrary, "No videos found.")
        else if (grid) LazyVerticalGrid(
            GridCells.Fixed(2), contentPadding = PaddingValues(start = 16.dp, end = 16.dp, top = 4.dp, bottom = 20.dp),
            horizontalArrangement = Arrangement.spacedBy(12.dp), verticalArrangement = Arrangement.spacedBy(14.dp),
        ) {
            gridItemsIndexed(sorted, key = { _, v -> v.id }) { i, v ->
                VideoGridCard(v, remember(v.id, tick) { Prefs.progress(v.id) }) { ctx.openVideos(sorted, i) }
            }
        }
        else LazyColumn(contentPadding = PaddingValues(bottom = 20.dp)) {
            itemsIndexed(sorted, key = { _, v -> v.id }, contentType = { _, _ -> 0 }) { i, v ->
                VideoRow(v, remember(v.id, tick) { Prefs.progress(v.id) }) { ctx.openVideos(sorted, i) }
            }
        }
    }
}

@Composable
fun MusicScreen(vm: MainViewModel, nav: (String) -> Unit) {
    val music = LocalContext.current.xeno.music
    val audios by vm.audios.collectAsStateWithLifecycle()
    val np by music.state.collectAsStateWithLifecycle()
    var mode by rememberSaveable { mutableIntStateOf(0) }
    var group by rememberSaveable { mutableStateOf<String?>(null) }
    BackHandler(group != null) { group = null }

    val groups = remember(audios, mode) {
        if (mode == 0) emptyList()
        else audios.groupBy { if (mode == 1) it.album else it.artist }.entries.sortedBy { it.key.lowercase() }
            .map { Triple(it.key, it.value.size, it.value.first()) }
    }
    val songs = remember(audios, mode, group) {
        val g = group
        if (g == null) audios else audios.filter { (if (mode == 1) it.album else it.artist) == g }
    }

    Column(Modifier.fillMaxSize()) {
        ScreenHeader(group ?: "Music", "${if (group == null && mode != 0) groups.size else songs.size} ${if (group == null && mode == 1) "albums" else if (group == null && mode == 2) "artists" else "songs"}") {
            TabActions(nav)
            if (group != null) NeuIconButton(Icons.Rounded.Close, "Close", { group = null })
        }
        if (group == null) {
            Row(Modifier.fillMaxWidth().padding(horizontal = 20.dp)) {
                listOf("Songs", "Albums", "Artists").forEachIndexed { i, label ->
                    val sel = mode == i
                    Column(Modifier.weight(1f).tap { mode = i }.padding(top = 6.dp), horizontalAlignment = Alignment.CenterHorizontally) {
                        T(label, 14, if (sel) FontWeight.Bold else FontWeight.Medium, if (sel) Neu.accent else Neu.sub)
                        Spacer(Modifier.height(6.dp))
                        Box(Modifier.fillMaxWidth().height(3.dp).background(if (sel) Neu.accent else Color.Transparent, androidx.compose.foundation.shape.RoundedCornerShape(2.dp)))
                    }
                }
            }
        }
        if (songs.isNotEmpty() && (group != null || mode == 0)) {
            Row(
                Modifier.fillMaxWidth().tap { music.playAudio(songs, songs.indices.random(), shuffle = true) }.padding(horizontal = 22.dp, vertical = 12.dp),
                verticalAlignment = Alignment.CenterVertically,
            ) {
                Icon(Icons.Rounded.Shuffle, null, tint = Neu.accent)
                Spacer(Modifier.width(12.dp))
                T("Shuffle all (${songs.size})", 15, FontWeight.SemiBold)
            }
        }
        if (audios.isEmpty()) EmptyState(Icons.Rounded.LibraryMusic, "No music found.")
        else if (group == null && mode != 0) LazyColumn(contentPadding = PaddingValues(top = 8.dp, bottom = 20.dp)) {
            items(groups, key = { it.first }, contentType = { 1 }) { (name, count, first) ->
                NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, { group = name }) {
                    Row(Modifier.padding(10.dp), verticalAlignment = Alignment.CenterVertically) {
                        Thumbnail(first.uri, Modifier.size(52.dp), 192, if (mode == 2) Icons.Rounded.Person else Icons.Rounded.Album)
                        Spacer(Modifier.width(12.dp))
                        Column(Modifier.weight(1f)) {
                            T(name, 15, FontWeight.SemiBold)
                            T("$count songs", 12, color = Neu.sub)
                        }
                        Icon(Icons.Rounded.ChevronRight, null, tint = Neu.sub)
                    }
                }
            }
        } else LazyColumn(contentPadding = PaddingValues(top = 8.dp, bottom = 20.dp)) {
            itemsIndexed(songs, key = { _, a -> a.id }, contentType = { _, _ -> 2 }) { i, a ->
                AudioRow(a, np.id == a.id, { music.playAudio(songs, i) }, onTrailing = { vm.addTarget = a.id })
            }
        }
    }
}

@Composable
fun FoldersScreen(vm: MainViewModel, nav: (String) -> Unit) {
    val folders by vm.folders.collectAsStateWithLifecycle()
    Column(Modifier.fillMaxSize()) {
        ScreenHeader("Folders", "${folders.size} folders") { TabActions(nav) }
        if (folders.isEmpty()) EmptyState(Icons.Rounded.Folder, "No media folders found.")
        else LazyColumn(contentPadding = PaddingValues(bottom = 20.dp)) {
            items(folders, key = { it.path }) { f ->
                NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, {
                    vm.selectedFolder = f.path; nav("folder")
                }) {
                    Row(Modifier.padding(14.dp), verticalAlignment = Alignment.CenterVertically) {
                        Box(Modifier.size(48.dp).neuInset(CIRCLE), contentAlignment = Alignment.Center) {
                            Icon(Icons.Rounded.Folder, null, tint = Neu.accent)
                        }
                        Spacer(Modifier.width(14.dp))
                        Column(Modifier.weight(1f)) {
                            T(folderName(f.path), 16, FontWeight.SemiBold)
                            T("${f.videos.size} videos • ${f.audios.size} songs", 12, color = Neu.sub)
                            T(f.path.ifEmpty { "/" }, 11, color = Neu.sub)
                        }
                    }
                }
            }
        }
    }
}

@Composable
fun FolderDetailScreen(vm: MainViewModel, back: () -> Unit) {
    val ctx = LocalContext.current
    val music = ctx.xeno.music
    val folders by vm.folders.collectAsStateWithLifecycle()
    val np by music.state.collectAsStateWithLifecycle()
    val tick by vm.tick.collectAsStateWithLifecycle()
    val f = folders.firstOrNull { it.path == vm.selectedFolder }
    Column(Modifier.fillMaxSize()) {
        ScreenHeader(folderName(f?.path ?: ""), "${f?.videos?.size ?: 0} videos • ${f?.audios?.size ?: 0} songs", back)
        if (f == null) EmptyState(Icons.Rounded.Folder, "This folder is empty.")
        else LazyColumn(contentPadding = PaddingValues(bottom = 20.dp)) {
            itemsIndexed(f.videos, key = { _, v -> "v${v.id}" }) { i, v ->
                VideoRow(v, remember(v.id, tick) { Prefs.progress(v.id) }) { ctx.openVideos(f.videos, i) }
            }
            itemsIndexed(f.audios, key = { _, a -> "a${a.id}" }) { i, a ->
                AudioRow(a, np.id == a.id, { music.playAudio(f.audios, i) }, onTrailing = { vm.addTarget = a.id })
            }
        }
    }
}
```

---

## 29. `app/src/main/java/com/jibon/xeno/ui/Neu.kt`

```kotlin
package com.jibon.xeno.ui

import android.graphics.Paint as NPaint
import androidx.compose.animation.core.animateDpAsState
import androidx.compose.animation.core.tween
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.clickable
import androidx.compose.foundation.gestures.awaitEachGesture
import androidx.compose.foundation.gestures.awaitFirstDown
import androidx.compose.foundation.gestures.drag
import androidx.compose.foundation.interaction.MutableInteractionSource
import androidx.compose.foundation.interaction.collectIsPressedAsState
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Icon
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.material3.lightColorScheme
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.draw.drawBehind
import androidx.compose.ui.draw.drawWithCache
import androidx.compose.ui.geometry.CornerRadius
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.drawscope.DrawScope
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.graphics.drawscope.drawIntoCanvas
import androidx.compose.ui.graphics.nativeCanvas
import androidx.compose.ui.graphics.toArgb
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.platform.LocalDensity
import androidx.compose.ui.semantics.Role
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.IntOffset
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

enum class Look { NEU, GLASS, FLAT }

class ThemeSpec(
    val id: Int,
    val name: String,
    val dark: Boolean,
    val look: Look,
    val bg: Color,
    val bg2: Color,
    val surface: Color,        // always opaque (dialogs, thumbs, knobs)
    val shadowDark: Color,
    val shadowLight: Color,
    val accent: Color,
    val ink: Color,
    val sub: Color,
    val insetTop: Color,
    val insetBottom: Color,
    val glass: Color = Color.Transparent,   // translucent card fill (GLASS look)
    val border: Color = Color.Transparent,  // 1dp card outline (GLASS / FLAT looks)
    val squareArt: Boolean = false,         // music player: big square album art instead of the vinyl disc
)

val THEMES = listOf(
    ThemeSpec(
        1, "Ivory Terracotta", false, Look.NEU,
        bg = Color(0xFFE9E4DC), bg2 = Color(0xFFE9E4DC), surface = Color(0xFFEFEBE4),
        shadowDark = Color(0xD9BDB4A5), shadowLight = Color(0xFFFFFFFF),
        accent = Color(0xFFC8613F), ink = Color(0xFF23262B), sub = Color(0xFF7F786E),
        insetTop = Color(0xFFDAD3C8), insetBottom = Color(0xFFF4F0EA),
        squareArt = true,
    ),
    ThemeSpec(
        2, "Cinestream Obsidian", true, Look.FLAT,
        bg = Color(0xFF110D0A), bg2 = Color(0xFF1E1610), surface = Color(0xFF241C15),
        shadowDark = Color(0x00000000), shadowLight = Color(0x00000000),
        accent = Color(0xFFE2B253), ink = Color(0xFFF4ECDD), sub = Color(0xFFA89E8F),
        insetTop = Color(0xFF0B0907), insetBottom = Color(0xFF0B0907),
        border = Color(0x33E2B253), squareArt = true,
    ),
    ThemeSpec(
        3, "Liquid Glass", false, Look.GLASS,
        bg = Color(0xFFCFCAFB), bg2 = Color(0xFF9F96F0), surface = Color(0xFFDDD9FC),
        shadowDark = Color(0x00000000), shadowLight = Color(0x00000000),
        accent = Color(0xFF6B58F5), ink = Color(0xFF1F1A40), sub = Color(0xFF58528A),
        insetTop = Color(0x1F1F1A40), insetBottom = Color(0x1F1F1A40),
        glass = Color(0x59FFFFFF), border = Color(0x99FFFFFF), squareArt = true,
    ),
    ThemeSpec(
        4, "3D CoverFlow", true, Look.GLASS,
        bg = Color(0xFF34343A), bg2 = Color(0xFF0F0F12), surface = Color(0xFF3E3E45),
        shadowDark = Color(0x00000000), shadowLight = Color(0x00000000),
        accent = Color(0xFFF5F5F7), ink = Color(0xFFF2F2F5), sub = Color(0xFFA0A0AB),
        insetTop = Color(0x40000000), insetBottom = Color(0x40000000),
        glass = Color(0x1AFFFFFF), border = Color(0x2EFFFFFF),
    ),
    ThemeSpec(
        5, "Cyber Neumorphic", true, Look.NEU,
        bg = Color(0xFF2A2E36), bg2 = Color(0xFF2A2E36), surface = Color(0xFF30343D),
        shadowDark = Color(0xCC15181D), shadowLight = Color(0x38FFFFFF),
        accent = Color(0xFF2DE2C4), ink = Color(0xFFE8ECF2), sub = Color(0xFF8A93A1),
        insetTop = Color(0xFF22252C), insetBottom = Color(0xFF383C46),
    ),
    ThemeSpec(
        6, "Warm Amber Sand", false, Look.NEU,
        bg = Color(0xFFE2D1A4), bg2 = Color(0xFFE2D1A4), surface = Color(0xFFE9DBB3),
        shadowDark = Color(0xCC9C8A5B), shadowLight = Color(0xCCFAF0CC),
        accent = Color(0xFF7D6232), ink = Color(0xFF5A4824), sub = Color(0xFF8C7A4C),
        insetTop = Color(0xFFD0BD8B), insetBottom = Color(0xFFF0E4C0),
        squareArt = true,
    ),
    ThemeSpec(
        7, "Pure White Vinyl", false, Look.FLAT,
        bg = Color(0xFFF4F4FA), bg2 = Color(0xFFE6E6F3), surface = Color(0xFFFFFFFF),
        shadowDark = Color(0x00000000), shadowLight = Color(0x00000000),
        accent = Color(0xFF1B1B22), ink = Color(0xFF14141A), sub = Color(0xFF8B8B9B),
        insetTop = Color(0xFFE7E7F1), insetBottom = Color(0xFFE7E7F1),
        border = Color(0x14000000),
    ),
)

/** Live design tokens. Every value is read through snapshot state, so changing [spec] repaints the whole app. */
object Neu {
    var spec by mutableStateOf(THEMES[0])
    val id: Int get() = spec.id
    val dark: Boolean get() = spec.dark
    val look: Look get() = spec.look
    val bg: Color get() = spec.bg
    val bg2: Color get() = spec.bg2
    val surface: Color get() = spec.surface
    val shadowDark: Color get() = spec.shadowDark
    val shadowLight: Color get() = spec.shadowLight
    val accent: Color get() = spec.accent
    val ink: Color get() = spec.ink
    val sub: Color get() = spec.sub
    val insetTop: Color get() = spec.insetTop
    val insetBottom: Color get() = spec.insetBottom
    val glass: Color get() = spec.glass
    val border: Color get() = spec.border
    val squareArt: Boolean get() = spec.squareArt
}

object ThemeManager {
    /** Daylight hours use the white theme, evening/night use the dark obsidian theme. */
    fun isDay(): Boolean = java.util.Calendar.getInstance().get(java.util.Calendar.HOUR_OF_DAY) in 6..17

    fun apply(mode: Int) {
        val next = when {
            mode in 1..THEMES.size -> THEMES[mode - 1]
            isDay() -> THEMES[6]
            else -> THEMES[1]
        }
        if (Neu.spec.id != next.id) Neu.spec = next
    }
}

val CIRCLE = 999.dp

@Composable
fun XenoTheme(content: @Composable () -> Unit) {
    MaterialTheme(
        colorScheme = lightColorScheme(
            primary = Neu.accent, onPrimary = Neu.bg, secondary = Neu.accent,
            surface = Neu.surface, background = Neu.bg, onSurface = Neu.ink, onBackground = Neu.ink,
            surfaceVariant = Neu.surface, onSurfaceVariant = Neu.sub,
        ),
        content = content,
    )
}

/**
 * Raised surface. NEU = light + dark shadow pair, GLASS = translucent fill + bright outline,
 * FLAT = solid card + hairline outline. No blur layers, so it stays cheap on mid-range phones.
 */
fun Modifier.neuRaised(radius: Dp = 20.dp, depth: Dp = 5.dp, fill: Color = Color.Unspecified): Modifier =
    drawWithCache {
        val r = radius.toPx()
        val d = depth.toPx()
        val look = Neu.look
        val explicit = fill != Color.Unspecified
        val base = if (explicit) fill else Neu.surface
        if (look == Look.NEU) {
            val dark = NPaint(NPaint.ANTI_ALIAS_FLAG).apply {
                color = base.toArgb(); setShadowLayer(d * 1.8f, d, d, Neu.shadowDark.toArgb())
            }
            val light = NPaint(NPaint.ANTI_ALIAS_FLAG).apply {
                color = base.toArgb(); setShadowLayer(d * 1.8f, -d, -d, Neu.shadowLight.toArgb())
            }
            onDrawBehind {
                drawIntoCanvas { c ->
                    c.nativeCanvas.drawRoundRect(0f, 0f, size.width, size.height, r, r, dark)
                    c.nativeCanvas.drawRoundRect(0f, 0f, size.width, size.height, r, r, light)
                }
            }
        } else {
            val body = when {
                explicit -> base
                look == Look.GLASS -> Neu.glass
                else -> Neu.surface
            }
            val line = Neu.border
            onDrawBehind {
                drawRoundRect(body, cornerRadius = CornerRadius(r, r))
                if (line.alpha > 0f) {
                    drawRoundRect(line, cornerRadius = CornerRadius(r, r), style = Stroke(1.dp.toPx()))
                }
            }
        }
    }

/** Pressed-in surface. */
fun Modifier.neuInset(radius: Dp = 16.dp): Modifier = drawBehind {
    val r = radius.toPx()
    if (Neu.look == Look.NEU) {
        drawRoundRect(
            Brush.linearGradient(listOf(Neu.insetTop, Neu.insetBottom), Offset.Zero, Offset(size.width, size.height)),
            cornerRadius = CornerRadius(r, r),
        )
    } else {
        drawRoundRect(Neu.insetTop, cornerRadius = CornerRadius(r, r))
    }
}

/** Round raised shapes drawn inside Canvas (slider thumbs, disc). */
class NeuPaints(depth: Float) {
    private val neu = Neu.look == Look.NEU
    private val fill = Neu.surface
    private val line = if (Neu.border.alpha > 0f) Neu.border else Neu.sub.copy(alpha = 0.25f)
    private val stroke = depth
    private val dark = NPaint(NPaint.ANTI_ALIAS_FLAG).apply {
        color = fill.toArgb(); if (neu) setShadowLayer(depth * 1.8f, depth, depth, Neu.shadowDark.toArgb())
    }
    private val light = NPaint(NPaint.ANTI_ALIAS_FLAG).apply {
        color = fill.toArgb(); if (neu) setShadowLayer(depth * 1.8f, -depth, -depth, Neu.shadowLight.toArgb())
    }

    fun DrawScope.circle(c: Offset, r: Float) {
        if (neu) {
            drawIntoCanvas {
                it.nativeCanvas.drawCircle(c.x, c.y, r, dark)
                it.nativeCanvas.drawCircle(c.x, c.y, r, light)
            }
        } else {
            drawCircle(fill, r, c)
            drawCircle(line, r, c, style = Stroke(stroke.coerceAtLeast(1f) * 0.4f))
        }
    }
}

@Composable
fun Modifier.tap(role: Role = Role.Button, onClick: () -> Unit): Modifier =
    clickable(interactionSource = remember { MutableInteractionSource() }, indication = null, role = role, onClick = onClick)

@Composable
fun T(
    text: String, size: Int = 15, weight: FontWeight = FontWeight.Medium, color: Color = Neu.ink,
    modifier: Modifier = Modifier, lines: Int = 1, align: TextAlign? = null,
) = Text(
    text, modifier, color = color, fontSize = size.sp, fontWeight = weight,
    maxLines = lines, overflow = TextOverflow.Ellipsis, textAlign = align,
)

@Composable
fun NeuCard(
    modifier: Modifier = Modifier, radius: Dp = 20.dp, depth: Dp = 5.dp, onClick: (() -> Unit)? = null,
    content: @Composable BoxScope.() -> Unit,
) {
    Box(
        modifier.neuRaised(radius, depth).clip(RoundedCornerShape(radius))
            .then(if (onClick != null) Modifier.clickable(onClick = onClick) else Modifier),
        content = content,
    )
}

@Composable
fun NeuIconButton(
    icon: ImageVector, desc: String, onClick: () -> Unit, modifier: Modifier = Modifier,
    size: Dp = 46.dp, tint: Color = Neu.ink, selected: Boolean = false, filled: Color? = null,
) {
    val src = remember { MutableInteractionSource() }
    val pressed by src.collectIsPressedAsState()
    val base = modifier.size(size)
    val m = when {
        filled != null -> base.neuRaised(CIRCLE, if (pressed) 2.dp else 5.dp, filled)
        pressed || selected -> base.neuInset(CIRCLE)
        else -> base.neuRaised(CIRCLE, 4.dp)
    }
    Box(
        m.clip(CircleShape).clickable(interactionSource = src, indication = null, role = Role.Button, onClick = onClick),
        contentAlignment = Alignment.Center,
    ) {
        Icon(icon, desc, tint = if (selected) Neu.accent else tint, modifier = Modifier.size(size * 0.46f))
    }
}

@Composable
fun NeuSwitch(checked: Boolean, onChange: (Boolean) -> Unit) {
    val x by animateDpAsState(if (checked) 24.dp else 0.dp, tween(140), label = "sw")
    Box(
        Modifier.size(56.dp, 32.dp).neuInset(CIRCLE).tap(Role.Switch) { onChange(!checked) }.padding(3.dp),
    ) {
        Box(
            Modifier.offset { IntOffset(x.roundToPx(), 0) }.size(26.dp)
                .neuRaised(CIRCLE, 3.dp, if (checked) Neu.accent else Neu.surface),
        )
    }
}

/** Inset track + accent fill + raised thumb. Works horizontally or vertically. */
@Composable
fun NeuSlider(
    value: Float, onChange: (Float) -> Unit, modifier: Modifier = Modifier,
    vertical: Boolean = false, onFinish: () -> Unit = {},
) {
    val change by rememberUpdatedState(onChange)
    val finish by rememberUpdatedState(onFinish)
    val dens = LocalDensity.current.density
    val paints = remember(dens, Neu.id) { NeuPaints(3f * dens) }
    Canvas(
        modifier.pointerInput(vertical) {
            awaitEachGesture {
                val tr = 12.dp.toPx()
                fun f(o: Offset): Float =
                    if (vertical) 1f - ((o.y - tr) / (size.height - 2 * tr)).coerceIn(0f, 1f)
                    else ((o.x - tr) / (size.width - 2 * tr)).coerceIn(0f, 1f)
                val down = awaitFirstDown()
                change(f(down.position)); down.consume()
                drag(down.id) { ch -> change(f(ch.position)); ch.consume() }
                finish()
            }
        },
    ) {
        val v = value.coerceIn(0f, 1f)
        val thick = 8.dp.toPx()
        val tr = 12.dp.toPx()
        val track = Brush.linearGradient(listOf(Neu.insetTop, Neu.insetBottom), Offset.Zero, Offset(size.width, size.height))
        if (vertical) {
            val x = size.width / 2
            val top = tr
            val bot = size.height - tr
            val y = bot - (bot - top) * v
            drawRoundRect(track, Offset(x - thick / 2, top), Size(thick, bot - top), CornerRadius(thick / 2))
            drawRoundRect(Neu.accent, Offset(x - thick / 2, y), Size(thick, bot - y), CornerRadius(thick / 2))
            with(paints) { circle(Offset(x, y), tr) }
            drawCircle(Neu.accent, 4.dp.toPx(), Offset(x, y))
        } else {
            val y = size.height / 2
            val l = tr
            val r = size.width - tr
            val x = l + (r - l) * v
            drawRoundRect(track, Offset(l, y - thick / 2), Size(r - l, thick), CornerRadius(thick / 2))
            drawRoundRect(Neu.accent, Offset(l, y - thick / 2), Size(x - l, thick), CornerRadius(thick / 2))
            with(paints) { circle(Offset(x, y), tr) }
            drawCircle(Neu.accent, 4.dp.toPx(), Offset(x, y))
        }
    }
}
```

---

## 30. `app/src/main/java/com/jibon/xeno/ui/PinScreens.kt`

```kotlin
package com.jibon.xeno.ui

import androidx.activity.compose.BackHandler
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.interaction.MutableInteractionSource
import androidx.compose.foundation.interaction.collectIsPressedAsState
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.rounded.Backspace
import androidx.compose.material3.Icon
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.compose.ui.window.Dialog
import androidx.compose.ui.window.DialogProperties
import com.jibon.xeno.AppLock

/** 4-digit PIN keypad. Calls onComplete with the digits, then clears itself. */
@Composable
fun PinPad(title: String, subtitle: String, error: Boolean, onComplete: (String) -> Unit) {
    var pin by remember { mutableStateOf("") }
    val done by rememberUpdatedState(onComplete)
    LaunchedEffect(pin) {
        if (pin.length == 4) { done(pin); pin = "" }
    }
    Column(Modifier.fillMaxWidth().padding(20.dp), horizontalAlignment = Alignment.CenterHorizontally) {
        JibonBadge(56.dp)
        Spacer(Modifier.height(14.dp))
        T(title, 22, FontWeight.Bold)
        T(subtitle, 13, color = if (error) Neu.accent else Neu.sub, lines = 2, align = TextAlign.Center)
        Spacer(Modifier.height(20.dp))
        Row(horizontalArrangement = Arrangement.spacedBy(16.dp)) {
            repeat(4) { i ->
                Box(
                    Modifier.size(16.dp).then(
                        if (i < pin.length) Modifier.background(Neu.accent, CircleShape) else Modifier.neuInset(CIRCLE),
                    ),
                )
            }
        }
        Spacer(Modifier.height(22.dp))
        listOf(listOf("1", "2", "3"), listOf("4", "5", "6"), listOf("7", "8", "9"), listOf("", "0", "<")).forEach { row ->
            Row(Modifier.padding(vertical = 7.dp), horizontalArrangement = Arrangement.spacedBy(22.dp)) {
                row.forEach { k ->
                    if (k.isEmpty()) Spacer(Modifier.size(66.dp))
                    else PinKey(k) {
                        if (k == "<") pin = pin.dropLast(1) else if (pin.length < 4) pin += k
                    }
                }
            }
        }
    }
}

@Composable
private fun PinKey(label: String, onClick: () -> Unit) {
    val src = remember { MutableInteractionSource() }
    val pressed by src.collectIsPressedAsState()
    Box(
        Modifier.size(66.dp)
            .then(if (pressed) Modifier.neuInset(CIRCLE) else Modifier.neuRaised(CIRCLE, 4.dp))
            .clip(CircleShape)
            .clickable(interactionSource = src, indication = null, onClick = onClick),
        contentAlignment = Alignment.Center,
    ) {
        if (label == "<") Icon(Icons.AutoMirrored.Rounded.Backspace, "Delete", tint = Neu.ink)
        else T(label, 24, FontWeight.SemiBold)
    }
}

/** Full-screen lock shown on app start / after shake when App lock is on. */
@Composable
fun LockOverlay() {
    if (!AppLock.locked) return
    var err by remember { mutableStateOf(false) }
    BackHandler(true) { }
    Box(
        Modifier.fillMaxSize().background(Brush.verticalGradient(listOf(Neu.bg, Neu.bg2)))
            .statusBarsPadding().navigationBarsPadding()
            .clickable(interactionSource = remember { MutableInteractionSource() }, indication = null) { },
        contentAlignment = Alignment.Center,
    ) {
        PinPad("XENO is locked", if (err) "Wrong PIN, try again" else "Enter your PIN", err) { pin ->
            val r = AppLock.check(pin)
            if (r == 0) err = true else { AppLock.decoy = r == 2; AppLock.locked = false }
        }
    }
}

/** Asks for a new PIN twice. */
@Composable
fun PinSetupDialog(title: String, onDone: (String) -> Unit, onCancel: () -> Unit) {
    var first by remember { mutableStateOf<String?>(null) }
    var err by remember { mutableStateOf(false) }
    Dialog(onDismissRequest = onCancel, properties = DialogProperties(usePlatformDefaultWidth = false)) {
        Box(
            Modifier.fillMaxWidth(0.92f).background(Neu.surface, RoundedCornerShape(28.dp)).padding(vertical = 12.dp),
            contentAlignment = Alignment.Center,
        ) {
            PinPad(
                if (first == null) title else "Confirm PIN",
                if (err) "PINs did not match. Start again." else "Choose 4 digits",
                err,
            ) { pin ->
                val f = first
                if (f == null) { first = pin; err = false }
                else if (f == pin) onDone(pin)
                else { first = null; err = true }
            }
        }
    }
}

/** Three quick taps. Used on the XENO title to open the Secret Vault. */
@Composable
fun Modifier.tripleTap(onTriple: () -> Unit): Modifier {
    var count by remember { mutableIntStateOf(0) }
    var last by remember { mutableLongStateOf(0L) }
    return tap {
        val now = System.currentTimeMillis()
        count = if (now - last < 700) count + 1 else 1
        last = now
        if (count >= 3) { count = 0; onTriple() }
    }
}
```

---

## 31. `app/src/main/java/com/jibon/xeno/ui/PlayerScreen.kt`

```kotlin
package com.jibon.xeno.ui

import android.content.ContentUris
import android.media.AudioManager
import android.provider.MediaStore
import androidx.compose.animation.core.Animatable
import androidx.compose.animation.core.LinearEasing
import androidx.compose.animation.core.tween
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.gestures.awaitEachGesture
import androidx.compose.foundation.gestures.detectTapGestures
import androidx.compose.foundation.gestures.awaitFirstDown
import androidx.compose.foundation.gestures.drag
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.rounded.ArrowBack
import androidx.compose.material.icons.automirrored.rounded.PlaylistAdd
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.AlertDialog
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.graphics.graphicsLayer
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.platform.LocalDensity
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.media3.common.Player
import com.jibon.xeno.ScreenOff
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.PlaylistStore
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.playback.NowPlaying
import com.jibon.xeno.xeno
import kotlinx.coroutines.delay
import kotlin.math.atan2
import kotlin.math.cos
import kotlin.math.hypot
import kotlin.math.roundToInt
import kotlin.math.sin

@Composable
fun PlayerScreen(vm: MainViewModel, nav: (String) -> Unit, back: () -> Unit) {
    val ctx = LocalContext.current
    val music = ctx.xeno.music
    val np by music.state.collectAsStateWithLifecycle()
    val st by Prefs.settings.collectAsStateWithLifecycle()
    val lists by PlaylistStore.state.collectAsStateWithLifecycle()
    val fav = lists.firstOrNull { it.id == PlaylistStore.FAV }?.ids?.contains(np.id) == true

    var pos by remember { mutableLongStateOf(0L) }
    var dragging by remember { mutableStateOf(false) }
    var dragFrac by remember { mutableFloatStateOf(0f) }
    var sleepDialog by remember { mutableStateOf(false) }
    val am = remember { ctx.getSystemService(AudioManager::class.java) }
    val maxVol = remember { am.getStreamMaxVolume(AudioManager.STREAM_MUSIC).coerceAtLeast(1) }
    var vol by remember { mutableFloatStateOf(am.getStreamVolume(AudioManager.STREAM_MUSIC).toFloat() / maxVol) }

    LaunchedEffect(np.hasItem) {
        if (!np.hasItem) { delay(2000); if (!music.state.value.hasItem) back() }
    }
    LaunchedEffect(np.id, np.isPlaying) {
        pos = music.position()
        if (np.isPlaying) while (true) {
            delay(400)
            if (!dragging) pos = music.position()
        }
    }

    Column(
        Modifier.fillMaxSize()
            .pointerInput(st.doubleTapOff) {
                if (st.doubleTapOff) detectTapGestures(onDoubleTap = { ScreenOff.turnOff(ctx) })
            }
            .padding(horizontal = 24.dp),
    ) {
        val square = Neu.squareArt
        if (square) {
            Row(Modifier.fillMaxWidth().padding(vertical = 12.dp), verticalAlignment = Alignment.CenterVertically) {
                NeuIconButton(Icons.Rounded.KeyboardArrowDown, "Close player", back)
                Spacer(Modifier.weight(1f))
                if (!st.simpleMode) {
                    NeuIconButton(
                        if (fav) Icons.Rounded.Favorite else Icons.Rounded.FavoriteBorder, "Favorite",
                        { PlaylistStore.toggleFav(np.id) }, tint = if (fav) Neu.accent else Neu.ink,
                    )
                    Spacer(Modifier.width(12.dp))
                    NeuIconButton(Icons.Rounded.Equalizer, "Equalizer", { nav("eq") })
                }
            }
            ArtCard(np, Modifier.weight(1f).fillMaxWidth().padding(vertical = 6.dp))
            Spacer(Modifier.height(10.dp))
            T(np.title, 24, FontWeight.Bold, modifier = Modifier.fillMaxWidth(), lines = 2, align = androidx.compose.ui.text.style.TextAlign.Center)
            T(np.artist, 15, color = Neu.sub, modifier = Modifier.fillMaxWidth(), align = androidx.compose.ui.text.style.TextAlign.Center)
            Spacer(Modifier.height(8.dp))
        } else {
            Row(Modifier.fillMaxWidth().padding(vertical = 12.dp), verticalAlignment = Alignment.CenterVertically) {
                NeuIconButton(Icons.AutoMirrored.Rounded.ArrowBack, "Back", back)
                T("Now Playing", 16, FontWeight.SemiBold, modifier = Modifier.weight(1f), align = androidx.compose.ui.text.style.TextAlign.Center)
                if (!st.simpleMode) NeuIconButton(Icons.Rounded.Equalizer, "Equalizer", { nav("eq") }) else Spacer(Modifier.size(46.dp))
            }
            T(np.artist, 15, color = Neu.sub)
            T(np.title, 28, FontWeight.Bold, lines = 2)

            Disc(
                np, st.discSpin, vol,
                onVol = { v ->
                    vol = v
                    am.setStreamVolume(AudioManager.STREAM_MUSIC, (v * maxVol).roundToInt(), 0)
                },
                modifier = Modifier.weight(1f).fillMaxWidth().padding(vertical = 8.dp),
            )
        }

        val dur = np.durationMs
        val frac = if (dur > 0) (if (dragging) dragFrac else pos.toFloat() / dur).coerceIn(0f, 1f) else 0f
        NeuSlider(
            frac, { dragging = true; dragFrac = it }, Modifier.fillMaxWidth().height(32.dp),
            onFinish = { music.seek((dragFrac * dur).toLong()); pos = (dragFrac * dur).toLong(); dragging = false },
        )
        Row(Modifier.fillMaxWidth().padding(horizontal = 6.dp), horizontalArrangement = Arrangement.SpaceBetween) {
            T(fmtTime(if (dragging) (dragFrac * dur).toLong() else pos), 12, color = Neu.sub)
            T(fmtTime(dur), 12, color = Neu.sub)
        }
        Spacer(Modifier.height(14.dp))
        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween, verticalAlignment = Alignment.CenterVertically) {
            NeuIconButton(Icons.Rounded.Shuffle, "Shuffle", { music.toggleShuffle() }, selected = np.shuffle)
            NeuIconButton(Icons.Rounded.SkipPrevious, "Previous", { music.prev() }, size = 54.dp)
            NeuIconButton(
                if (np.isPlaying) Icons.Rounded.Pause else Icons.Rounded.PlayArrow, "Play or pause", { music.toggle() },
                size = 76.dp, tint = Neu.bg, filled = Neu.ink,
            )
            NeuIconButton(Icons.Rounded.SkipNext, "Next", { music.next() }, size = 54.dp)
            NeuIconButton(
                if (np.repeat == Player.REPEAT_MODE_ONE) Icons.Rounded.RepeatOne else Icons.Rounded.Repeat,
                "Repeat", { music.cycleRepeat() }, selected = np.repeat != Player.REPEAT_MODE_OFF,
            )
        }
        Spacer(Modifier.height(22.dp))
        if (!st.simpleMode && square) Row(Modifier.fillMaxWidth().padding(bottom = 18.dp), horizontalArrangement = Arrangement.SpaceEvenly) {
            LabeledAction(Icons.AutoMirrored.Rounded.PlaylistAdd, "Add to Playlist") { vm.addTarget = np.id }
            LabeledAction(Icons.Rounded.Bedtime, "Sleep Timer", np.sleepEndsAt > 0) { sleepDialog = true }
            LabeledAction(Icons.Rounded.Equalizer, "Equalizer") { nav("eq") }
        }
        if (!st.simpleMode && !square) Row(Modifier.fillMaxWidth().padding(bottom = 18.dp), horizontalArrangement = Arrangement.SpaceEvenly) {
            NeuIconButton(
                if (fav) Icons.Rounded.Favorite else Icons.Rounded.FavoriteBorder, "Favorite",
                { PlaylistStore.toggleFav(np.id) }, size = 44.dp, tint = if (fav) Neu.accent else Neu.ink,
            )
            NeuIconButton(Icons.AutoMirrored.Rounded.PlaylistAdd, "Add to playlist", { vm.addTarget = np.id }, size = 44.dp)
            NeuIconButton(Icons.Rounded.Bedtime, "Sleep timer", { sleepDialog = true }, size = 44.dp, selected = np.sleepEndsAt > 0)
        }
    }

    if (sleepDialog) {
        AlertDialog(
            onDismissRequest = { sleepDialog = false },
            title = { T("Sleep timer", 20, FontWeight.Bold) },
            text = {
                Column {
                    listOf(0 to "Off", 15 to "15 minutes", 30 to "30 minutes", 45 to "45 minutes", 60 to "1 hour").forEach { (m, label) ->
                        Box(Modifier.fillMaxWidth().tap { music.setSleep(m); sleepDialog = false }.padding(vertical = 12.dp)) {
                            T(label, 16)
                        }
                    }
                }
            },
            confirmButton = {},
            dismissButton = { TextButton({ sleepDialog = false }) { Text("Close", color = Neu.sub) } },
            containerColor = Neu.surface,
        )
    }
}

/** Vinyl-style disc. The outer ring is the real music volume control (drag it). */
@Composable
private fun Disc(np: NowPlaying, spin: Boolean, vol: Float, onVol: (Float) -> Unit, modifier: Modifier) {
    val rot = remember { Animatable(0f) }
    LaunchedEffect(spin, np.isPlaying) {
        if (spin && np.isPlaying) while (true) {
            rot.animateTo(rot.value + 360f, tween(14000, easing = LinearEasing))
            rot.snapTo(rot.value % 360f)
        }
    }
    val dens = LocalDensity.current.density
    val paints = remember(dens, Neu.id) { NeuPaints(7f * dens) }
    val artUri = remember(np.id) { ContentUris.withAppendedId(MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, np.id) }
    val albumUri = remember(artUri) { artUri }
    val setVol by rememberUpdatedState(onVol)

    BoxWithConstraints(modifier, contentAlignment = Alignment.Center) {
        val s = minOf(maxWidth, maxHeight)
        Box(
            Modifier.size(s).pointerInput(Unit) {
                awaitEachGesture {
                    val down = awaitFirstDown()
                    val cx = size.width / 2f
                    val cy = size.height / 2f
                    if (hypot(down.position.x - cx, down.position.y - cy) < size.width * 0.40f) return@awaitEachGesture
                    fun setFrom(o: Offset) {
                        val dx = o.x - cx
                        val dy = o.y - cy
                        val deg = if (dx <= 1f) (if (dy < 0) -90f else 90f)
                        else Math.toDegrees(atan2(dy, dx).toDouble()).toFloat().coerceIn(-90f, 90f)
                        setVol((1f - (deg + 90f) / 180f).coerceIn(0f, 1f))
                    }
                    setFrom(down.position); down.consume()
                    drag(down.id) { setFrom(it.position); it.consume() }
                }
            },
            contentAlignment = Alignment.Center,
        ) {
            Canvas(Modifier.fillMaxSize()) {
                val c = center
                val ringR = size.minDimension / 2 - 12.dp.toPx()
                val sw = 4.dp.toPx()
                val tl = Offset(c.x - ringR, c.y - ringR)
                val sz = Size(ringR * 2, ringR * 2)
                drawArc(Neu.insetTop, -90f, 180f, false, tl, sz, style = Stroke(sw, cap = StrokeCap.Round))
                val kAng = 90f - 180f * vol
                drawArc(Neu.accent, kAng, 90f - kAng, false, tl, sz, style = Stroke(sw, cap = StrokeCap.Round))
                val rad = Math.toRadians(kAng.toDouble())
                val k = Offset(c.x + ringR * cos(rad).toFloat(), c.y + ringR * sin(rad).toFloat())
                drawCircle(Neu.ink, 9.dp.toPx(), k)
                drawCircle(Neu.accent, 5.dp.toPx(), k)
                with(paints) { circle(c, size.minDimension * 0.38f) }
            }
            T("+", 18, FontWeight.Bold, Neu.sub, Modifier.align(Alignment.TopCenter).padding(top = 0.dp))
            T("−", 18, FontWeight.Bold, Neu.sub, Modifier.align(Alignment.BottomCenter))
            Box(Modifier.fillMaxSize(0.76f).graphicsLayer { rotationZ = rot.value }, contentAlignment = Alignment.Center) {
                Canvas(Modifier.fillMaxSize()) {
                    val r = size.minDimension / 2
                    for (i in 1..5) drawCircle(Color(0x14000000), r * (1f - i * 0.07f), style = Stroke(1.dp.toPx()))
                }
                Thumbnail(albumUri, Modifier.fillMaxSize(0.46f).clip(CircleShape), 384, radius = 999.dp)
            }
        }
    }
}

@Composable
private fun ArtCard(np: NowPlaying, modifier: Modifier) {
    val uri = remember(np.id) { ContentUris.withAppendedId(MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, np.id) }
    BoxWithConstraints(modifier, contentAlignment = Alignment.Center) {
        val side = minOf(maxWidth, maxHeight) * 0.94f
        NeuCard(Modifier.size(side), 32.dp, 8.dp) {
            Thumbnail(uri, Modifier.fillMaxSize().padding(10.dp), 640, radius = 24.dp)
        }
    }
}

@Composable
private fun LabeledAction(icon: ImageVector, label: String, selected: Boolean = false, onClick: () -> Unit) {
    Column(horizontalAlignment = Alignment.CenterHorizontally) {
        NeuIconButton(icon, label, onClick, size = 46.dp, selected = selected)
        Spacer(Modifier.height(6.dp))
        T(label, 11, color = Neu.sub)
    }
}
```

---

## 32. `app/src/main/java/com/jibon/xeno/ui/PlaylistScreens.kt`

```kotlin
package com.jibon.xeno.ui

import android.widget.Toast
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.rounded.QueueMusic
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.PlaylistStore
import com.jibon.xeno.xeno

@Composable
fun PlaylistsScreen(vm: MainViewModel, nav: (String) -> Unit) {
    val lists by PlaylistStore.state.collectAsStateWithLifecycle()
    var creating by remember { mutableStateOf(false) }
    Column(Modifier.fillMaxSize()) {
        ScreenHeader("Playlists", "${lists.size} playlists") { TabActions(nav) }
        Box(Modifier.weight(1f).fillMaxWidth()) {
        LazyColumn(contentPadding = PaddingValues(bottom = 90.dp)) {
            items(lists, key = { it.id }) { p ->
                NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, {
                    vm.selectedPlaylist = p.id; nav("playlist")
                }) {
                    Row(Modifier.padding(14.dp), verticalAlignment = Alignment.CenterVertically) {
                        Box(Modifier.size(48.dp).neuInset(CIRCLE), contentAlignment = Alignment.Center) {
                            Icon(
                                if (p.id == PlaylistStore.FAV) Icons.Rounded.Favorite else Icons.AutoMirrored.Rounded.QueueMusic,
                                null, tint = Neu.accent,
                            )
                        }
                        Spacer(Modifier.width(14.dp))
                        Column(Modifier.weight(1f)) {
                            T(p.name, 16, FontWeight.SemiBold)
                            T("${p.ids.size} songs", 12, color = Neu.sub)
                        }
                        Icon(Icons.Rounded.ChevronRight, null, tint = Neu.sub)
                    }
                }
            }
        }
        NeuIconButton(
            Icons.Rounded.Add, "New playlist", { creating = true },
            Modifier.align(Alignment.BottomEnd).padding(20.dp), size = 60.dp, tint = Neu.bg, filled = Neu.accent,
        )
        }
    }
    if (creating) NewPlaylistDialog({ creating = false }) { PlaylistStore.create(it); creating = false }
}

@Composable
fun PlaylistDetailScreen(vm: MainViewModel, back: () -> Unit) {
    val music = LocalContext.current.xeno.music
    val lists by PlaylistStore.state.collectAsStateWithLifecycle()
    val audios by vm.audios.collectAsStateWithLifecycle()
    val np by music.state.collectAsStateWithLifecycle()
    val pl = lists.firstOrNull { it.id == vm.selectedPlaylist }
    val songs = remember(pl, audios) {
        val map = audios.associateBy { it.id }
        pl?.ids?.mapNotNull { map[it] }.orEmpty()
    }
    var confirmDelete by remember { mutableStateOf(false) }

    Column(Modifier.fillMaxSize()) {
        ScreenHeader(pl?.name ?: "Playlist", "${songs.size} songs", back) {
            NeuIconButton(Icons.Rounded.PlayArrow, "Play all", { music.playAudio(songs, 0) })
            if (pl != null && pl.id != PlaylistStore.FAV) {
                NeuIconButton(Icons.Rounded.Delete, "Delete playlist", { confirmDelete = true })
            }
        }
        if (songs.isEmpty()) EmptyState(Icons.AutoMirrored.Rounded.QueueMusic, "No songs here yet. Use the ⋮ button on any song to add it.")
        else LazyColumn(contentPadding = PaddingValues(bottom = 20.dp)) {
            itemsIndexed(songs, key = { _, a -> a.id }) { i, a ->
                AudioRow(a, np.id == a.id, { music.playAudio(songs, i) }, Icons.Rounded.Close, "Remove from playlist") {
                    PlaylistStore.remove(vm.selectedPlaylist, a.id)
                }
            }
        }
    }
    if (confirmDelete && pl != null) {
        AlertDialog(
            onDismissRequest = { confirmDelete = false },
            title = { T("Delete \"${pl.name}\"?", 18, FontWeight.Bold) },
            confirmButton = { TextButton({ PlaylistStore.delete(pl.id); confirmDelete = false; back() }) { Text("Delete", color = Neu.accent) } },
            dismissButton = { TextButton({ confirmDelete = false }) { Text("Cancel", color = Neu.sub) } },
            containerColor = Neu.surface,
        )
    }
}

@Composable
fun NewPlaylistDialog(onDismiss: () -> Unit, onCreate: (String) -> Unit) {
    var name by remember { mutableStateOf("") }
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { T("New playlist", 20, FontWeight.Bold) },
        text = {
            Box(Modifier.fillMaxWidth().neuInset(16.dp)) {
                TextField(
                    name, { name = it }, singleLine = true, placeholder = { Text("Playlist name") },
                    colors = TextFieldDefaults.colors(
                        focusedContainerColor = Color.Transparent, unfocusedContainerColor = Color.Transparent,
                        focusedIndicatorColor = Color.Transparent, unfocusedIndicatorColor = Color.Transparent,
                        cursorColor = Neu.accent,
                    ),
                )
            }
        },
        confirmButton = { TextButton({ onCreate(name) }, enabled = name.isNotBlank()) { Text("Create", color = Neu.accent) } },
        dismissButton = { TextButton(onDismiss) { Text("Cancel", color = Neu.sub) } },
        containerColor = Neu.surface,
    )
}

@Composable
fun AddToPlaylistDialog(vm: MainViewModel) {
    val target = vm.addTarget ?: return
    val ctx = LocalContext.current
    val lists by PlaylistStore.state.collectAsStateWithLifecycle()
    var creating by remember { mutableStateOf(false) }
    if (creating) {
        NewPlaylistDialog({ creating = false }) { name ->
            PlaylistStore.add(PlaylistStore.create(name), target)
            Toast.makeText(ctx, "Added to $name", Toast.LENGTH_SHORT).show()
            creating = false; vm.addTarget = null
        }
        return
    }
    AlertDialog(
        onDismissRequest = { vm.addTarget = null },
        title = { T("Add to playlist", 20, FontWeight.Bold) },
        text = {
            LazyColumn(Modifier.heightIn(max = 300.dp)) {
                items(lists, key = { it.id }) { p ->
                    Row(
                        Modifier.fillMaxWidth().tap {
                            PlaylistStore.add(p.id, target)
                            Toast.makeText(ctx, "Added to ${p.name}", Toast.LENGTH_SHORT).show()
                            vm.addTarget = null
                        }.padding(vertical = 12.dp),
                        verticalAlignment = Alignment.CenterVertically,
                    ) {
                        Icon(if (p.id == PlaylistStore.FAV) Icons.Rounded.Favorite else Icons.AutoMirrored.Rounded.QueueMusic, null, tint = Neu.accent)
                        Spacer(Modifier.width(12.dp))
                        T(p.name, 16)
                    }
                }
            }
        },
        confirmButton = { TextButton({ creating = true }) { Text("New playlist", color = Neu.accent) } },
        dismissButton = { TextButton({ vm.addTarget = null }) { Text("Cancel", color = Neu.sub) } },
        containerColor = Neu.surface,
    )
}
```

---

## 33. `app/src/main/java/com/jibon/xeno/ui/Root.kt`

```kotlin
package com.jibon.xeno.ui

import android.Manifest
import android.app.Activity
import android.content.Intent
import android.content.pm.PackageManager
import android.net.Uri
import android.os.Build
import android.provider.Settings
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.result.contract.ActivityResultContracts
import androidx.activity.compose.BackHandler
import androidx.compose.animation.core.tween
import androidx.compose.animation.fadeIn
import androidx.compose.animation.fadeOut
import androidx.compose.foundation.background
import androidx.compose.foundation.gestures.detectTapGestures
import androidx.compose.foundation.layout.*
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.rounded.QueueMusic
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.Icon
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.platform.LocalView
import androidx.core.view.WindowCompat
import androidx.navigation.NavGraph.Companion.findStartDestination
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.core.content.ContextCompat
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.compose.LifecycleEventEffect
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.currentBackStackEntryAsState
import androidx.navigation.compose.rememberNavController
import com.jibon.xeno.ScreenOff
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.playback.MusicController
import com.jibon.xeno.playback.NowPlaying
import com.jibon.xeno.xeno
import kotlinx.coroutines.delay

private class Tab(val route: String, val label: String, val icon: ImageVector)

private val TABS = listOf(
    Tab("home", "Home", Icons.Rounded.Home),
    Tab("videos", "Videos", Icons.Rounded.VideoLibrary),
    Tab("music", "Music", Icons.Rounded.LibraryMusic),
    Tab("folders", "Folders", Icons.Rounded.Folder),
    Tab("playlists", "Playlists", Icons.AutoMirrored.Rounded.QueueMusic),
)


@Composable
private fun Modifier.appBackground(): Modifier = background(Brush.verticalGradient(listOf(Neu.bg, Neu.bg2)))

/** Keeps theme (auto day/night included) and status/navigation bar icon colors in sync. */
@Composable
private fun ThemeSync() {
    val st by Prefs.settings.collectAsStateWithLifecycle()
    LaunchedEffect(st.themeMode) {
        ThemeManager.apply(st.themeMode)
        while (st.themeMode == 0) { delay(60_000); ThemeManager.apply(0) }
    }
    val view = LocalView.current
    val dark = Neu.dark
    SideEffect {
        val w = (view.context as? Activity)?.window ?: return@SideEffect
        val c = WindowCompat.getInsetsController(w, view)
        c.isAppearanceLightStatusBars = !dark
        c.isAppearanceLightNavigationBars = !dark
    }
}

/** Fallback "screen off" (when device-admin is not granted): pure black, minimum brightness, double-tap to wake. */
@Composable
private fun BlackoutOverlay() {
    if (!ScreenOff.blackout) return
    val view = LocalView.current
    DisposableEffect(Unit) {
        val w = (view.context as? Activity)?.window
        if (w != null) { val lp = w.attributes; lp.screenBrightness = 0f; w.attributes = lp }
        onDispose { if (w != null) { val lp = w.attributes; lp.screenBrightness = -1f; w.attributes = lp } }
    }
    BackHandler { ScreenOff.blackout = false }
    Box(
        Modifier.fillMaxSize().background(Color.Black)
            .pointerInput(Unit) { detectTapGestures(onDoubleTap = { ScreenOff.blackout = false }) },
    )
}

@Composable
fun Gate(vm: MainViewModel) {
    val ctx = LocalContext.current
    val perms = remember {
        if (Build.VERSION.SDK_INT >= 33)
            arrayOf(Manifest.permission.READ_MEDIA_VIDEO, Manifest.permission.READ_MEDIA_AUDIO, Manifest.permission.POST_NOTIFICATIONS)
        else arrayOf(Manifest.permission.READ_EXTERNAL_STORAGE)
    }
    fun granted(p: String) = ContextCompat.checkSelfPermission(ctx, p) == PackageManager.PERMISSION_GRANTED
    fun has(): Boolean =
        if (Build.VERSION.SDK_INT >= 33) granted(Manifest.permission.READ_MEDIA_VIDEO) && granted(Manifest.permission.READ_MEDIA_AUDIO)
        else granted(Manifest.permission.READ_EXTERNAL_STORAGE)

    var ok by remember { mutableStateOf(has()) }
    val launcher = rememberLauncherForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { ok = has() }
    LaunchedEffect(Unit) { if (!ok) launcher.launch(perms) }
    LaunchedEffect(ok) { if (ok) vm.scan(force = true, deep = true) }
    LifecycleEventEffect(Lifecycle.Event.ON_RESUME) {
        ok = has()
        if (ok) { vm.autoScan(); vm.bumpTick() }
    }

    ThemeSync()
    var chosen by remember { mutableStateOf(Prefs.bool("mode_chosen", false)) }
    Box(Modifier.fillMaxSize().appBackground()) {
    if (ok && !chosen) ModeChooser { simple ->
        Prefs.update { it.copy(simpleMode = simple) }
        Prefs.putBool("mode_chosen", true)
        chosen = true
    } else if (ok) XenoRoot(vm) else {
        Column(
            Modifier.fillMaxSize().appBackground().padding(32.dp),
            verticalArrangement = Arrangement.Center, horizontalAlignment = Alignment.CenterHorizontally,
        ) {
            Box(Modifier.size(110.dp).neuRaised(CIRCLE, 8.dp), contentAlignment = Alignment.Center) {
                Icon(Icons.Rounded.PlayArrow, null, tint = Neu.accent, modifier = Modifier.size(52.dp))
            }
            Spacer(Modifier.height(28.dp))
            T("XENO Media Player", 26, FontWeight.Bold)
            Spacer(Modifier.height(10.dp))
            T("Allow access to your videos and music so XENO can build your library.", 15, color = Neu.sub, lines = 3, align = TextAlign.Center)
            Spacer(Modifier.height(28.dp))
            NeuCard(Modifier.fillMaxWidth(), 28.dp, 6.dp, onClick = { launcher.launch(perms) }) {
                Box(Modifier.fillMaxWidth().padding(vertical = 16.dp), contentAlignment = Alignment.Center) {
                    T("Allow access", 16, FontWeight.SemiBold, color = Neu.accent)
                }
            }
            TextButton({
                ctx.startActivity(Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS, Uri.parse("package:${ctx.packageName}")))
            }) { Text("Open app settings", color = Neu.sub) }
        }
    }
    BlackoutOverlay()
    LockOverlay()
    }
}

@Composable
fun XenoRoot(vm: MainViewModel) {
    val nav = rememberNavController()
    val music = LocalContext.current.xeno.music
    val np by music.state.collectAsStateWithLifecycle()
    val st by Prefs.settings.collectAsStateWithLifecycle()
    val simple = st.simpleMode
    val entry by nav.currentBackStackEntryAsState()
    val route = entry?.destination?.route
    val tabs = if (simple) emptyList<Tab>() else TABS
    val isTab = tabs.any { it.route == route }
    val startRoute = remember { if (Prefs.settings.value.simpleMode) "simple" else "home" }
    fun go(r: String) { nav.navigate(r) { launchSingleTop = true } }
    val goFn: (String) -> Unit = { go(it) }
    val backFn: () -> Unit = { nav.popBackStack() }

    // Switching Playit/Simple mode from Settings resets navigation to the right home screen.
    var firstMode by remember { mutableStateOf(true) }
    LaunchedEffect(simple) {
        if (firstMode) { firstMode = false } else {
            nav.navigate(if (simple) "simple" else "home") { popUpTo(nav.graph.findStartDestination().id) { inclusive = true } }
        }
    }

    Column(Modifier.fillMaxSize().appBackground().statusBarsPadding()) {
        NavHost(
            nav, startRoute, Modifier.weight(1f),
            enterTransition = { fadeIn(tween(120)) }, exitTransition = { fadeOut(tween(90)) },
            popEnterTransition = { fadeIn(tween(120)) }, popExitTransition = { fadeOut(tween(90)) },
        ) {
            composable("home") { HomeScreen(vm, goFn) }
            composable("simple") { SimpleScreen(vm, goFn) }
            composable("videos") { VideosScreen(vm, goFn) }
            composable("music") { MusicScreen(vm, goFn) }
            composable("folders") { FoldersScreen(vm, goFn) }
            composable("folder") { FolderDetailScreen(vm, backFn) }
            composable("playlists") { PlaylistsScreen(vm, goFn) }
            composable("playlist") { PlaylistDetailScreen(vm, backFn) }
            composable("player") { PlayerScreen(vm, goFn, backFn) }
            composable("eq") { EqScreen(backFn) }
            composable("settings") { SettingsScreen(vm, goFn, backFn) }
            composable("vault") { VaultScreen(vm, backFn) }
            composable("search") { SearchScreen(vm, backFn) }
        }
        if (np.hasItem && route != "player") MiniPlayer(np, music) { go("player") }
        if (isTab) BottomBar(tabs, route) { t ->
            nav.navigate(t.route) { popUpTo(nav.graph.findStartDestination().id) { saveState = true }; launchSingleTop = true; restoreState = true }
        } else Spacer(Modifier.navigationBarsPadding())
    }
    AddToPlaylistDialog(vm)
}

@Composable
private fun BottomBar(tabs: List<Tab>, route: String?, onSelect: (Tab) -> Unit) {
    NeuCard(Modifier.fillMaxWidth().padding(horizontal = 14.dp, vertical = 10.dp).navigationBarsPadding(), 26.dp, 5.dp) {
        Row(Modifier.fillMaxWidth().padding(vertical = 8.dp), horizontalArrangement = Arrangement.SpaceEvenly) {
            tabs.forEach { t ->
                val sel = t.route == route
                Column(Modifier.tap(Role_Tab) { onSelect(t) }, horizontalAlignment = Alignment.CenterHorizontally) {
                    Box(Modifier.size(42.dp).then(if (sel) Modifier.neuInset(CIRCLE) else Modifier), contentAlignment = Alignment.Center) {
                        Icon(t.icon, t.label, tint = if (sel) Neu.accent else Neu.sub, modifier = Modifier.size(22.dp))
                    }
                    T(t.label, 10, if (sel) FontWeight.Bold else FontWeight.Medium, if (sel) Neu.accent else Neu.sub)
                }
            }
        }
    }
}

private val Role_Tab = androidx.compose.ui.semantics.Role.Tab

@Composable
private fun MiniPlayer(np: NowPlaying, music: MusicController, onOpen: () -> Unit) {
    NeuCard(Modifier.fillMaxWidth().padding(horizontal = 14.dp, vertical = 6.dp), 22.dp, 4.dp, onOpen) {
        Row(Modifier.padding(10.dp), verticalAlignment = Alignment.CenterVertically) {
            val uri = remember(np.id) { android.content.ContentUris.withAppendedId(android.provider.MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, np.id) }
            Thumbnail(uri, Modifier.size(44.dp), 128, radius = 22.dp)
            Spacer(Modifier.width(12.dp))
            Column(Modifier.weight(1f)) {
                T(np.title, 14, FontWeight.SemiBold)
                T(np.artist, 12, color = Neu.sub)
            }
            NeuIconButton(if (np.isPlaying) Icons.Rounded.Pause else Icons.Rounded.PlayArrow, "Play or pause", { music.toggle() }, size = 40.dp)
            Spacer(Modifier.width(10.dp))
            NeuIconButton(Icons.Rounded.SkipNext, "Next", { music.next() }, size = 40.dp)
        }
    }
}
```

---

## 34. `app/src/main/java/com/jibon/xeno/ui/SearchScreen.kt`

```kotlin
package com.jibon.xeno.ui

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.Search
import androidx.compose.material3.Icon
import androidx.compose.material3.Text
import androidx.compose.material3.TextField
import androidx.compose.material3.TextFieldDefaults
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.focus.FocusRequester
import androidx.compose.ui.focus.focusRequester
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.openVideos
import com.jibon.xeno.xeno

@Composable
fun SearchScreen(vm: MainViewModel, back: () -> Unit) {
    val ctx = LocalContext.current
    val music = ctx.xeno.music
    val q by vm.query.collectAsStateWithLifecycle()
    val res by vm.results.collectAsStateWithLifecycle()
    val np by music.state.collectAsStateWithLifecycle()
    val focus = remember { FocusRequester() }
    LaunchedEffect(Unit) { focus.requestFocus() }
    DisposableEffect(Unit) { onDispose { vm.query.value = "" } }

    Column(Modifier.fillMaxSize()) {
        ScreenHeader("Search", onBack = back)
        Row(
            Modifier.fillMaxWidth().padding(horizontal = 20.dp).neuInset(CIRCLE),
            verticalAlignment = Alignment.CenterVertically,
        ) {
            Icon(Icons.Rounded.Search, null, tint = Neu.sub, modifier = Modifier.padding(start = 16.dp))
            TextField(
                q, { vm.query.value = it }, Modifier.weight(1f).focusRequester(focus), singleLine = true,
                placeholder = { Text("Videos, songs, artists, albums") },
                colors = TextFieldDefaults.colors(
                    focusedContainerColor = Color.Transparent, unfocusedContainerColor = Color.Transparent,
                    focusedIndicatorColor = Color.Transparent, unfocusedIndicatorColor = Color.Transparent,
                    cursorColor = Neu.accent,
                ),
            )
        }
        if (q.isBlank()) EmptyState(Icons.Rounded.Search, "Type to search your whole library.")
        else if (res.videos.isEmpty() && res.audios.isEmpty()) EmptyState(Icons.Rounded.Search, "No results for \"$q\".")
        else LazyColumn(contentPadding = PaddingValues(bottom = 20.dp)) {
            if (res.videos.isNotEmpty()) item { SectionTitle("Videos") }
            items(res.videos.size, key = { "v${res.videos[it].id}" }) { i ->
                val v = res.videos[i]
                VideoRow(v, Prefs.progress(v.id)) { ctx.openVideos(res.videos, i) }
            }
            if (res.audios.isNotEmpty()) item { SectionTitle("Music") }
            items(res.audios.size, key = { "a${res.audios[it].id}" }) { i ->
                val a = res.audios[i]
                AudioRow(a, np.id == a.id, { music.playAudio(res.audios, i) }, onTrailing = { vm.addTarget = a.id })
            }
        }
    }
}
```

---

## 35. `app/src/main/java/com/jibon/xeno/ui/SettingsScreen.kt`

```kotlin
package com.jibon.xeno.ui

import android.app.Activity
import android.widget.Toast
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.border
import androidx.compose.foundation.background
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Brush
import com.jibon.xeno.AppLock
import com.jibon.xeno.ScreenOff
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.Icon
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.setValue
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import coil.imageLoader
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.Prefs

private val SPEEDS = listOf(0.75f, 1f, 1.25f, 1.5f, 2f)
private val MIN_SEC = listOf(0, 30, 60)

@Composable
fun SettingsScreen(vm: MainViewModel, nav: (String) -> Unit, back: () -> Unit) {
    val ctx = LocalContext.current
    val s by Prefs.settings.collectAsStateWithLifecycle()
    var adminTick by remember { mutableIntStateOf(0) }
    var setup by remember { mutableIntStateOf(0) } // 1 set PIN, 2 decoy PIN, 3 set PIN + turn on lock
    var pinTick by remember { mutableIntStateOf(0) }
    val hasPin = remember(pinTick) { AppLock.hasPin() }
    val version = remember { runCatching { ctx.packageManager.getPackageInfo(ctx.packageName, 0).versionName }.getOrNull() ?: "1.0.0" }

    LazyColumn(contentPadding = PaddingValues(bottom = 24.dp)) {
        item { ScreenHeader("Settings", onBack = back) }
        item { SectionTitle("Theme") }
        item {
            val modes = listOf("Auto" to 0) + THEMES.map { it.name to it.id }
            LazyRow(contentPadding = PaddingValues(horizontal = 20.dp, vertical = 8.dp), horizontalArrangement = Arrangement.spacedBy(14.dp)) {
                items(modes.size) { i ->
                    val (name, mode) = modes[i]
                    val spec = THEMES.firstOrNull { it.id == mode } ?: (if (ThemeManager.isDay()) THEMES[6] else THEMES[1])
                    val sel = s.themeMode == mode
                    Column(Modifier.width(92.dp).tap { Prefs.update { it.copy(themeMode = mode) } }, horizontalAlignment = Alignment.CenterHorizontally) {
                        Box(
                            Modifier.size(92.dp, 70.dp).clip(RoundedCornerShape(16.dp))
                                .background(Brush.verticalGradient(listOf(spec.bg, spec.bg2)))
                                .border(if (sel) 3.dp else 1.dp, if (sel) Neu.accent else Neu.sub.copy(alpha = 0.3f), RoundedCornerShape(16.dp)),
                            contentAlignment = Alignment.Center,
                        ) {
                            Box(Modifier.size(34.dp, 22.dp).clip(RoundedCornerShape(8.dp)).background(spec.surface))
                            Box(Modifier.align(Alignment.BottomEnd).padding(8.dp).size(12.dp).clip(CircleShape).background(spec.accent))
                        }
                        Spacer(Modifier.height(6.dp))
                        T(if (mode == 0) "Auto day/night" else name, 11, if (sel) FontWeight.Bold else FontWeight.Medium, if (sel) Neu.accent else Neu.sub, lines = 2, align = TextAlign.Center)
                    }
                }
            }
        }
        item { SectionTitle("Mode") }
        item {
            SwitchRow(Icons.Rounded.PlayCircle, "Simple mode (Playit style)", "Only two sides: Video and Audio. Turn off for the full XENO with every feature.", s.simpleMode) { v ->
                Prefs.update { it.copy(simpleMode = v) }
            }
        }
        item { SectionTitle("Playback") }
        item { SwitchRow(Icons.Rounded.History, "Resume videos", "Continue from where you stopped", s.resume) { v -> Prefs.update { it.copy(resume = v) } } }
        item {
            ValueRow(Icons.Rounded.Speed, "Default video speed", "Tap to change", "${s.speed}x") {
                Prefs.update { it.copy(speed = SPEEDS[(SPEEDS.indexOf(it.speed).coerceAtLeast(0) + 1) % SPEEDS.size]) }
            }
        }
        item { SwitchRow(Icons.Rounded.LightMode, "Keep screen on", "While a video is playing", s.keepAwake) { v -> Prefs.update { it.copy(keepAwake = v) } } }
        item { SwitchRow(Icons.Rounded.Tune, "Extra video tools", "Small row at the bottom of the video player: markers, subtitles, picture-in-picture", s.videoExtras) { v -> Prefs.update { it.copy(videoExtras = v) } } }
        item { SwitchRow(Icons.Rounded.Headphones, "Pause when headphones disconnect", "Music playback", s.pauseOnUnplug) { v -> Prefs.update { it.copy(pauseOnUnplug = v) } } }
        item { SwitchRow(Icons.Rounded.Album, "Rotate album disc", "Turn off to save battery", s.discSpin) { v -> Prefs.update { it.copy(discSpin = v) } } }
        item { SwitchRow(Icons.Rounded.ScreenLockPortrait, "Double-tap to turn off screen", "On the music player. Music keeps playing.", s.doubleTapOff) { v -> Prefs.update { it.copy(doubleTapOff = v) } } }
        item {
            val adminLauncher = rememberLauncherForActivityResult(ActivityResultContracts.StartActivityForResult()) { adminTick++ }
            val active = remember(adminTick) { ScreenOff.isAdmin(ctx) }
            ActionRow(
                Icons.Rounded.Lock, if (active) "Real screen-off: allowed" else "Allow real screen-off",
                if (active) "Double tap fully turns the screen off." else "Without this, double tap shows a black screen instead. Tap to allow once.",
            ) { if (!active) adminLauncher.launch(ScreenOff.requestIntent(ctx)) }
        }
        item { SectionTitle("Library") }
        item {
            ValueRow(Icons.Rounded.Timer, "Ignore short audio", "Hides clips shorter than this", if (s.minAudioSec == 0) "Off" else "${s.minAudioSec}s") {
                Prefs.update { it.copy(minAudioSec = MIN_SEC[(MIN_SEC.indexOf(it.minAudioSec).coerceAtLeast(0) + 1) % MIN_SEC.size]) }
                vm.scan(true)
            }
        }
        item {
            ActionRow(Icons.Rounded.DeleteSweep, "Clear thumbnail cache", "Frees memory; thumbnails reload when needed") {
                ctx.imageLoader.memoryCache?.clear(); Toast.makeText(ctx, "Cache cleared", Toast.LENGTH_SHORT).show()
            }
        }
        item {
            ActionRow(Icons.Rounded.RestartAlt, "Clear watch history", "Forget resume positions") {
                Prefs.clearHistory(); vm.bumpTick(); Toast.makeText(ctx, "History cleared", Toast.LENGTH_SHORT).show()
            }
        }
        item { SectionTitle("Privacy & security") }
        item { SwitchRow(Icons.Rounded.VisibilityOff, "Incognito mode", "Do not save watch history or resume positions", s.incognito) { v -> Prefs.update { it.copy(incognito = v) } } }
        item {
            SwitchRow(Icons.Rounded.Lock, "App lock (PIN)", "Ask for your PIN when XENO opens", s.appLock) { v ->
                if (v && !hasPin) setup = 3
                else Prefs.update { it.copy(appLock = v, shakeLock = if (v) it.shakeLock else false) }
            }
        }
        item { ActionRow(Icons.Rounded.Pin, if (hasPin) "Change PIN" else "Set PIN", "One 4-digit PIN for the app lock and the Secret Vault") { setup = 1 } }
        item {
            ActionRow(Icons.Rounded.Shield, "Decoy PIN", "A second PIN that opens an empty-looking vault") {
                if (hasPin) setup = 2 else Toast.makeText(ctx, "Set your PIN first", Toast.LENGTH_SHORT).show()
            }
        }
        item {
            SwitchRow(Icons.Rounded.Vibration, "Shake to lock", "Shake the phone twice to lock XENO (needs App lock)", s.shakeLock) { v ->
                if (v && !s.appLock) Toast.makeText(ctx, "Turn on App lock first", Toast.LENGTH_SHORT).show()
                else Prefs.update { it.copy(shakeLock = v) }
            }
        }
        item { ActionRow(Icons.Rounded.Lock, "Open Secret Vault", "Hide videos and songs behind your PIN. Shortcut: tap the XENO title 3 times.") { nav("vault") } }
        item { SectionTitle("About") }
        item {
            NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 8.dp), 24.dp, 5.dp) {
                Column(Modifier.fillMaxWidth().padding(24.dp), horizontalAlignment = Alignment.CenterHorizontally) {
                    JibonBadge(88.dp)
                    Spacer(Modifier.height(14.dp))
                    T("XENO Media Player", 20, FontWeight.Bold)
                    T("Version $version", 13, color = Neu.sub)
                    Spacer(Modifier.height(10.dp))
                    T("A fast, offline video and music player.", 14, color = Neu.sub, lines = 2, align = TextAlign.Center)
                    Spacer(Modifier.height(14.dp))
                    T("Made by Jibon", 15, FontWeight.SemiBold, Neu.accent)
                }
            }
        }
    }

    if (setup != 0) {
        PinSetupDialog(
            if (setup == 2) "Create decoy PIN" else "Create PIN",
            onDone = { pin ->
                if (setup == 2) {
                    if (AppLock.isRealPin(pin)) Toast.makeText(ctx, "Decoy PIN must be different", Toast.LENGTH_SHORT).show()
                    else { AppLock.setDecoy(pin); Toast.makeText(ctx, "Decoy PIN saved", Toast.LENGTH_SHORT).show() }
                } else {
                    AppLock.setPin(pin)
                    if (setup == 3) Prefs.update { it.copy(appLock = true) }
                }
                setup = 0
                pinTick++
            },
            onCancel = { setup = 0 },
        )
    }
}

@Composable
private fun RowShell(icon: ImageVector, title: String, sub: String, onClick: (() -> Unit)?, trailing: @Composable () -> Unit) {
    NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, onClick) {
        Row(Modifier.padding(14.dp), verticalAlignment = Alignment.CenterVertically) {
            Box(Modifier.size(42.dp).neuInset(CIRCLE), contentAlignment = Alignment.Center) {
                Icon(icon, null, tint = Neu.accent, modifier = Modifier.size(20.dp))
            }
            Spacer(Modifier.width(14.dp))
            Column(Modifier.weight(1f)) {
                T(title, 15, FontWeight.SemiBold, lines = 2)
                T(sub, 12, color = Neu.sub, lines = 2)
            }
            Spacer(Modifier.width(8.dp))
            trailing()
        }
    }
}

@Composable
private fun SwitchRow(icon: ImageVector, title: String, sub: String, checked: Boolean, onChange: (Boolean) -> Unit) =
    RowShell(icon, title, sub, null) { NeuSwitch(checked, onChange) }

@Composable
private fun ValueRow(icon: ImageVector, title: String, sub: String, value: String, onClick: () -> Unit) =
    RowShell(icon, title, sub, onClick) { T(value, 15, FontWeight.Bold, Neu.accent) }

@Composable
private fun ActionRow(icon: ImageVector, title: String, sub: String, onClick: () -> Unit) =
    RowShell(icon, title, sub, onClick) { Icon(Icons.Rounded.ChevronRight, null, tint = Neu.sub) }
```

---

## 36. `app/src/main/java/com/jibon/xeno/ui/SimpleScreen.kt`

```kotlin
package com.jibon.xeno.ui

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.grid.GridCells
import androidx.compose.foundation.lazy.grid.LazyVerticalGrid
import androidx.compose.foundation.lazy.grid.itemsIndexed as gridItemsIndexed
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.foundation.pager.HorizontalPager
import androidx.compose.foundation.pager.rememberPagerState
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.LibraryMusic
import androidx.compose.material.icons.rounded.Search
import androidx.compose.material.icons.rounded.Settings
import androidx.compose.material.icons.rounded.VideoLibrary
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.openVideos
import com.jibon.xeno.xeno
import kotlinx.coroutines.launch

/**
 * Simple mode (Playit style): exactly two sides, Video and Audio. Swipe or tap to switch.
 * No dashboard, playlists, equalizer or extra tools.
 */
@Composable
fun SimpleScreen(vm: MainViewModel, nav: (String) -> Unit) {
    val ctx = LocalContext.current
    val music = ctx.xeno.music
    val videos by vm.videos.collectAsStateWithLifecycle()
    val audios by vm.audios.collectAsStateWithLifecycle()
    val tick by vm.tick.collectAsStateWithLifecycle()
    val np by music.state.collectAsStateWithLifecycle()
    val pager = rememberPagerState(pageCount = { 2 })
    val scope = rememberCoroutineScope()

    Column(Modifier.fillMaxSize()) {
        Row(
            Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 12.dp),
            verticalAlignment = Alignment.CenterVertically,
        ) {
            Column(Modifier.weight(1f)) {
                T("XENO", 26, FontWeight.Bold, modifier = Modifier.tripleTap { nav("vault") })
                T("Made by Jibon", 12, color = Neu.sub)
            }
            NeuIconButton(Icons.Rounded.Search, "Search", { nav("search") }, size = 40.dp)
            Spacer(Modifier.width(10.dp))
            NeuIconButton(Icons.Rounded.Settings, "Settings", { nav("settings") }, size = 40.dp)
            Spacer(Modifier.width(10.dp))
            JibonBadge(40.dp)
        }
        Row(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 4.dp).neuInset(CIRCLE).padding(4.dp)) {
            listOf("Video  ${videos.size}", "Audio  ${audios.size}").forEachIndexed { i, label ->
                val sel = pager.currentPage == i
                Box(
                    Modifier.weight(1f).then(if (sel) Modifier.neuRaised(CIRCLE, 3.dp) else Modifier)
                        .tap { scope.launch { pager.animateScrollToPage(i) } }.padding(vertical = 10.dp),
                    contentAlignment = Alignment.Center,
                ) { T(label, 14, if (sel) FontWeight.Bold else FontWeight.Medium, if (sel) Neu.accent else Neu.sub) }
            }
        }
        HorizontalPager(pager, Modifier.weight(1f).fillMaxWidth()) { page ->
            if (page == 0) {
                if (videos.isEmpty()) EmptyState(Icons.Rounded.VideoLibrary, "No videos found on this device.")
                else LazyVerticalGrid(
                    GridCells.Fixed(2),
                    contentPadding = PaddingValues(start = 16.dp, end = 16.dp, top = 12.dp, bottom = 20.dp),
                    horizontalArrangement = Arrangement.spacedBy(12.dp), verticalArrangement = Arrangement.spacedBy(14.dp),
                ) {
                    gridItemsIndexed(videos, key = { _, v -> v.id }) { i, v ->
                        VideoGridCard(v, remember(v.id, tick) { Prefs.progress(v.id) }) { ctx.openVideos(videos, i) }
                    }
                }
            } else {
                if (audios.isEmpty()) EmptyState(Icons.Rounded.LibraryMusic, "No music found on this device.")
                else LazyColumn(contentPadding = PaddingValues(top = 8.dp, bottom = 20.dp)) {
                    itemsIndexed(audios, key = { _, a -> a.id }) { i, a ->
                        AudioRow(a, np.id == a.id, { music.playAudio(audios, i); nav("player") }, onTrailing = {})
                    }
                }
            }
        }
    }
}

/** Shown once, the first time the app opens: choose between the two app types. */
@Composable
fun ModeChooser(onPick: (simple: Boolean) -> Unit) {
    Column(
        Modifier.fillMaxSize().statusBarsPadding().navigationBarsPadding().padding(24.dp),
        verticalArrangement = Arrangement.Center, horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        JibonBadge(72.dp)
        Spacer(Modifier.height(14.dp))
        T("Welcome to XENO", 26, FontWeight.Bold)
        T("Made by Jibon", 13, color = Neu.sub)
        Spacer(Modifier.height(26.dp))
        T("Choose how you want to use it. You can change this later in Settings.", 14, color = Neu.sub, lines = 3, align = androidx.compose.ui.text.style.TextAlign.Center)
        Spacer(Modifier.height(22.dp))
        NeuCard(Modifier.fillMaxWidth(), 24.dp, 6.dp, { onPick(false) }) {
            Column(Modifier.padding(20.dp)) {
                T("Full XENO", 20, FontWeight.Bold, Neu.accent)
                Spacer(Modifier.height(6.dp))
                T("Everything: dashboard, themes, playlists, equalizer, folders, video tools and more.", 14, color = Neu.sub, lines = 4)
            }
        }
        Spacer(Modifier.height(18.dp))
        NeuCard(Modifier.fillMaxWidth(), 24.dp, 6.dp, { onPick(true) }) {
            Column(Modifier.padding(20.dp)) {
                T("Simple (Playit style)", 20, FontWeight.Bold, Neu.accent)
                Spacer(Modifier.height(6.dp))
                T("Just two sides: Video and Audio. Clean and fast, nothing else.", 14, color = Neu.sub, lines = 3)
            }
        }
    }
}
```

---

## 37. `app/src/main/java/com/jibon/xeno/ui/Thumb.kt`

```kotlin
package com.jibon.xeno.ui

import android.content.Context
import android.graphics.drawable.BitmapDrawable
import android.net.Uri
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.MusicNote
import androidx.compose.material3.Icon
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp
import coil.ImageLoader
import coil.compose.AsyncImage
import coil.decode.DataSource
import coil.fetch.DrawableResult
import coil.fetch.FetchResult
import coil.fetch.Fetcher
import coil.request.ImageRequest
import coil.request.Options
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext

/** Request model: thumbnails come from the system MediaStore thumbnail cache (fast, off the main thread). */
data class Thumb(val uri: Uri, val px: Int)

class ThumbFetcher(private val ctx: Context, private val d: Thumb) : Fetcher {
    override suspend fun fetch(): FetchResult? = withContext(Dispatchers.IO) {
        try {
            val bmp = ctx.contentResolver.loadThumbnail(d.uri, android.util.Size(d.px, d.px), null)
            DrawableResult(BitmapDrawable(ctx.resources, bmp), false, DataSource.DISK) as FetchResult
        } catch (e: Exception) {
            null
        }
    }

    class Factory(private val ctx: Context) : Fetcher.Factory<Thumb> {
        override fun create(data: Thumb, options: Options, imageLoader: ImageLoader): Fetcher = ThumbFetcher(ctx, data)
    }
}

@Composable
fun Thumbnail(
    uri: Uri, modifier: Modifier, px: Int = 256,
    icon: ImageVector = Icons.Rounded.MusicNote, radius: Dp = 14.dp,
) {
    val ctx = LocalContext.current
    val req = remember(uri, px) {
        ImageRequest.Builder(ctx).data(Thumb(uri, px)).memoryCacheKey("$uri#$px").size(px).build()
    }
    Box(modifier.neuInset(radius).clip(RoundedCornerShape(radius)), contentAlignment = Alignment.Center) {
        Icon(icon, null, tint = Neu.sub.copy(alpha = 0.45f), modifier = Modifier.size(22.dp))
        AsyncImage(req, null, Modifier.fillMaxSize(), contentScale = ContentScale.Crop)
    }
}
```

---

## 38. `app/src/main/java/com/jibon/xeno/ui/VaultScreen.kt`

```kotlin
package com.jibon.xeno.ui

import android.net.Uri
import android.os.Build
import android.provider.MediaStore
import android.widget.Toast
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.result.IntentSenderRequest
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.AlertDialog
import androidx.compose.material3.Checkbox
import androidx.compose.material3.CheckboxDefaults
import androidx.compose.material3.Icon
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.window.Dialog
import androidx.compose.ui.window.DialogProperties
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.AppLock
import com.jibon.xeno.data.AudioItem
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.Vault
import com.jibon.xeno.data.VaultItem
import com.jibon.xeno.data.VideoItem
import com.jibon.xeno.data.openVaultVideos
import com.jibon.xeno.xeno
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext

@Composable
fun VaultScreen(vm: MainViewModel, back: () -> Unit) {
    var unlocked by remember { mutableStateOf(false) }
    var err by remember { mutableStateOf(false) }

    if (!AppLock.hasPin()) {
        Box(Modifier.fillMaxSize())
        PinSetupDialog("Create vault PIN", { AppLock.setPin(it); AppLock.decoy = false; unlocked = true }, back)
        if (!unlocked) return
    }
    if (!unlocked) {
        Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
            PinPad("Secret Vault", if (err) "Wrong PIN" else "Enter your PIN", err) { pin ->
                val r = AppLock.check(pin)
                if (r == 0) err = true else { AppLock.decoy = r == 2; unlocked = true }
            }
        }
        return
    }
    VaultContent(vm, back)
}

@Composable
private fun VaultContent(vm: MainViewModel, back: () -> Unit) {
    val ctx = LocalContext.current
    val music = ctx.xeno.music
    val scope = rememberCoroutineScope()
    var refresh by remember { mutableIntStateOf(0) }
    var list by remember { mutableStateOf(emptyList<VaultItem>()) }
    var picker by remember { mutableStateOf(false) }
    var busy by remember { mutableStateOf(false) }
    var confirmDelete by remember { mutableStateOf<VaultItem?>(null) }
    val decoy = AppLock.decoy

    LaunchedEffect(refresh, decoy) {
        list = if (decoy) emptyList() else withContext(Dispatchers.IO) { Vault.list(ctx) }
    }
    val deleteLauncher = rememberLauncherForActivityResult(ActivityResultContracts.StartIntentSenderForResult()) {
        vm.scan(force = true)
    }

    fun moveToVault(videos: List<VideoItem>, audios: List<AudioItem>) {
        busy = true
        scope.launch {
            val moved = withContext(Dispatchers.IO) {
                val ok = ArrayList<Uri>()
                videos.forEach { if (Vault.add(ctx, it.uri, true)) ok.add(it.uri) }
                audios.forEach { if (Vault.add(ctx, it.uri, false)) ok.add(it.uri) }
                ok
            }
            busy = false
            refresh++
            if (moved.isEmpty()) {
                Toast.makeText(ctx, "Could not add these files", Toast.LENGTH_SHORT).show()
            } else if (Build.VERSION.SDK_INT >= 30) {
                try {
                    val pi = MediaStore.createDeleteRequest(ctx.contentResolver, moved)
                    deleteLauncher.launch(IntentSenderRequest.Builder(pi.intentSender).build())
                } catch (_: Exception) { }
            } else {
                Toast.makeText(ctx, "Added. Delete the originals yourself to fully hide them.", Toast.LENGTH_LONG).show()
            }
        }
    }

    Column(Modifier.fillMaxSize()) {
        ScreenHeader("Secret Vault", if (decoy) "0 items" else "${list.size} items", back) {
            if (!decoy) NeuIconButton(Icons.Rounded.Add, "Add files", { picker = true })
        }
        if (busy) T("Moving files…", 13, color = Neu.accent, modifier = Modifier.padding(horizontal = 20.dp))
        if (list.isEmpty()) EmptyState(Icons.Rounded.Lock, "Nothing here yet. Tap + to hide videos and songs from your library.")
        else LazyColumn(contentPadding = PaddingValues(bottom = 20.dp)) {
            items(list.size, key = { list[it].file.name }) { i ->
                val row = list[i]
                NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, {
                    if (row.isVideo) {
                        val vids = list.filter { v -> v.isVideo }
                        ctx.openVaultVideos(vids, vids.indexOf(row).coerceAtLeast(0))
                    } else {
                        val aud = list.filter { a -> !a.isVideo }
                        music.playFiles(aud, aud.indexOf(row).coerceAtLeast(0))
                    }
                }) {
                    Row(Modifier.padding(12.dp), verticalAlignment = Alignment.CenterVertically) {
                        Box(Modifier.size(44.dp).neuInset(CIRCLE), contentAlignment = Alignment.Center) {
                            Icon(if (row.isVideo) Icons.Rounded.VideoLibrary else Icons.Rounded.LibraryMusic, null, tint = Neu.accent)
                        }
                        Spacer(Modifier.width(12.dp))
                        Column(Modifier.weight(1f)) {
                            T(row.title, 15, FontWeight.SemiBold)
                            T(fmtSize(row.sizeBytes), 12, color = Neu.sub)
                        }
                        NeuIconButton(Icons.Rounded.Restore, "Restore to library", {
                            scope.launch {
                                val ok = withContext(Dispatchers.IO) { Vault.restore(ctx, row) }
                                Toast.makeText(ctx, if (ok) "Restored to library" else "Restore failed", Toast.LENGTH_SHORT).show()
                                refresh++
                                vm.scan(force = true)
                            }
                        }, size = 38.dp)
                        Spacer(Modifier.width(8.dp))
                        NeuIconButton(Icons.Rounded.Delete, "Delete", { confirmDelete = row }, size = 38.dp)
                    }
                }
            }
        }
    }

    confirmDelete?.let { d ->
        AlertDialog(
            onDismissRequest = { confirmDelete = null },
            title = { Text("Delete permanently?") },
            text = { Text(d.title) },
            confirmButton = { TextButton({ Vault.delete(d); confirmDelete = null; refresh++ }) { Text("Delete", color = Neu.accent) } },
            dismissButton = { TextButton({ confirmDelete = null }) { Text("Cancel", color = Neu.sub) } },
            containerColor = Neu.surface,
        )
    }
    if (picker) VaultPicker(vm, { picker = false }) { v, a -> picker = false; moveToVault(v, a) }
}

@Composable
private fun VaultPicker(vm: MainViewModel, onClose: () -> Unit, onConfirm: (List<VideoItem>, List<AudioItem>) -> Unit) {
    val videos by vm.videos.collectAsStateWithLifecycle()
    val audios by vm.audios.collectAsStateWithLifecycle()
    var tab by remember { mutableIntStateOf(0) }
    val selV = remember { mutableStateListOf<Long>() }
    val selA = remember { mutableStateListOf<Long>() }
    Dialog(onDismissRequest = onClose, properties = DialogProperties(usePlatformDefaultWidth = false)) {
        Column(Modifier.fillMaxSize().background(Neu.surface).statusBarsPadding().navigationBarsPadding()) {
            ScreenHeader("Add to vault", "${selV.size + selA.size} selected", onClose) {
                NeuIconButton(Icons.Rounded.Check, "Move to vault", {
                    onConfirm(videos.filter { it.id in selV }, audios.filter { it.id in selA })
                })
            }
            Row(Modifier.fillMaxWidth().padding(horizontal = 20.dp).neuInset(CIRCLE).padding(4.dp)) {
                listOf("Videos", "Songs").forEachIndexed { i, label ->
                    val sel = tab == i
                    Box(
                        Modifier.weight(1f).then(if (sel) Modifier.neuRaised(CIRCLE, 3.dp) else Modifier).tap { tab = i }.padding(vertical = 10.dp),
                        contentAlignment = Alignment.Center,
                    ) { T(label, 14, if (sel) FontWeight.Bold else FontWeight.Medium, if (sel) Neu.accent else Neu.sub) }
                }
            }
            LazyColumn(Modifier.weight(1f), contentPadding = PaddingValues(vertical = 8.dp)) {
                if (tab == 0) items(videos.size, key = { "v${videos[it].id}" }) { i ->
                    val v = videos[i]
                    PickRow(v.title, v.id in selV) { if (v.id in selV) selV.remove(v.id) else selV.add(v.id) }
                } else items(audios.size, key = { "a${audios[it].id}" }) { i ->
                    val a = audios[i]
                    PickRow(a.title, a.id in selA) { if (a.id in selA) selA.remove(a.id) else selA.add(a.id) }
                }
            }
        }
    }
}

@Composable
private fun PickRow(title: String, checked: Boolean, onToggle: () -> Unit) {
    Row(
        Modifier.fillMaxWidth().tap { onToggle() }.padding(horizontal = 20.dp, vertical = 8.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Checkbox(checked, { onToggle() }, colors = CheckboxDefaults.colors(checkedColor = Neu.accent, uncheckedColor = Neu.sub))
        Spacer(Modifier.width(8.dp))
        T(title, 15)
    }
}
```

---

## 39. `app/src/main/res/drawable/ic_launcher_foreground.xml`

```xml
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="108dp" android:height="108dp"
    android:viewportWidth="108" android:viewportHeight="108">
    <path android:fillColor="#C8613F" android:pathData="M54,54m-27,0a27,27 0,1 1,54 0a27,27 0,1 1,-54 0" />
    <path android:fillColor="#F4EFE8" android:pathData="M46,40 L46,68 L70,54 Z" />
</vector>
```

---

## 40. `app/src/main/res/mipmap-anydpi/ic_launcher.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@color/xeno_bg" />
    <foreground android:drawable="@drawable/ic_launcher_foreground" />
</adaptive-icon>
```

---

## 41. `app/src/main/res/values/themes.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="xeno_bg">#E9E4DC</color>
    <style name="Theme.Xeno" parent="android:Theme.Material.Light.NoActionBar">
        <item name="android:windowBackground">@color/xeno_bg</item>
        <item name="android:statusBarColor">@android:color/transparent</item>
        <item name="android:navigationBarColor">@android:color/transparent</item>
        <item name="android:windowLightStatusBar">true</item>
        <item name="android:windowLightNavigationBar">true</item>
    </style>
    <style name="Theme.Xeno.Video" parent="Theme.Xeno">
        <item name="android:windowBackground">@android:color/black</item>
        <item name="android:windowLightStatusBar">false</item>
        <item name="android:windowLightNavigationBar">false</item>
    </style>
</resources>
```

---

## 42. `app/src/main/res/xml/device_admin.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<device-admin xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-policies>
        <force-lock />
    </uses-policies>
</device-admin>
```
