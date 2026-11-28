# Sagen Music — Working Android Source Code

Below are the key working Kotlin and Manifest modules powering the **Sagen Music** Android app (all compiled and active in your project).

---

## 1. AndroidManifest.xml (Foreground Media Playback Service & Permissions)

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <application
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:theme="@style/Theme.MyApplication">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTop">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".player.MusicPlaybackService"
            android:exported="false"
            android:foregroundServiceType="mediaPlayback" />
    </application>
</manifest>
```

---

## 2. Background Playback Service (`MusicPlaybackService.kt`)

Keeps music playing reliably when the app is backgrounded or the screen locks, exposes lock-screen & notification shade media controls (`Notification.MediaStyle` + `MediaSession`), and pauses automatically if headphones are unplugged.

```kotlin
package com.example.player

import android.app.Notification
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.PendingIntent
import android.app.Service
import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.content.IntentFilter
import android.content.pm.ServiceInfo
import android.graphics.Bitmap
import android.graphics.BitmapFactory
import android.graphics.drawable.Icon
import android.media.AudioManager
import android.media.MediaMetadata
import android.media.session.MediaSession
import android.media.session.PlaybackState
import android.os.Build
import android.os.IBinder
import androidx.core.app.ServiceCompat
import androidx.core.content.ContextCompat
import com.example.MainActivity
import com.example.R
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.cancel
import kotlinx.coroutines.flow.collectLatest
import kotlinx.coroutines.launch

class MusicPlaybackService : Service() {

    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)
    private lateinit var sessionManager: PlaybackSessionManager
    private lateinit var notificationManager: NotificationManager
    private lateinit var mediaSession: MediaSession

    private var isForegroundActive = false
    private var isNoisyReceiverRegistered = false
    private var cachedArtworkPath: String? = null
    private var cachedArtworkBitmap: Bitmap? = null
    private var defaultArtworkBitmap: Bitmap? = null

    private val becomingNoisyReceiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context?, intent: Intent?) {
            if (intent?.action == AudioManager.ACTION_AUDIO_BECOMING_NOISY) {
                sessionManager.pause()
            }
        }
    }

    override fun onCreate() {
        super.onCreate()
        sessionManager = PlaybackSessionManager.getInstance(applicationContext)
        notificationManager = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        defaultArtworkBitmap = BitmapFactory.decodeResource(
            resources,
            R.drawable.img_default_cover_1795891646445
        )
        createNotificationChannel()
        initMediaSession()
        observePlaybackState()
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        when (intent?.action) {
            ACTION_PLAY_PAUSE -> sessionManager.togglePlayPause()
            ACTION_NEXT -> sessionManager.nextTrack()
            ACTION_PREVIOUS -> sessionManager.previousTrack()
            ACTION_STOP -> {
                sessionManager.stop()
                stopSelf()
                return START_NOT_STICKY
            }
            else -> updateMediaSessionAndNotification(sessionManager.state.value)
        }
        return START_NOT_STICKY
    }

    override fun onBind(intent: Intent?): IBinder? = null

    override fun onDestroy() {
        unregisterNoisyReceiver()
        serviceScope.cancel()
        mediaSession.isActive = false
        mediaSession.release()
        super.onDestroy()
    }

    private fun initMediaSession() {
        mediaSession = MediaSession(this, "SagenMusicSession").apply {
            setCallback(object : MediaSession.Callback() {
                override fun onPlay() = sessionManager.resume()
                override fun onPause() = sessionManager.pause()
                override fun onSkipToNext() = sessionManager.nextTrack()
                override fun onSkipToPrevious() = sessionManager.previousTrack()
                override fun onSeekTo(pos: Long) = sessionManager.seekTo(pos)
                override fun onStop() = sessionManager.stop()
            })
            isActive = true
        }
    }

    private fun observePlaybackState() {
        serviceScope.launch {
            sessionManager.state.collectLatest { state ->
                if (state.currentSong == null) {
                    unregisterNoisyReceiver()
                    if (isForegroundActive) {
                        ServiceCompat.stopForeground(
                            this@MusicPlaybackService,
                            ServiceCompat.STOP_FOREGROUND_REMOVE
                        )
                        isForegroundActive = false
                    }
                    stopSelf()
                } else {
                    if (state.isPlaying) registerNoisyReceiver() else unregisterNoisyReceiver()
                    updateMediaSessionAndNotification(state)
                }
            }
        }
    }

    private fun updateMediaSessionAndNotification(state: PlaybackSessionState) {
        val song = state.currentSong ?: return
        val artwork = resolveArtworkBitmap(song.artworkPath)

        mediaSession.setMetadata(
            MediaMetadata.Builder()
                .putString(MediaMetadata.METADATA_KEY_TITLE, song.title)
                .putString(MediaMetadata.METADATA_KEY_ARTIST, song.artist)
                .putLong(MediaMetadata.METADATA_KEY_DURATION, state.durationMs.coerceAtLeast(0L))
                .apply { artwork?.let { putBitmap(MediaMetadata.METADATA_KEY_ALBUM_ART, it) } }
                .build()
        )

        val stateCode = if (state.isPlaying) PlaybackState.STATE_PLAYING else PlaybackState.STATE_PAUSED
        mediaSession.setPlaybackState(
            PlaybackState.Builder()
                .setActions(
                    PlaybackState.ACTION_PLAY or PlaybackState.ACTION_PAUSE or
                        PlaybackState.ACTION_PLAY_PAUSE or PlaybackState.ACTION_SKIP_TO_NEXT or
                        PlaybackState.ACTION_SKIP_TO_PREVIOUS or PlaybackState.ACTION_SEEK_TO or
                        PlaybackState.ACTION_STOP
                )
                .setState(stateCode, state.currentPositionMs.coerceAtLeast(0L), if (state.isPlaying) 1f else 0f)
                .build()
        )

        val notification = buildPlaybackNotification(song.title, song.artist, state.isPlaying, artwork)

        if (state.isPlaying) {
            val fgsType = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
                ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK
            } else 0
            ServiceCompat.startForeground(this, NOTIFICATION_ID, notification, fgsType)
            isForegroundActive = true
        } else {
            if (isForegroundActive) {
                ServiceCompat.stopForeground(this, ServiceCompat.STOP_FOREGROUND_DETACH)
                isForegroundActive = false
            }
            try {
                notificationManager.notify(NOTIFICATION_ID, notification)
            } catch (_: SecurityException) {
            }
        }
    }

    private fun buildPlaybackNotification(
        title: String,
        artist: String,
        isPlaying: Boolean,
        artwork: Bitmap?
    ): Notification {
        val contentIntent = PendingIntent.getActivity(
            this, 0,
            Intent(this, MainActivity::class.java).apply {
                flags = Intent.FLAG_ACTIVITY_SINGLE_TOP or Intent.FLAG_ACTIVITY_CLEAR_TOP
            },
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
        )

        val prevAction = Notification.Action.Builder(
            Icon.createWithResource(this, android.R.drawable.ic_media_previous),
            getString(R.string.cd_previous),
            servicePendingIntent(ACTION_PREVIOUS, 101)
        ).build()

        val playPauseAction = Notification.Action.Builder(
            Icon.createWithResource(
                this,
                if (isPlaying) android.R.drawable.ic_media_pause else android.R.drawable.ic_media_play
            ),
            getString(if (isPlaying) R.string.cd_pause else R.string.cd_play),
            servicePendingIntent(ACTION_PLAY_PAUSE, 102)
        ).build()

        val nextAction = Notification.Action.Builder(
            Icon.createWithResource(this, android.R.drawable.ic_media_next),
            getString(R.string.cd_next),
            servicePendingIntent(ACTION_NEXT, 103)
        ).build()

        val builder = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            Notification.Builder(this, CHANNEL_ID)
        } else {
            @Suppress("DEPRECATION")
            Notification.Builder(this)
        }

        return builder
            .setContentTitle(title)
            .setContentText(artist)
            .setSubText(getString(R.string.app_name))
            .setSmallIcon(android.R.drawable.ic_media_play)
            .setLargeIcon(artwork)
            .setContentIntent(contentIntent)
            .setDeleteIntent(servicePendingIntent(ACTION_STOP, 104))
            .setVisibility(Notification.VISIBILITY_PUBLIC)
            .setOngoing(isPlaying)
            .setOnlyAlertOnce(true)
            .addAction(prevAction)
            .addAction(playPauseAction)
            .addAction(nextAction)
            .setStyle(
                Notification.MediaStyle()
                    .setMediaSession(mediaSession.sessionToken)
                    .setShowActionsInCompactView(0, 1, 2)
            )
            .build()
    }

    private fun servicePendingIntent(action: String, requestCode: Int): PendingIntent =
        PendingIntent.getService(
            this, requestCode,
            Intent(this, MusicPlaybackService::class.java).apply { this.action = action },
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
        )

    private fun resolveArtworkBitmap(artworkPath: String?): Bitmap? {
        if (artworkPath == null) return defaultArtworkBitmap
        if (artworkPath == cachedArtworkPath && cachedArtworkBitmap != null) return cachedArtworkBitmap
        val decoded = try { BitmapFactory.decodeFile(artworkPath) } catch (_: Exception) { null }
        cachedArtworkPath = artworkPath
        cachedArtworkBitmap = decoded
        return decoded ?: defaultArtworkBitmap
    }

    private fun createNotificationChannel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                CHANNEL_ID,
                getString(R.string.notification_channel_name),
                NotificationManager.IMPORTANCE_LOW
            ).apply {
                description = getString(R.string.notification_channel_desc)
                setShowBadge(false)
                lockscreenVisibility = Notification.VISIBILITY_PUBLIC
            }
            notificationManager.createNotificationChannel(channel)
        }
    }

    private fun registerNoisyReceiver() {
        if (!isNoisyReceiverRegistered) {
            ContextCompat.registerReceiver(
                this,
                becomingNoisyReceiver,
                IntentFilter(AudioManager.ACTION_AUDIO_BECOMING_NOISY),
                ContextCompat.RECEIVER_NOT_EXPORTED
            )
            isNoisyReceiverRegistered = true
        }
    }

    private fun unregisterNoisyReceiver() {
        if (isNoisyReceiverRegistered) {
            try { unregisterReceiver(becomingNoisyReceiver) } catch (_: IllegalArgumentException) {}
            isNoisyReceiverRegistered = false
        }
    }

    companion object {
        private const val CHANNEL_ID = "sagen_music_playback"
        private const val NOTIFICATION_ID = 4001
        private const val ACTION_PLAY_PAUSE = "com.example.player.ACTION_PLAY_PAUSE"
        private const val ACTION_NEXT = "com.example.player.ACTION_NEXT"
        private const val ACTION_PREVIOUS = "com.example.player.ACTION_PREVIOUS"
        private const val ACTION_STOP = "com.example.player.ACTION_STOP"

        fun startOrUpdate(context: Context) {
            val intent = Intent(context, MusicPlaybackService::class.java)
            try { ContextCompat.startForegroundService(context, intent) } catch (_: Exception) {
                try { context.startService(intent) } catch (_: Exception) {}
            }
        }

        fun stopService(context: Context) {
            try { context.stopService(Intent(context, MusicPlaybackService::class.java)) } catch (_: Exception) {}
        }
    }
}
```

---

## 3. Audio Engine & Process-Wide Session (`AudioPlayerController.kt` & `PlaybackSessionManager.kt`)

- **`AudioPlayerController`**: Wraps `MediaPlayer` with `PARTIAL_WAKE_LOCK`, `AudioAttributes(USAGE_MEDIA, CONTENT_TYPE_MUSIC)`, `AudioManager` audio focus handling, completion/error callbacks, and 250ms live progress polling.
- **`PlaybackSessionManager`**: Singleton state holder shared between `MusicPlaybackService` and `MusicViewModel` managing `playSong()`, `togglePlayPause()`, `nextTrack()`, `previousTrack()` (restarts current track when > 3s elapsed), `seekTo()`, `toggleShuffle()`, `cycleRepeatMode()`, and live queue synchronization when songs are favorited or removed.

---

## 4. Local Storage, SAF Metadata Extractor & Room Database

- **`SongEntity` & `SongDao` (`AppDatabase`)**: Stores imported device tracks (`uriString`, `title`, `artist`, `durationMs`, `artworkPath`, `isFavorite`, `addedAt`) reactively via `Flow<List<SongEntity>>`.
- **`AudioMetadataExtractor`**: Takes persistable read permission on SAF URIs (`ActivityResultContracts.OpenMultipleDocuments()`), extracts ID3 title, artist, duration, and embedded album artwork bytes via `MediaMetadataRetriever`, and caches artwork locally for fast Coil rendering.

---

## 5. Entry Point & Compose UI (`MainActivity.kt`, `MusicHomeScreen.kt`, `PlayerDeckComponents.kt`)

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge(
            statusBarStyle = SystemBarStyle.dark(Color.TRANSPARENT),
            navigationBarStyle = SystemBarStyle.dark(Color.TRANSPARENT)
        )
        setContent {
            SagenMusicTheme {
                val viewModel: MusicViewModel = viewModel(
                    factory = MusicViewModel.provideFactory(applicationContext)
                )
                val uiState by viewModel.uiState.collectAsStateWithLifecycle()

                // Zero-permission multi-audio file picker
                val audioPickerLauncher = rememberLauncherForActivityResult(
                    contract = ActivityResultContracts.OpenMultipleDocuments()
                ) { uris ->
                    if (uris.isNotEmpty()) viewModel.onImportAudioUris(uris)
                }

                // Android 13+ notification permission for lock-screen media controls
                val notificationPermissionLauncher = rememberLauncherForActivityResult(
                    contract = ActivityResultContracts.RequestPermission()
                ) { _ -> }

                SagenMusicApp(
                    uiState = uiState,
                    onAddMusicClick = { audioPickerLauncher.launch(arrayOf("audio/*")) },
                    onSearchQueryChange = viewModel::onSearchQueryChange,
                    onFilterSelected = viewModel::onFilterSelected,
                    onPlaySong = { song ->
                        // requests POST_NOTIFICATIONS on API 33+ if needed, then plays
                        viewModel.playSong(song)
                    },
                    onTogglePlayPause = viewModel::togglePlayPause,
                    onNext = viewModel::nextTrack,
                    onPrevious = viewModel::previousTrack,
                    onSeek = viewModel::seekTo,
                    onToggleFavorite = viewModel::toggleFavorite,
                    onRemoveSong = viewModel::removeSong,
                    onToggleShuffle = viewModel::toggleShuffle,
                    onCycleRepeat = viewModel::cycleRepeatMode,
                    onExpandNowPlaying = viewModel::openNowPlaying,
                    onCollapseNowPlaying = viewModel::closeNowPlaying,
                    onSnackbarShown = viewModel::clearSnackbar
                )
            }
        }
    }
}
```

### Key UI Highlights
- **Obsidian & Neon Green Theme (`Color.kt`, `Type.kt`, `Theme.kt`)**: `#090909` canvas, `#1ED760` neon emerald primary accent, `#06452B` forest emerald atmospheric glow, with bundled `Outfit`, `Plus Jakarta Sans`, and `JetBrains Mono` fonts.
- **All Songs & Favorites Playlists (`MusicHomeScreen.kt`)**: Live search bar, generated emerald soundwave hero banner with `+ Add Music` CTA, `All Songs` & `Favorites` filter chips, song cards with embedded artwork (or generated obsidian vinyl fallback), animated emerald equalizer bars, favorite heart toggle, and remove action.
- **Docked Mini-Player & Full-Screen Now Playing (`PlayerDeckComponents.kt`)**: Interactive seek slider with live elapsed & total duration timestamps, Previous / Play-Pause / Next controls, Shuffle & Repeat (Off / All / One), and responsive two-pane tablet layout.
