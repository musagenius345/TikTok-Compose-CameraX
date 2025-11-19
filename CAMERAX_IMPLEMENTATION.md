# CameraX Implementation Guide
**A Comprehensive Technical Reference for Android Camera Development**

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Architecture & Core Concepts](#2-architecture--core-concepts)
3. [Dependencies & Setup](#3-dependencies--setup)
4. [Permissions Management](#4-permissions-management)
5. [ProcessCameraProvider & Lifecycle](#5-processcameraprovider--lifecycle)
6. [Use Cases Deep Dive](#6-use-cases-deep-dive)
7. [Camera Configuration](#7-camera-configuration)
8. [Preview Implementation](#8-preview-implementation)
9. [Image Capture](#9-image-capture)
10. [Video Recording](#10-video-recording)
11. [Image Analysis](#11-image-analysis)
12. [Camera Controls](#12-camera-controls)
13. [Compose Integration](#13-compose-integration)
14. [Error Handling](#14-error-handling)
15. [Threading Model](#15-threading-model)
16. [Camera2 Interop](#16-camera2-interop)
17. [Extensions API](#17-extensions-api)
18. [Performance Optimization](#18-performance-optimization)
19. [Best Practices](#19-best-practices)

---

## 1. Introduction

### What is CameraX?

CameraX is a Jetpack library that simplifies camera app development on Android. It provides:
- **Lifecycle-aware APIs** that automatically handle configuration changes
- **Consistent behavior** across devices (handles device-specific quirks internally)
- **Use case-based architecture** for modular camera functionality
- **Camera2 API wrapper** with simpler abstractions
- **Extensions support** for vendor-specific features

### CameraX Architecture Layers

```
┌─────────────────────────────────────┐
│   Application Layer (Your Code)     │
├─────────────────────────────────────┤
│   CameraX Core (Use Cases)          │
│   - Preview                          │
│   - ImageCapture                     │
│   - VideoCapture                     │
│   - ImageAnalysis                    │
├─────────────────────────────────────┤
│   CameraX Camera2 Implementation     │
├─────────────────────────────────────┤
│   Android Camera2 API                │
├─────────────────────────────────────┤
│   Hardware Abstraction Layer (HAL)   │
└─────────────────────────────────────┘
```

---

## 2. Architecture & Core Concepts

### 2.1 Key Components

#### **ProcessCameraProvider**
- Singleton that manages camera lifecycle
- Binds use cases to lifecycle owners
- Returns `ListenableFuture<ProcessCameraProvider>` for async initialization

#### **Use Cases**
- Self-contained modules for specific camera operations
- Can be bound/unbound independently
- Share camera resources when bound together

#### **CameraSelector**
- Selects which physical camera to use (front/back)
- Filter criteria: lens facing, camera capabilities

#### **CameraInfo**
- Query camera capabilities and state
- Read-only interface for camera properties

#### **CameraControl**
- Control camera operations (focus, zoom, flash, exposure)
- Returns `ListenableFuture` for async operations

### 2.2 Use Case Composition

CameraX allows binding multiple use cases simultaneously:

```
┌──────────────────────────────────────────┐
│     ProcessCameraProvider                │
│                                           │
│  ┌────────┐  ┌────────┐  ┌────────┐    │
│  │Preview │  │ Image  │  │ Image  │    │
│  │        │  │Capture │  │Analysis│    │
│  └────────┘  └────────┘  └────────┘    │
│                                           │
│         Bound to LifecycleOwner          │
└──────────────────────────────────────────┘
```

**Binding Rules:**
- Maximum 3 use cases simultaneously
- Only 1 `VideoCapture` or `ImageCapture` per binding
- Preview + ImageCapture + ImageAnalysis (most common combination)
- Preview + VideoCapture + ImageAnalysis

---

## 3. Dependencies & Setup

### 3.1 Gradle Dependencies

**Project-level build.gradle:**
```gradle
buildscript {
    ext {
        camerax_version = "1.3.0" // Latest stable
    }
}
```

**Module-level build.gradle:**
```gradle
dependencies {
    // Core library
    implementation "androidx.camera:camera-core:${camerax_version}"

    // Camera2 implementation (required)
    implementation "androidx.camera:camera-camera2:${camerax_version}"

    // Lifecycle integration
    implementation "androidx.camera:camera-lifecycle:${camerax_version}"

    // Video recording
    implementation "androidx.camera:camera-video:${camerax_version}"

    // PreviewView widget
    implementation "androidx.camera:camera-view:${camerax_version}"

    // Vendor extensions (optional - for effects like bokeh, HDR)
    implementation "androidx.camera:camera-extensions:${camerax_version}"

    // MLKit integration (optional)
    implementation "androidx.camera:camera-mlkit-vision:${camerax_version}"

    // Guava for ListenableFuture (if not using Kotlin coroutines)
    implementation "com.google.guava:guava:31.0.1-android"
}
```

### 3.2 Version Compatibility Matrix

| CameraX Version | Min Android API | Target API | Camera2 Level |
|-----------------|-----------------|------------|---------------|
| 1.0.x           | 21              | 30         | LIMITED       |
| 1.1.x           | 21              | 31         | LIMITED       |
| 1.2.x           | 21              | 33         | LIMITED       |
| 1.3.x           | 21              | 34         | LIMITED       |

**Camera2 Support Levels:**
- `LEGACY` - Limited feature set, backwards compatibility mode
- `LIMITED` - Basic features, most common level
- `FULL` - Advanced features like manual control, RAW capture
- `LEVEL_3` - YUV reprocessing, RAW burst capture

### 3.3 ProGuard Rules

**proguard-rules.pro:**
```proguard
# CameraX
-keep class androidx.camera.** { *; }
-keep interface androidx.camera.** { *; }
-dontwarn androidx.camera.**

# Guava (for ListenableFuture)
-dontwarn com.google.common.**
-keep class com.google.common.util.concurrent.ListenableFuture { *; }
```

---

## 4. Permissions Management

### 4.1 Manifest Permissions

**AndroidManifest.xml:**
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Camera permission (required) -->
    <uses-permission android:name="android.permission.CAMERA" />

    <!-- Audio recording for video (optional) -->
    <uses-permission android:name="android.permission.RECORD_AUDIO" />

    <!-- Write to external storage (Android < 10) -->
    <uses-permission
        android:name="android.permission.WRITE_EXTERNAL_STORAGE"
        android:maxSdkVersion="28" />

    <!-- Read external storage -->
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

    <!-- Media images (Android 13+) -->
    <uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
    <uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />

    <!-- Camera hardware features -->
    <uses-feature
        android:name="android.hardware.camera"
        android:required="false" />
    <uses-feature
        android:name="android.hardware.camera.any"
        android:required="false" />
    <uses-feature
        android:name="android.hardware.camera.front"
        android:required="false" />
    <uses-feature
        android:name="android.hardware.camera.autofocus"
        android:required="false" />

</manifest>
```

**Feature Requirements:**
- `android:required="true"` - App requires this hardware (filters in Play Store)
- `android:required="false"` - Optional, check at runtime

### 4.2 Runtime Permissions (Traditional)

**Check & Request:**
```kotlin
class CameraActivity : AppCompatActivity() {

    private val PERMISSIONS_REQUIRED = arrayOf(
        Manifest.permission.CAMERA,
        Manifest.permission.RECORD_AUDIO
    )

    private val REQUEST_CODE_PERMISSIONS = 10

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        if (hasPermissions()) {
            startCamera()
        } else {
            requestPermissions(PERMISSIONS_REQUIRED, REQUEST_CODE_PERMISSIONS)
        }
    }

    private fun hasPermissions(): Boolean {
        return PERMISSIONS_REQUIRED.all {
            ContextCompat.checkSelfPermission(this, it) == PackageManager.PERMISSION_GRANTED
        }
    }

    override fun onRequestPermissionsResult(
        requestCode: Int,
        permissions: Array<String>,
        grantResults: IntArray
    ) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults)

        if (requestCode == REQUEST_CODE_PERMISSIONS) {
            if (grantResults.all { it == PackageManager.PERMISSION_GRANTED }) {
                startCamera()
            } else {
                handlePermissionDenied()
            }
        }
    }

    private fun handlePermissionDenied() {
        val shouldShowRationale = PERMISSIONS_REQUIRED.any {
            shouldShowRequestPermissionRationale(it)
        }

        if (shouldShowRationale) {
            // Show explanation dialog, then re-request
            showPermissionRationaleDialog()
        } else {
            // User selected "Don't ask again", navigate to settings
            openAppSettings()
        }
    }

    private fun openAppSettings() {
        val intent = Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS).apply {
            data = Uri.fromParts("package", packageName, null)
            flags = Intent.FLAG_ACTIVITY_NEW_TASK
        }
        startActivity(intent)
    }
}
```

### 4.3 Runtime Permissions (Compose + Accompanist)

**Accompanist Permissions Library:**
```gradle
dependencies {
    implementation "com.google.accompanist:accompanist-permissions:0.32.0"
}
```

**Compose Implementation:**
```kotlin
@OptIn(ExperimentalPermissionsApi::class)
@Composable
fun CameraPermissionScreen() {
    val context = LocalContext.current

    // Multiple permissions
    val permissionsState = rememberMultiplePermissionsState(
        permissions = listOf(
            Manifest.permission.CAMERA,
            Manifest.permission.RECORD_AUDIO
        )
    )

    // Request permissions on first composition
    LaunchedEffect(Unit) {
        if (!permissionsState.allPermissionsGranted) {
            permissionsState.launchMultiplePermissionRequest()
        }
    }

    when {
        permissionsState.allPermissionsGranted -> {
            CameraScreen()
        }
        permissionsState.shouldShowRationale -> {
            PermissionRationaleScreen(
                onRequestPermission = {
                    permissionsState.launchMultiplePermissionRequest()
                }
            )
        }
        else -> {
            PermissionDeniedScreen(
                onOpenSettings = {
                    context.openAppSettings()
                }
            )
        }
    }
}

// Per-permission status check
@OptIn(ExperimentalPermissionsApi::class)
@Composable
fun DetailedPermissionCheck() {
    val permissionsState = rememberMultiplePermissionsState(
        permissions = listOf(
            Manifest.permission.CAMERA,
            Manifest.permission.RECORD_AUDIO
        )
    )

    permissionsState.permissions.forEach { permissionState ->
        when (permissionState.permission) {
            Manifest.permission.CAMERA -> {
                when {
                    permissionState.status.isGranted -> {
                        Text("Camera: Granted")
                    }
                    permissionState.status.shouldShowRationale -> {
                        Text("Camera: Show rationale")
                        Button(onClick = { permissionState.launchPermissionRequest() }) {
                            Text("Request Camera")
                        }
                    }
                    else -> {
                        Text("Camera: Denied")
                    }
                }
            }
        }
    }
}
```

### 4.4 Permission States

```kotlin
sealed class PermissionStatus {
    object Granted : PermissionStatus()
    object Denied : PermissionStatus()
    object PermanentlyDenied : PermissionStatus()
    object RationaleRequired : PermissionStatus()
}

fun checkPermissionStatus(
    activity: Activity,
    permission: String
): PermissionStatus {
    return when {
        ContextCompat.checkSelfPermission(activity, permission) ==
            PackageManager.PERMISSION_GRANTED -> {
            PermissionStatus.Granted
        }
        activity.shouldShowRequestPermissionRationale(permission) -> {
            PermissionStatus.RationaleRequired
        }
        else -> {
            // Check if user has been asked before via SharedPreferences
            val prefs = activity.getPreferences(Context.MODE_PRIVATE)
            val hasAskedBefore = prefs.getBoolean("asked_$permission", false)

            if (hasAskedBefore) {
                PermissionStatus.PermanentlyDenied
            } else {
                PermissionStatus.Denied
            }
        }
    }
}
```

---

## 5. ProcessCameraProvider & Lifecycle

### 5.1 Obtaining ProcessCameraProvider

**Async with ListenableFuture:**
```kotlin
val cameraProviderFuture: ListenableFuture<ProcessCameraProvider> =
    ProcessCameraProvider.getInstance(context)

cameraProviderFuture.addListener({
    try {
        val cameraProvider: ProcessCameraProvider = cameraProviderFuture.get()
        bindCameraUseCases(cameraProvider)
    } catch (e: ExecutionException) {
        Log.e(TAG, "Error starting camera", e)
    } catch (e: InterruptedException) {
        Log.e(TAG, "Camera provider initialization interrupted", e)
    }
}, ContextCompat.getMainExecutor(context))
```

**With Kotlin Coroutines:**
```kotlin
suspend fun getCameraProvider(context: Context): ProcessCameraProvider {
    return ProcessCameraProvider.getInstance(context).await()
}

// Extension function
suspend fun <T> ListenableFuture<T>.await(): T {
    return suspendCancellableCoroutine { continuation ->
        addListener({
            try {
                continuation.resume(get())
            } catch (e: Exception) {
                continuation.resumeWithException(e)
            }
        }, ContextCompat.getMainExecutor(context))
    }
}

// Usage
lifecycleScope.launch {
    try {
        val cameraProvider = getCameraProvider(this@MainActivity)
        bindCameraUseCases(cameraProvider)
    } catch (e: Exception) {
        Log.e(TAG, "Camera initialization failed", e)
    }
}
```

### 5.2 Lifecycle Binding

**Fragment/Activity:**
```kotlin
class CameraFragment : Fragment() {

    private lateinit var cameraProvider: ProcessCameraProvider

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        val cameraProviderFuture = ProcessCameraProvider.getInstance(requireContext())
        cameraProviderFuture.addListener({
            cameraProvider = cameraProviderFuture.get()
            bindCamera()
        }, ContextCompat.getMainExecutor(requireContext()))
    }

    private fun bindCamera() {
        // Select camera
        val cameraSelector = CameraSelector.DEFAULT_BACK_CAMERA

        // Build use cases
        val preview = Preview.Builder().build()
        val imageCapture = ImageCapture.Builder().build()

        try {
            // Unbind all previous bindings
            cameraProvider.unbindAll()

            // Bind to lifecycle
            val camera = cameraProvider.bindToLifecycle(
                viewLifecycleOwner,  // LifecycleOwner
                cameraSelector,       // Which camera
                preview,              // Use cases...
                imageCapture
            )

            // Connect preview to PreviewView
            preview.setSurfaceProvider(previewView.surfaceProvider)

            // Access camera control
            val cameraControl = camera.cameraControl
            val cameraInfo = camera.cameraInfo

        } catch (e: Exception) {
            Log.e(TAG, "Camera binding failed", e)
        }
    }

    override fun onDestroyView() {
        super.onDestroyView()
        cameraProvider.unbindAll()
    }
}
```

**Compose:**
```kotlin
@Composable
fun CameraScreen() {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current

    val cameraProviderFuture = remember {
        ProcessCameraProvider.getInstance(context)
    }

    LaunchedEffect(cameraProviderFuture) {
        val cameraProvider = cameraProviderFuture.await()
        bindCamera(cameraProvider, lifecycleOwner)
    }
}

private fun bindCamera(
    cameraProvider: ProcessCameraProvider,
    lifecycleOwner: LifecycleOwner
) {
    val preview = Preview.Builder().build()
    val cameraSelector = CameraSelector.DEFAULT_BACK_CAMERA

    try {
        cameraProvider.unbindAll()
        cameraProvider.bindToLifecycle(
            lifecycleOwner,
            cameraSelector,
            preview
        )
    } catch (e: Exception) {
        Log.e(TAG, "Camera binding failed", e)
    }
}
```

### 5.3 Lifecycle States & Camera Binding

```
┌─────────────────────────────────────────┐
│         Lifecycle States                 │
├─────────────────────────────────────────┤
│  CREATED                                 │
│    ↓                                     │
│  STARTED  ← Camera opens                │
│    ↓                                     │
│  RESUMED  ← Camera fully active         │
│    ↓                                     │
│  STARTED  ← Camera pauses               │
│    ↓                                     │
│  CREATED  ← Camera closes               │
│    ↓                                     │
│  DESTROYED ← Resources released         │
└─────────────────────────────────────────┘
```

**Camera automatically:**
- Opens when lifecycle reaches `STARTED`
- Closes when lifecycle falls below `STARTED`
- Handles configuration changes (rotation)
- Releases resources on `DESTROYED`

### 5.4 Configuration Changes

**Handling Rotation:**
```kotlin
// Option 1: Let CameraX handle it (recommended)
// No special code needed, preview automatically rotates

// Option 2: Lock orientation
activity.requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_PORTRAIT

// Option 3: Listen to rotation changes
val orientationEventListener = object : OrientationEventListener(context) {
    override fun onOrientationChanged(orientation: Int) {
        val rotation = when (orientation) {
            in 45..134 -> Surface.ROTATION_270
            in 135..224 -> Surface.ROTATION_180
            in 225..314 -> Surface.ROTATION_90
            else -> Surface.ROTATION_0
        }
        imageCapture.targetRotation = rotation
    }
}
orientationEventListener.enable()
```

---

## 6. Use Cases Deep Dive

### 6.1 Use Case Architecture

```kotlin
abstract class UseCase {
    // Common configuration
    abstract val config: UseCaseConfig<*>

    // Lifecycle callbacks
    abstract fun onAttach(camera: Camera)
    abstract fun onDetach(camera: Camera)

    // Surface management
    abstract fun getSurface(): Surface
}
```

### 6.2 Preview Use Case

**Purpose:** Display live camera feed

**Basic Setup:**
```kotlin
val preview = Preview.Builder()
    .setTargetAspectRatio(AspectRatio.RATIO_16_9)
    .setTargetRotation(Surface.ROTATION_0)
    .build()

// Connect to PreviewView
preview.setSurfaceProvider(previewView.surfaceProvider)
```

**Advanced Configuration:**
```kotlin
val preview = Preview.Builder()
    // Resolution strategy
    .setTargetResolution(Size(1920, 1080))
    .setTargetAspectRatio(AspectRatio.RATIO_16_9)

    // Rotation
    .setTargetRotation(windowManager.defaultDisplay.rotation)

    // Preview surface implementation
    .setPreviewStabilizationEnabled(true) // Requires API 33+

    .build()

// Custom surface provider for advanced rendering
preview.setSurfaceProvider { request ->
    val resolution = request.resolution
    val surface = createCustomSurface(resolution)
    request.provideSurface(surface, executor) {
        // Surface released callback
        surface.release()
    }
}
```

### 6.3 ImageCapture Use Case

**Purpose:** Capture still images

**Basic Setup:**
```kotlin
val imageCapture = ImageCapture.Builder()
    .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
    .setTargetAspectRatio(AspectRatio.RATIO_16_9)
    .build()
```

**Capture Modes:**
```kotlin
// CAPTURE_MODE_MINIMIZE_LATENCY
// - Fastest capture
// - May reduce image quality
// - Use for: Quick snapshots, burst mode

val fastCapture = ImageCapture.Builder()
    .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
    .build()

// CAPTURE_MODE_MAXIMIZE_QUALITY
// - Best image quality
// - May have capture delay
// - Use for: High-quality photos, RAW capture

val qualityCapture = ImageCapture.Builder()
    .setCaptureMode(ImageCapture.CAPTURE_MODE_MAXIMIZE_QUALITY)
    .build()

// CAPTURE_MODE_ZERO_SHUTTER_LAG
// - Balanced approach
// - Requires FULL hardware level
// - Use for: Professional camera apps

val zslCapture = ImageCapture.Builder()
    .setCaptureMode(ImageCapture.CAPTURE_MODE_ZERO_SHUTTER_LAG)
    .build()
```

**Flash Modes:**
```kotlin
imageCapture.flashMode = ImageCapture.FLASH_MODE_AUTO  // Auto flash
imageCapture.flashMode = ImageCapture.FLASH_MODE_ON    // Always on
imageCapture.flashMode = ImageCapture.FLASH_MODE_OFF   // Always off
imageCapture.flashMode = ImageCapture.FLASH_MODE_SCREEN // Use screen flash
```

### 6.4 VideoCapture Use Case

**Purpose:** Record video with audio

**Setup (CameraX 1.3+):**
```kotlin
val recorder = Recorder.Builder()
    .setQualitySelector(QualitySelector.from(Quality.HD))
    .build()

val videoCapture = VideoCapture.withOutput(recorder)
```

**Quality Levels:**
```kotlin
// Predefined qualities
Quality.SD       // 480p
Quality.HD       // 720p
Quality.FHD      // 1080p
Quality.UHD      // 2160p (4K)
Quality.HIGHEST  // Best available
Quality.LOWEST   // Smallest file size

// Quality selector with fallback
val qualitySelector = QualitySelector.from(
    Quality.FHD,                          // Preferred
    FallbackStrategy.lowerQualityThan(Quality.FHD)  // Fallback
)
```

### 6.5 ImageAnalysis Use Case

**Purpose:** Process camera frames (ML, QR codes, etc.)

**Setup:**
```kotlin
val imageAnalysis = ImageAnalysis.Builder()
    .setTargetResolution(Size(1280, 720))
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
    .setOutputImageFormat(ImageAnalysis.OUTPUT_IMAGE_FORMAT_YUV_420_888)
    .build()

imageAnalysis.setAnalyzer(cameraExecutor) { imageProxy ->
    processImage(imageProxy)
    imageProxy.close() // Must close to receive next frame
}
```

**Backpressure Strategies:**
```kotlin
// STRATEGY_KEEP_ONLY_LATEST
// - Drops frames if analyzer is slow
// - Analyzer always gets latest frame
// - Use for: ML inference, face detection

// STRATEGY_BLOCK_PRODUCER
// - Blocks camera pipeline if analyzer is slow
// - No frames dropped
// - Use for: Critical frame processing, QR scanning
```

**Image Formats:**
```kotlin
// YUV_420_888 (default)
// - Most efficient for processing
// - Native format from camera
// - Use for: ML Kit, OpenCV

imageAnalysis.setOutputImageFormat(
    ImageAnalysis.OUTPUT_IMAGE_FORMAT_YUV_420_888
)

// RGBA_8888
// - Easy to work with (bitmap-compatible)
// - Conversion overhead
// - Use for: Simple image processing, filters

imageAnalysis.setOutputImageFormat(
    ImageAnalysis.OUTPUT_IMAGE_FORMAT_RGBA_8888
)
```

---

## 7. Camera Configuration

### 7.1 CameraSelector

**Built-in Selectors:**
```kotlin
// Lens facing
CameraSelector.DEFAULT_BACK_CAMERA
CameraSelector.DEFAULT_FRONT_CAMERA

// Usage
val cameraSelector = CameraSelector.DEFAULT_BACK_CAMERA
```

**Custom Selectors:**
```kotlin
val cameraSelector = CameraSelector.Builder()
    .requireLensFacing(CameraSelector.LENS_FACING_BACK)
    .addCameraFilter { cameraInfos ->
        cameraInfos.filter { cameraInfo ->
            // Filter by capabilities
            val capabilities = Camera2CameraInfo.from(cameraInfo)
            capabilities.getCameraCharacteristic(
                CameraCharacteristics.LENS_INFO_AVAILABLE_FOCAL_LENGTHS
            )?.firstOrNull()?.let { focalLength ->
                focalLength > 5.0f // Only cameras with focal length > 5mm
            } ?: false
        }
    }
    .build()
```

**Multiple Camera Selection:**
```kotlin
fun selectWideAngleCamera(context: Context): CameraSelector? {
    val cameraProvider = ProcessCameraProvider.getInstance(context).get()

    return cameraProvider.availableCameraInfos
        .filter { cameraInfo ->
            Camera2CameraInfo
                .from(cameraInfo)
                .getCameraCharacteristic(CameraCharacteristics.LENS_INFO_AVAILABLE_FOCAL_LENGTHS)
                ?.firstOrNull()
                ?.let { it < 3.5f } // Wide angle typically < 3.5mm
                ?: false
        }
        .firstOrNull()
        ?.let { cameraInfo ->
            CameraSelector.Builder()
                .addCameraFilter { it.contains(cameraInfo) }
                .build()
        }
}
```

### 7.2 Resolution & Aspect Ratio

**Target Resolution:**
```kotlin
val preview = Preview.Builder()
    .setTargetResolution(Size(1920, 1080))  // Preferred resolution
    .build()

// CameraX may select different resolution based on:
// - Hardware capabilities
// - Aspect ratio constraints
// - Other bound use cases
```

**Aspect Ratio:**
```kotlin
val preview = Preview.Builder()
    .setTargetAspectRatio(AspectRatio.RATIO_16_9)  // 16:9
    .build()

val preview4x3 = Preview.Builder()
    .setTargetAspectRatio(AspectRatio.RATIO_4_3)   // 4:3
    .build()
```

**Resolution Strategy:**
```kotlin
// High resolution (prioritize resolution over aspect ratio)
val resolutionStrategy = ResolutionStrategy(
    Size(3840, 2160),  // Preferred size
    ResolutionStrategy.FALLBACK_RULE_CLOSEST_HIGHER_THEN_LOWER
)

val imageCapture = ImageCapture.Builder()
    .setResolutionSelector(
        ResolutionSelector.Builder()
            .setResolutionStrategy(resolutionStrategy)
            .build()
    )
    .build()

// Fallback rules:
// FALLBACK_RULE_CLOSEST_HIGHER_THEN_LOWER - Prefer higher res
// FALLBACK_RULE_CLOSEST_LOWER_THEN_HIGHER - Prefer lower res (battery)
// FALLBACK_RULE_CLOSEST_HIGHER - Only higher, fail if unavailable
// FALLBACK_RULE_CLOSEST_LOWER - Only lower
// FALLBACK_RULE_NONE - Exact match or fail
```

### 7.3 Querying Available Resolutions

```kotlin
fun getAvailableResolutions(
    cameraProvider: ProcessCameraProvider,
    cameraSelector: CameraSelector
): List<Size> {
    val cameraInfo = cameraProvider.availableCameraInfos
        .first { cameraInfo ->
            cameraSelector.filter(listOf(cameraInfo)).isNotEmpty()
        }

    val resolutions = mutableListOf<Size>()

    // Query supported resolutions for each use case
    Preview.Builder()
        .build()
        .let { preview ->
            cameraProvider.bindToLifecycle(
                lifecycleOwner,
                cameraSelector,
                preview
            )
            // Resolution available after binding
            val supportedSizes = preview.resolutionInfo?.resolution
            supportedSizes?.let { resolutions.add(it) }
        }

    return resolutions
}
```

---

## 8. Preview Implementation

### 8.1 PreviewView Widget

**XML Layout:**
```xml
<androidx.camera.view.PreviewView
    android:id="@+id/previewView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:scaleType="fillCenter" />
```

**Scale Types:**
```kotlin
previewView.scaleType = PreviewView.ScaleType.FILL_CENTER  // Crop to fill
previewView.scaleType = PreviewView.ScaleType.FIT_CENTER   // Letterbox
previewView.scaleType = PreviewView.ScaleType.FILL_START   // Align top
previewView.scaleType = PreviewView.ScaleType.FILL_END     // Align bottom
previewView.scaleType = PreviewView.ScaleType.FIT_START    // Letterbox top
previewView.scaleType = PreviewView.ScaleType.FIT_END      // Letterbox bottom
```

**Implementation Mode:**
```kotlin
// PERFORMANCE mode (default)
// - Uses SurfaceView (better performance)
// - Preview on separate layer (can't be clipped)
previewView.implementationMode = PreviewView.ImplementationMode.PERFORMANCE

// COMPATIBLE mode
// - Uses TextureView
// - Can be transformed, clipped, animated
// - Slightly lower performance
previewView.implementationMode = PreviewView.ImplementationMode.COMPATIBLE
```

### 8.2 Custom Surface Provider

**Basic Implementation:**
```kotlin
class CustomSurfaceProvider : Preview.SurfaceProvider {

    private var surface: Surface? = null

    override fun onSurfaceRequested(request: SurfaceRequest) {
        val resolution = request.resolution
        val surfaceTexture = SurfaceTexture(0).apply {
            setDefaultBufferSize(resolution.width, resolution.height)
        }

        surface = Surface(surfaceTexture)

        request.provideSurface(
            surface!!,
            CameraXExecutors.mainThreadExecutor()
        ) { result ->
            // Surface no longer needed
            surface?.release()
            surfaceTexture.release()
        }
    }
}

// Usage
preview.setSurfaceProvider(CustomSurfaceProvider())
```

**GLSurfaceView Integration:**
```kotlin
class GLPreviewRenderer : GLSurfaceView.Renderer, Preview.SurfaceProvider {

    private var surfaceTexture: SurfaceTexture? = null
    private val textureId = IntArray(1)

    override fun onSurfaceCreated(gl: GL10?, config: EGLConfig?) {
        GLES20.glGenTextures(1, textureId, 0)
        surfaceTexture = SurfaceTexture(textureId[0])
    }

    override fun onSurfaceRequested(request: SurfaceRequest) {
        val resolution = request.resolution

        surfaceTexture?.apply {
            setDefaultBufferSize(resolution.width, resolution.height)
            setOnFrameAvailableListener {
                // New frame available, request render
                glSurfaceView.requestRender()
            }
        }

        val surface = Surface(surfaceTexture)
        request.provideSurface(surface, executor) {
            surface.release()
        }
    }

    override fun onDrawFrame(gl: GL10?) {
        surfaceTexture?.updateTexImage()
        // Render texture with OpenGL
    }
}
```

### 8.3 Preview Transformations

**Preview Overlay:**
```kotlin
class OverlayView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null
) : View(context, attrs) {

    private val paint = Paint().apply {
        color = Color.RED
        strokeWidth = 5f
        style = Paint.Style.STROKE
    }

    var faceRect: RectF? = null

    override fun onDraw(canvas: Canvas) {
        super.onDraw(canvas)
        faceRect?.let { canvas.drawRect(it, paint) }
    }
}

// Layout
<FrameLayout>
    <androidx.camera.view.PreviewView
        android:id="@+id/previewView" />
    <OverlayView
        android:id="@+id/overlayView" />
</FrameLayout>
```

**Coordinate Transformation:**
```kotlin
fun transformToPreviewCoordinates(
    sourceRect: Rect,
    sourceSize: Size,
    previewView: PreviewView
): RectF {
    // Get preview transformation matrix
    val matrix = Matrix()

    // Source to view transformation
    val source = RectF(0f, 0f, sourceSize.width.toFloat(), sourceSize.height.toFloat())
    val dest = RectF(0f, 0f, previewView.width.toFloat(), previewView.height.toFloat())

    matrix.setRectToRect(source, dest, Matrix.ScaleToFit.FILL)

    // Apply to rect
    val transformedRect = RectF(sourceRect)
    matrix.mapRect(transformedRect)

    return transformedRect
}
```

---

## 9. Image Capture

### 9.1 Taking Photos

**Capture to File:**
```kotlin
val imageCapture = ImageCapture.Builder()
    .setCaptureMode(ImageCapture.CAPTURE_MODE_MAXIMIZE_QUALITY)
    .build()

fun takePicture() {
    val photoFile = File(
        outputDirectory,
        SimpleDateFormat("yyyy-MM-dd-HH-mm-ss-SSS", Locale.US)
            .format(System.currentTimeMillis()) + ".jpg"
    )

    val outputOptions = ImageCapture.OutputFileOptions.Builder(photoFile)
        .setMetadata(ImageCapture.Metadata().apply {
            isReversedHorizontal = false
            location = getLocation() // GPS coordinates
        })
        .build()

    imageCapture.takePicture(
        outputOptions,
        ContextCompat.getMainExecutor(context),
        object : ImageCapture.OnImageSavedCallback {
            override fun onImageSaved(output: ImageCapture.OutputFileResults) {
                val savedUri = output.savedUri ?: Uri.fromFile(photoFile)
                Log.d(TAG, "Photo saved: $savedUri")
            }

            override fun onError(exception: ImageCaptureException) {
                Log.e(TAG, "Photo capture failed", exception)
            }
        }
    )
}
```

**Capture to Memory:**
```kotlin
fun captureToMemory() {
    imageCapture.takePicture(
        ContextCompat.getMainExecutor(context),
        object : ImageCapture.OnImageCapturedCallback() {
            override fun onCaptureSuccess(image: ImageProxy) {
                // Process ImageProxy
                val bitmap = imageProxyToBitmap(image)
                processImage(bitmap)
                image.close() // Must close!
            }

            override fun onError(exception: ImageCaptureException) {
                Log.e(TAG, "Capture failed", exception)
            }
        }
    )
}

fun imageProxyToBitmap(imageProxy: ImageProxy): Bitmap {
    val buffer = imageProxy.planes[0].buffer
    val bytes = ByteArray(buffer.remaining())
    buffer.get(bytes)
    return BitmapFactory.decodeByteArray(bytes, 0, bytes.size)
}
```

**Capture to MediaStore (Android 10+):**
```kotlin
@RequiresApi(Build.VERSION_CODES.Q)
fun captureToMediaStore() {
    val contentValues = ContentValues().apply {
        put(MediaStore.MediaColumns.DISPLAY_NAME, "IMG_${System.currentTimeMillis()}")
        put(MediaStore.MediaColumns.MIME_TYPE, "image/jpeg")
        put(MediaStore.MediaColumns.RELATIVE_PATH, Environment.DIRECTORY_DCIM + "/MyApp")
    }

    val outputOptions = ImageCapture.OutputFileOptions.Builder(
        context.contentResolver,
        MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
        contentValues
    ).build()

    imageCapture.takePicture(
        outputOptions,
        ContextCompat.getMainExecutor(context),
        object : ImageCapture.OnImageSavedCallback {
            override fun onImageSaved(output: ImageCapture.OutputFileResults) {
                val savedUri = output.savedUri
                Log.d(TAG, "Photo saved to MediaStore: $savedUri")

                // Notify media scanner
                context.contentResolver.notifyChange(savedUri!!, null)
            }

            override fun onError(exception: ImageCaptureException) {
                Log.e(TAG, "Save to MediaStore failed", exception)
            }
        }
    )
}
```

### 9.2 Flash Control

```kotlin
// Set flash mode
imageCapture.flashMode = ImageCapture.FLASH_MODE_AUTO
imageCapture.flashMode = ImageCapture.FLASH_MODE_ON
imageCapture.flashMode = ImageCapture.FLASH_MODE_OFF
imageCapture.flashMode = ImageCapture.FLASH_MODE_SCREEN

// Check flash availability
val cameraInfo = camera.cameraInfo
if (cameraInfo.hasFlashUnit()) {
    // Flash available
    imageCapture.flashMode = ImageCapture.FLASH_MODE_ON
} else {
    // No flash unit
    imageCapture.flashMode = ImageCapture.FLASH_MODE_OFF
}

// Torch mode (continuous light)
camera.cameraControl.enableTorch(true)  // On
camera.cameraControl.enableTorch(false) // Off

// Check torch state
cameraInfo.torchState.observe(lifecycleOwner) { torchState ->
    when (torchState) {
        TorchState.ON -> Log.d(TAG, "Torch is ON")
        TorchState.OFF -> Log.d(TAG, "Torch is OFF")
    }
}
```

### 9.3 Image Quality Settings

**JPEG Quality:**
```kotlin
val imageCapture = ImageCapture.Builder()
    .setCaptureMode(ImageCapture.CAPTURE_MODE_MAXIMIZE_QUALITY)
    .setJpegQuality(95) // 0-100, default 95
    .build()
```

**RAW Capture (FULL hardware level required):**
```kotlin
val imageCapture = ImageCapture.Builder()
    .setCaptureMode(ImageCapture.CAPTURE_MODE_MAXIMIZE_QUALITY)
    .setBufferFormat(ImageFormat.RAW_SENSOR)
    .build()

// Check RAW support
val cameraInfo = camera.cameraInfo
val camera2Info = Camera2CameraInfo.from(cameraInfo)
val capabilities = camera2Info.getCameraCharacteristic(
    CameraCharacteristics.REQUEST_AVAILABLE_CAPABILITIES
)
val supportsRaw = capabilities?.contains(
    CameraCharacteristics.REQUEST_AVAILABLE_CAPABILITIES_RAW
) ?: false
```

---

## 10. Video Recording

### 10.1 Recorder Setup (CameraX 1.1+)

**Basic Configuration:**
```kotlin
val recorder = Recorder.Builder()
    .setQualitySelector(QualitySelector.from(Quality.HD))
    .build()

val videoCapture = VideoCapture.withOutput(recorder)

// Bind to lifecycle
cameraProvider.bindToLifecycle(
    lifecycleOwner,
    cameraSelector,
    preview,
    videoCapture
)
```

**Advanced Recorder:**
```kotlin
val recorder = Recorder.Builder()
    .setQualitySelector(
        QualitySelector.from(
            Quality.FHD,
            FallbackStrategy.lowerQualityOrHigherThan(Quality.HD)
        )
    )
    .setExecutor(cameraExecutor)
    .build()
```

### 10.2 Recording Video

**Record to File:**
```kotlin
private var activeRecording: Recording? = null

fun startRecording() {
    val videoFile = File(
        outputDirectory,
        "VID_${System.currentTimeMillis()}.mp4"
    )

    val outputOptions = FileOutputOptions.Builder(videoFile)
        .build()

    activeRecording = videoCapture.output
        .prepareRecording(context, outputOptions)
        .withAudioEnabled()  // Enable audio
        .start(ContextCompat.getMainExecutor(context)) { event ->
            when (event) {
                is VideoRecordEvent.Start -> {
                    Log.d(TAG, "Recording started")
                }
                is VideoRecordEvent.Finalize -> {
                    if (!event.hasError()) {
                        val savedUri = event.outputResults.outputUri
                        Log.d(TAG, "Video saved: $savedUri")
                    } else {
                        Log.e(TAG, "Recording error: ${event.error}")
                    }
                }
                is VideoRecordEvent.Status -> {
                    // Recording progress
                    val stats = event.recordingStats
                    Log.d(TAG, "Duration: ${stats.recordedDurationNanos / 1_000_000_000}s")
                }
                is VideoRecordEvent.Pause -> {
                    Log.d(TAG, "Recording paused")
                }
                is VideoRecordEvent.Resume -> {
                    Log.d(TAG, "Recording resumed")
                }
            }
        }
}

fun stopRecording() {
    activeRecording?.stop()
    activeRecording = null
}

fun pauseRecording() {
    activeRecording?.pause()
}

fun resumeRecording() {
    activeRecording?.resume()
}
```

**Record to MediaStore:**
```kotlin
@RequiresApi(Build.VERSION_CODES.Q)
fun recordToMediaStore() {
    val contentValues = ContentValues().apply {
        put(MediaStore.Video.Media.DISPLAY_NAME, "VID_${System.currentTimeMillis()}")
        put(MediaStore.Video.Media.MIME_TYPE, "video/mp4")
        put(MediaStore.Video.Media.RELATIVE_PATH, Environment.DIRECTORY_MOVIES + "/MyApp")
    }

    val mediaStoreOutput = MediaStoreOutputOptions.Builder(
        context.contentResolver,
        MediaStore.Video.Media.EXTERNAL_CONTENT_URI
    )
        .setContentValues(contentValues)
        .build()

    activeRecording = videoCapture.output
        .prepareRecording(context, mediaStoreOutput)
        .withAudioEnabled()
        .start(ContextCompat.getMainExecutor(context)) { event ->
            // Handle events
        }
}
```

### 10.3 Video Quality Configuration

**Quality Selector:**
```kotlin
// Single quality
val qualitySelector = QualitySelector.from(Quality.FHD)

// Multiple qualities with priority
val qualitySelector = QualitySelector.fromOrderedList(
    listOf(Quality.UHD, Quality.FHD, Quality.HD),
    FallbackStrategy.lowerQualityOrHigherThan(Quality.HD)
)

// Dynamic quality based on camera
fun getBestQuality(cameraInfo: CameraInfo): QualitySelector {
    val supportedQualities = QualitySelector.getSupportedQualities(cameraInfo)

    return if (supportedQualities.contains(Quality.UHD)) {
        QualitySelector.from(Quality.UHD)
    } else {
        QualitySelector.from(Quality.HIGHEST)
    }
}
```

**Video Configuration:**
```kotlin
val recorder = Recorder.Builder()
    .setQualitySelector(QualitySelector.from(Quality.FHD))
    .setTargetVideoEncodingBitRate(8_000_000) // 8 Mbps
    .build()

// Query actual video configuration
val videoCapabilities = Recorder.getVideoCapabilities(cameraInfo)
val profiles = videoCapabilities.getSupportedQualities(dynamicRange)
profiles.forEach { quality ->
    val profile = videoCapabilities.getProfiles(quality, dynamicRange)
    Log.d(TAG, "Quality: $quality, Profile: $profile")
}
```

### 10.4 Audio Configuration

**Audio Permissions:**
```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

**Audio Settings:**
```kotlin
// Enable audio
activeRecording = videoCapture.output
    .prepareRecording(context, outputOptions)
    .withAudioEnabled()
    .start(executor, eventListener)

// Disable audio (video only)
activeRecording = videoCapture.output
    .prepareRecording(context, outputOptions)
    .start(executor, eventListener)

// Audio configuration
val audioConfig = AudioConfig.create(
    sampleRate = 48000,
    channelCount = 2,
    bitRate = 128000
)
```

### 10.5 Recording Limits

**Max Duration:**
```kotlin
val outputOptions = FileOutputOptions.Builder(videoFile)
    .setDurationLimitMillis(60_000) // 60 seconds max
    .build()
```

**Max File Size:**
```kotlin
val outputOptions = FileOutputOptions.Builder(videoFile)
    .setFileSizeLimit(100 * 1024 * 1024) // 100 MB max
    .build()
```

**Monitoring Recording Stats:**
```kotlin
.start(executor) { event ->
    if (event is VideoRecordEvent.Status) {
        val stats = event.recordingStats

        val durationSec = stats.recordedDurationNanos / 1_000_000_000
        val fileSizeBytes = stats.numBytesRecorded
        val audioStats = stats.audioStats

        Log.d(TAG, "Duration: ${durationSec}s, Size: ${fileSizeBytes} bytes")

        audioStats?.let {
            Log.d(TAG, "Audio errors: ${it.errorCode}")
        }
    }
}
```

---

## 11. Image Analysis

### 11.1 Basic Analyzer

**Simple Implementation:**
```kotlin
class LuminosityAnalyzer : ImageAnalysis.Analyzer {

    override fun analyze(image: ImageProxy) {
        val buffer = image.planes[0].buffer
        val data = buffer.toByteArray()

        val pixels = data.map { it.toInt() and 0xFF }
        val avgLuminosity = pixels.average()

        Log.d(TAG, "Average luminosity: $avgLuminosity")

        image.close() // Must close!
    }

    private fun ByteBuffer.toByteArray(): ByteArray {
        rewind()
        val data = ByteArray(remaining())
        get(data)
        return data
    }
}

// Usage
val imageAnalysis = ImageAnalysis.Builder()
    .setTargetResolution(Size(1280, 720))
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
    .build()
    .also {
        it.setAnalyzer(cameraExecutor, LuminosityAnalyzer())
    }
```

### 11.2 ML Kit Integration

**Barcode Scanning:**
```kotlin
class BarcodeAnalyzer(
    private val onBarcodeDetected: (List<Barcode>) -> Unit
) : ImageAnalysis.Analyzer {

    private val scanner = BarcodeScanning.getClient(
        BarcodeScannerOptions.Builder()
            .setBarcodeFormats(Barcode.FORMAT_QR_CODE)
            .build()
    )

    @androidx.camera.core.ExperimentalGetImage
    override fun analyze(imageProxy: ImageProxy) {
        val mediaImage = imageProxy.image
        if (mediaImage != null) {
            val image = InputImage.fromMediaImage(
                mediaImage,
                imageProxy.imageInfo.rotationDegrees
            )

            scanner.process(image)
                .addOnSuccessListener { barcodes ->
                    onBarcodeDetected(barcodes)
                }
                .addOnFailureListener { e ->
                    Log.e(TAG, "Barcode detection failed", e)
                }
                .addOnCompleteListener {
                    imageProxy.close()
                }
        } else {
            imageProxy.close()
        }
    }
}
```

**Face Detection:**
```kotlin
class FaceAnalyzer(
    private val onFaceDetected: (List<Face>) -> Unit
) : ImageAnalysis.Analyzer {

    private val detector = FaceDetection.getClient(
        FaceDetectorOptions.Builder()
            .setPerformanceMode(FaceDetectorOptions.PERFORMANCE_MODE_FAST)
            .setLandmarkMode(FaceDetectorOptions.LANDMARK_MODE_ALL)
            .setClassificationMode(FaceDetectorOptions.CLASSIFICATION_MODE_ALL)
            .build()
    )

    @androidx.camera.core.ExperimentalGetImage
    override fun analyze(imageProxy: ImageProxy) {
        val mediaImage = imageProxy.image ?: return imageProxy.close()

        val image = InputImage.fromMediaImage(
            mediaImage,
            imageProxy.imageInfo.rotationDegrees
        )

        detector.process(image)
            .addOnSuccessListener { faces ->
                faces.forEach { face ->
                    val bounds = face.boundingBox
                    val smileProb = face.smilingProbability
                    val leftEyeOpen = face.leftEyeOpenProbability

                    Log.d(TAG, "Face detected: smile=$smileProb")
                }
                onFaceDetected(faces)
            }
            .addOnCompleteListener {
                imageProxy.close()
            }
    }
}
```

### 11.3 YUV to RGB Conversion

**RenderScript (deprecated but efficient):**
```kotlin
class YuvToRgbConverter(context: Context) {

    private val rs = RenderScript.create(context)
    private val scriptYuvToRgb = ScriptIntrinsicYuvToRGB.create(
        rs,
        Element.U8_4(rs)
    )

    fun yuvToRgb(image: ImageProxy, output: Bitmap) {
        val yuvBuffer = imageToByteBuffer(image)

        val inputAllocation = Allocation.createFromBitmap(
            rs,
            output,
            Allocation.MipmapControl.MIPMAP_NONE,
            Allocation.USAGE_SCRIPT
        )

        val outputAllocation = Allocation.createTyped(
            rs,
            inputAllocation.type
        )

        scriptYuvToRgb.setInput(inputAllocation)
        scriptYuvToRgb.forEach(outputAllocation)
        outputAllocation.copyTo(output)
    }

    private fun imageToByteBuffer(image: ImageProxy): ByteBuffer {
        val ySize = image.width * image.height
        val uvSize = ySize / 2

        val nv21 = ByteBuffer.allocateDirect(ySize + uvSize)

        val yBuffer = image.planes[0].buffer
        val uBuffer = image.planes[1].buffer
        val vBuffer = image.planes[2].buffer

        nv21.put(yBuffer)
        nv21.put(vBuffer)
        nv21.put(uBuffer)

        return nv21
    }
}
```

**Manual Conversion:**
```kotlin
fun yuvToRgbManual(image: ImageProxy): Bitmap {
    val yBuffer = image.planes[0].buffer
    val uBuffer = image.planes[1].buffer
    val vBuffer = image.planes[2].buffer

    val ySize = yBuffer.remaining()
    val uSize = uBuffer.remaining()
    val vSize = vBuffer.remaining()

    val nv21 = ByteArray(ySize + uSize + vSize)

    yBuffer.get(nv21, 0, ySize)
    vBuffer.get(nv21, ySize, vSize)
    uBuffer.get(nv21, ySize + vSize, uSize)

    val yuvImage = YuvImage(nv21, ImageFormat.NV21, image.width, image.height, null)
    val out = ByteArrayOutputStream()
    yuvImage.compressToJpeg(Rect(0, 0, image.width, image.height), 100, out)

    val imageBytes = out.toByteArray()
    return BitmapFactory.decodeByteArray(imageBytes, 0, imageBytes.size)
}
```

---

## 12. Camera Controls

### 12.1 Zoom Control

**Linear Zoom:**
```kotlin
val cameraControl = camera.cameraControl
val cameraInfo = camera.cameraInfo

// Set zoom ratio
cameraControl.setLinearZoom(0.5f) // 0.0 to 1.0

// Set exact zoom ratio
cameraControl.setZoomRatio(2.0f) // 2x zoom

// Get zoom state
cameraInfo.zoomState.observe(lifecycleOwner) { zoomState ->
    val currentZoom = zoomState.zoomRatio
    val minZoom = zoomState.minZoomRatio
    val maxZoom = zoomState.maxZoomRatio
    val linearZoom = zoomState.linearZoom

    Log.d(TAG, "Zoom: $currentZoom (min: $minZoom, max: $maxZoom)")
}
```

**Pinch to Zoom:**
```kotlin
class PinchToZoomGestureListener(
    private val cameraControl: CameraControl
) : ScaleGestureDetector.SimpleOnScaleGestureListener() {

    private var currentZoom = 1.0f

    override fun onScale(detector: ScaleGestureDetector): Boolean {
        val scaleFactor = detector.scaleFactor
        currentZoom *= scaleFactor
        currentZoom = currentZoom.coerceIn(1.0f, 10.0f) // Min/max zoom

        cameraControl.setZoomRatio(currentZoom)
        return true
    }
}

// Usage
val scaleGestureDetector = ScaleGestureDetector(
    context,
    PinchToZoomGestureListener(camera.cameraControl)
)

previewView.setOnTouchListener { _, event ->
    scaleGestureDetector.onTouchEvent(event)
    true
}
```

### 12.2 Focus & Metering

**Tap to Focus:**
```kotlin
fun setupTapToFocus(previewView: PreviewView, camera: Camera) {
    previewView.setOnTouchListener { view, event ->
        if (event.action != MotionEvent.ACTION_UP) {
            return@setOnTouchListener false
        }

        val factory = previewView.meteringPointFactory
        val point = factory.createPoint(event.x, event.y)

        val action = FocusMeteringAction.Builder(point)
            .setAutoCancelDuration(3, TimeUnit.SECONDS)
            .build()

        camera.cameraControl.startFocusAndMetering(action)

        // Show focus indicator
        showFocusIndicator(event.x, event.y)

        true
    }
}

fun showFocusIndicator(x: Float, y: Float) {
    // Animate focus indicator at (x, y)
    val indicator = findViewById<View>(R.id.focusIndicator)
    indicator.apply {
        translationX = x - width / 2
        translationY = y - height / 2
        visibility = View.VISIBLE

        animate()
            .alpha(1f)
            .setDuration(200)
            .withEndAction {
                animate()
                    .alpha(0f)
                    .setStartDelay(1000)
                    .setDuration(500)
                    .withEndAction { visibility = View.GONE }
            }
    }
}
```

**Auto Focus:**
```kotlin
// Continuous autofocus (default for Preview)
val preview = Preview.Builder()
    .build()

// Lock autofocus
camera.cameraControl.cancelFocusAndMetering()

// Custom autofocus regions
val point1 = factory.createPoint(x1, y1, 0.1f) // size 0.1
val point2 = factory.createPoint(x2, y2, 0.15f)

val action = FocusMeteringAction.Builder(
    point1,
    FocusMeteringAction.FLAG_AF or FocusMeteringAction.FLAG_AE
)
    .addPoint(point2, FocusMeteringAction.FLAG_AE)
    .build()

camera.cameraControl.startFocusAndMetering(action)
    .addListener({
        // Focus completed
    }, executor)
```

**Metering Modes:**
```kotlin
// AF - Auto Focus
// AE - Auto Exposure
// AWB - Auto White Balance

val action = FocusMeteringAction.Builder(point)
    .setAutoCancelDuration(5, TimeUnit.SECONDS)
    .build()

// Only autofocus
val afAction = FocusMeteringAction.Builder(
    point,
    FocusMeteringAction.FLAG_AF
).build()

// Only auto exposure
val aeAction = FocusMeteringAction.Builder(
    point,
    FocusMeteringAction.FLAG_AE
).build()

// All modes
val allAction = FocusMeteringAction.Builder(
    point,
    FocusMeteringAction.FLAG_AF or
    FocusMeteringAction.FLAG_AE or
    FocusMeteringAction.FLAG_AWB
).build()
```

### 12.3 Exposure Control

**Exposure Compensation:**
```kotlin
val cameraInfo = camera.cameraInfo
val cameraControl = camera.cameraControl

// Get exposure compensation range
val exposureState = cameraInfo.exposureState
val minExposure = exposureState.exposureCompensationRange.lower
val maxExposure = exposureState.exposureCompensationRange.upper
val exposureStep = exposureState.exposureCompensationStep

Log.d(TAG, "Exposure range: $minExposure to $maxExposure")
Log.d(TAG, "Exposure step: ${exposureStep.numerator}/${exposureStep.denominator} EV")

// Set exposure compensation
cameraControl.setExposureCompensationIndex(2) // +2 EV

// Observe exposure state
cameraInfo.exposureState.observe(lifecycleOwner) { state ->
    val currentExposure = state.exposureCompensationIndex
    val isSupported = state.isExposureCompensationSupported

    Log.d(TAG, "Current exposure: $currentExposure EV")
}
```

**Exposure Slider UI:**
```kotlin
class ExposureControlView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null
) : LinearLayout(context, attrs) {

    private val seekBar: SeekBar
    private var camera: Camera? = null

    init {
        inflate(context, R.layout.exposure_control, this)
        seekBar = findViewById(R.id.exposureSeekBar)

        seekBar.setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
            override fun onProgressChanged(seekBar: SeekBar, progress: Int, fromUser: Boolean) {
                if (fromUser) {
                    val exposureState = camera?.cameraInfo?.exposureState
                    val min = exposureState?.exposureCompensationRange?.lower ?: 0
                    val max = exposureState?.exposureCompensationRange?.upper ?: 0

                    val exposureIndex = min + (progress * (max - min) / 100)
                    camera?.cameraControl?.setExposureCompensationIndex(exposureIndex)
                }
            }

            override fun onStartTrackingTouch(seekBar: SeekBar) {}
            override fun onStopTrackingTouch(seekBar: SeekBar) {}
        })
    }

    fun bindCamera(camera: Camera) {
        this.camera = camera

        val exposureState = camera.cameraInfo.exposureState
        if (exposureState.isExposureCompensationSupported) {
            seekBar.max = 100
            seekBar.progress = 50 // Middle (0 EV)
        } else {
            isEnabled = false
        }
    }
}
```

### 12.4 Torch (Flashlight)

```kotlin
val cameraInfo = camera.cameraInfo
val cameraControl = camera.cameraControl

// Check torch availability
if (cameraInfo.hasFlashUnit()) {
    // Enable torch
    cameraControl.enableTorch(true)

    // Disable torch
    cameraControl.enableTorch(false)

    // Observe torch state
    cameraInfo.torchState.observe(lifecycleOwner) { state ->
        when (state) {
            TorchState.ON -> {
                Log.d(TAG, "Torch ON")
                torchButton.setImageResource(R.drawable.ic_flash_on)
            }
            TorchState.OFF -> {
                Log.d(TAG, "Torch OFF")
                torchButton.setImageResource(R.drawable.ic_flash_off)
            }
        }
    }
} else {
    // No flash unit
    torchButton.isEnabled = false
}
```

---

## 13. Compose Integration

### 13.1 CameraPreview Composable

**Basic Implementation:**
```kotlin
@Composable
fun CameraPreview(
    modifier: Modifier = Modifier,
    scaleType: PreviewView.ScaleType = PreviewView.ScaleType.FILL_CENTER,
    cameraSelector: CameraSelector = CameraSelector.DEFAULT_BACK_CAMERA
) {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current

    val preview = remember { Preview.Builder().build() }
    val previewView = remember { PreviewView(context) }

    LaunchedEffect(cameraSelector) {
        val cameraProvider = ProcessCameraProvider.getInstance(context).await()

        cameraProvider.unbindAll()
        cameraProvider.bindToLifecycle(
            lifecycleOwner,
            cameraSelector,
            preview
        )

        preview.setSurfaceProvider(previewView.surfaceProvider)
    }

    AndroidView(
        factory = { previewView },
        modifier = modifier
    ) { view ->
        view.scaleType = scaleType
    }
}
```

**With Camera Control:**
```kotlin
@Composable
fun CameraScreen() {
    var camera by remember { mutableStateOf<Camera?>(null) }
    var lensFacing by remember { mutableStateOf(CameraSelector.LENS_FACING_BACK) }

    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current

    Box(modifier = Modifier.fillMaxSize()) {
        AndroidView(
            factory = { ctx ->
                PreviewView(ctx).also { previewView ->
                    val cameraProviderFuture = ProcessCameraProvider.getInstance(ctx)
                    cameraProviderFuture.addListener({
                        val cameraProvider = cameraProviderFuture.get()

                        val preview = Preview.Builder().build().also {
                            it.setSurfaceProvider(previewView.surfaceProvider)
                        }

                        val cameraSelector = CameraSelector.Builder()
                            .requireLensFacing(lensFacing)
                            .build()

                        try {
                            cameraProvider.unbindAll()
                            camera = cameraProvider.bindToLifecycle(
                                lifecycleOwner,
                                cameraSelector,
                                preview
                            )
                        } catch (e: Exception) {
                            Log.e("CameraX", "Binding failed", e)
                        }
                    }, ContextCompat.getMainExecutor(ctx))
                }
            },
            modifier = Modifier.fillMaxSize()
        )

        // Flip camera button
        IconButton(
            onClick = {
                lensFacing = if (lensFacing == CameraSelector.LENS_FACING_BACK) {
                    CameraSelector.LENS_FACING_FRONT
                } else {
                    CameraSelector.LENS_FACING_BACK
                }
            },
            modifier = Modifier
                .align(Alignment.TopEnd)
                .padding(16.dp)
        ) {
            Icon(
                imageVector = Icons.Default.FlipCameraAndroid,
                contentDescription = "Flip Camera"
            )
        }
    }

    // Rebind camera when lens facing changes
    LaunchedEffect(lensFacing) {
        val cameraProvider = ProcessCameraProvider.getInstance(context).await()
        val cameraSelector = CameraSelector.Builder()
            .requireLensFacing(lensFacing)
            .build()

        val preview = Preview.Builder().build()

        cameraProvider.unbindAll()
        camera = cameraProvider.bindToLifecycle(
            lifecycleOwner,
            cameraSelector,
            preview
        )
    }
}
```

### 13.2 Camera State Management

**State Holder:**
```kotlin
@Stable
class CameraState(
    private val context: Context,
    private val lifecycleOwner: LifecycleOwner
) {
    var camera by mutableStateOf<Camera?>(null)
        private set

    var lensFacing by mutableStateOf(CameraSelector.LENS_FACING_BACK)
    var isRecording by mutableStateOf(false)
    var zoomRatio by mutableStateOf(1.0f)

    private var cameraProvider: ProcessCameraProvider? = null
    private var activeRecording: Recording? = null

    suspend fun initialize() {
        cameraProvider = ProcessCameraProvider.getInstance(context).await()
        bindCamera()
    }

    fun bindCamera() {
        val provider = cameraProvider ?: return

        val preview = Preview.Builder().build()
        val imageCapture = ImageCapture.Builder().build()
        val cameraSelector = CameraSelector.Builder()
            .requireLensFacing(lensFacing)
            .build()

        try {
            provider.unbindAll()
            camera = provider.bindToLifecycle(
                lifecycleOwner,
                cameraSelector,
                preview,
                imageCapture
            )
        } catch (e: Exception) {
            Log.e("CameraState", "Binding failed", e)
        }
    }

    fun flipCamera() {
        lensFacing = if (lensFacing == CameraSelector.LENS_FACING_BACK) {
            CameraSelector.LENS_FACING_FRONT
        } else {
            CameraSelector.LENS_FACING_BACK
        }
        bindCamera()
    }

    fun setZoom(ratio: Float) {
        camera?.cameraControl?.setZoomRatio(ratio)
        zoomRatio = ratio
    }

    fun takePicture(outputFile: File, callback: (Uri) -> Unit) {
        val imageCapture = /* get from bound use cases */ return
        // Implementation
    }
}

@Composable
fun rememberCameraState(): CameraState {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current

    return remember {
        CameraState(context, lifecycleOwner)
    }.also { state ->
        LaunchedEffect(Unit) {
            state.initialize()
        }
    }
}
```

**Usage:**
```kotlin
@Composable
fun CameraApp() {
    val cameraState = rememberCameraState()

    Scaffold(
        bottomBar = {
            CameraControls(
                onFlip = { cameraState.flipCamera() },
                onCapture = { /* ... */ }
            )
        }
    ) {
        CameraPreview(cameraState)
    }
}
```

---

## 14. Error Handling

### 14.1 Common Exceptions

**CameraAccessException:**
```kotlin
try {
    cameraProvider.bindToLifecycle(lifecycleOwner, cameraSelector, preview)
} catch (e: CameraAccessException) {
    when (e.reason) {
        CameraAccessException.CAMERA_IN_USE -> {
            // Another app is using the camera
            showError("Camera is in use by another application")
        }
        CameraAccessException.MAX_CAMERAS_IN_USE -> {
            // Too many cameras open
            showError("Too many cameras in use")
        }
        CameraAccessException.CAMERA_DISABLED -> {
            // Camera disabled by device policy
            showError("Camera disabled")
        }
        CameraAccessException.CAMERA_DISCONNECTED -> {
            // Camera disconnected
            showError("Camera disconnected")
        }
        CameraAccessException.CAMERA_ERROR -> {
            // Fatal camera error
            showError("Camera error")
        }
    }
}
```

**IllegalArgumentException:**
```kotlin
try {
    cameraProvider.bindToLifecycle(lifecycleOwner, cameraSelector, preview)
} catch (e: IllegalArgumentException) {
    // Invalid configuration (e.g., incompatible use cases)
    Log.e(TAG, "Invalid camera configuration", e)
}
```

**ImageCaptureException:**
```kotlin
imageCapture.takePicture(outputOptions, executor, object : OnImageSavedCallback {
    override fun onImageSaved(output: OutputFileResults) {
        // Success
    }

    override fun onError(exception: ImageCaptureException) {
        when (exception.imageCaptureError) {
            ImageCapture.ERROR_UNKNOWN -> {
                // Unknown error
            }
            ImageCapture.ERROR_FILE_IO -> {
                // File I/O error
                showError("Failed to save image")
            }
            ImageCapture.ERROR_CAPTURE_FAILED -> {
                // Capture failed
                showError("Capture failed")
            }
            ImageCapture.ERROR_CAMERA_CLOSED -> {
                // Camera closed during capture
                showError("Camera closed")
            }
            ImageCapture.ERROR_INVALID_CAMERA -> {
                // Invalid camera
                showError("Invalid camera")
            }
        }
    }
})
```

### 14.2 Recovery Strategies

**Retry Logic:**
```kotlin
class CameraManager(private val context: Context) {

    private var retryCount = 0
    private val maxRetries = 3

    suspend fun initializeCamera(): Result<ProcessCameraProvider> {
        return try {
            val provider = ProcessCameraProvider.getInstance(context).await()
            retryCount = 0
            Result.success(provider)
        } catch (e: Exception) {
            if (retryCount < maxRetries) {
                retryCount++
                delay(1000L * retryCount) // Exponential backoff
                initializeCamera()
            } else {
                Result.failure(e)
            }
        }
    }
}
```

**Camera State Monitoring:**
```kotlin
class CameraHealthMonitor(private val camera: Camera) {

    init {
        camera.cameraInfo.cameraState.observe(lifecycleOwner) { cameraState ->
            when (cameraState.type) {
                CameraState.Type.CLOSED -> {
                    Log.d(TAG, "Camera closed")
                }
                CameraState.Type.OPENING -> {
                    Log.d(TAG, "Camera opening")
                }
                CameraState.Type.OPEN -> {
                    Log.d(TAG, "Camera open")
                }
                CameraState.Type.CLOSING -> {
                    Log.d(TAG, "Camera closing")
                }
                CameraState.Type.PENDING_OPEN -> {
                    Log.d(TAG, "Camera pending open")
                }
            }

            cameraState.error?.let { error ->
                when (error.code) {
                    CameraState.ERROR_STREAM_CONFIG -> {
                        // Stream configuration failed
                        handleStreamConfigError()
                    }
                    CameraState.ERROR_CAMERA_IN_USE -> {
                        // Camera in use
                        handleCameraInUse()
                    }
                    CameraState.ERROR_MAX_CAMERAS_IN_USE -> {
                        // Too many cameras
                        handleMaxCameras()
                    }
                    CameraState.ERROR_OTHER_RECOVERABLE_ERROR -> {
                        // Recoverable error
                        retryCamera()
                    }
                    CameraState.ERROR_CAMERA_DISABLED -> {
                        // Camera disabled
                        showCameraDisabled()
                    }
                    CameraState.ERROR_CAMERA_FATAL_ERROR -> {
                        // Fatal error
                        showFatalError()
                    }
                    CameraState.ERROR_DO_NOT_DISTURB_MODE_ENABLED -> {
                        // DND mode
                        showDndError()
                    }
                }
            }
        }
    }
}
```

---

## 15. Threading Model

### 15.1 Executors

**Main Thread Executor:**
```kotlin
val mainExecutor = ContextCompat.getMainExecutor(context)

// Use for UI updates
imageCapture.takePicture(outputOptions, mainExecutor, callback)
```

**Background Executor:**
```kotlin
// Single thread executor
val cameraExecutor = Executors.newSingleThreadExecutor()

// Fixed thread pool
val analysisExecutor = Executors.newFixedThreadPool(4)

// Usage
imageAnalysis.setAnalyzer(cameraExecutor, analyzer)

// Cleanup
override fun onDestroy() {
    super.onDestroy()
    cameraExecutor.shutdown()
    analysisExecutor.shutdown()
}
```

**Coroutine Dispatcher:**
```kotlin
val cameraScope = CoroutineScope(Dispatchers.Default)

suspend fun captureImage() {
    withContext(Dispatchers.IO) {
        // Camera operations
    }
}
```

### 15.2 Thread Safety

**Synchronized Access:**
```kotlin
class ThreadSafeCameraController {
    private val lock = Any()
    private var camera: Camera? = null

    fun setCamera(newCamera: Camera) {
        synchronized(lock) {
            camera = newCamera
        }
    }

    fun getCamera(): Camera? {
        return synchronized(lock) {
            camera
        }
    }
}
```

**Atomic Operations:**
```kotlin
class AtomicCameraState {
    private val isRecording = AtomicBoolean(false)

    fun startRecording(): Boolean {
        return isRecording.compareAndSet(false, true)
    }

    fun stopRecording(): Boolean {
        return isRecording.compareAndSet(true, false)
    }
}
```

---

## 16. Camera2 Interop

### 16.1 Accessing Camera2 APIs

**Get Camera2 Info:**
```kotlin
val camera2Info = Camera2CameraInfo.from(camera.cameraInfo)

// Access Camera2 characteristics
val characteristics = camera2Info.getCameraCharacteristic(
    CameraCharacteristics.LENS_INFO_AVAILABLE_FOCAL_LENGTHS
)

// Get camera ID
val cameraId = camera2Info.cameraId

// Access capture request
val camera2Control = Camera2CameraControl.from(camera.cameraControl)
```

**Modify Capture Request:**
```kotlin
val camera2Control = Camera2CameraControl.from(camera.cameraControl)

// Create Camera2 interop options
val captureRequestOptions = CaptureRequestOptions.Builder()
    .setCaptureRequestOption(
        CaptureRequest.CONTROL_AE_MODE,
        CameraMetadata.CONTROL_AE_MODE_ON
    )
    .setCaptureRequestOption(
        CaptureRequest.CONTROL_AWB_MODE,
        CameraMetadata.CONTROL_AWB_MODE_AUTO
    )
    .build()

// Apply options
camera2Control.captureRequestOptions = captureRequestOptions
```

**Query Hardware Level:**
```kotlin
fun getCameraHardwareLevel(cameraInfo: CameraInfo): String {
    val camera2Info = Camera2CameraInfo.from(cameraInfo)
    val hardwareLevel = camera2Info.getCameraCharacteristic(
        CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL
    )

    return when (hardwareLevel) {
        CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL_LEGACY -> "LEGACY"
        CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL_LIMITED -> "LIMITED"
        CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL_FULL -> "FULL"
        CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL_3 -> "LEVEL_3"
        else -> "UNKNOWN"
    }
}
```

### 16.2 Advanced Camera2 Features

**Manual Focus Distance:**
```kotlin
fun setManualFocus(camera: Camera, focusDistance: Float) {
    val camera2Control = Camera2CameraControl.from(camera.cameraControl)

    val captureRequestOptions = CaptureRequestOptions.Builder()
        .setCaptureRequestOption(
            CaptureRequest.CONTROL_AF_MODE,
            CaptureRequest.CONTROL_AF_MODE_OFF
        )
        .setCaptureRequestOption(
            CaptureRequest.LENS_FOCUS_DISTANCE,
            focusDistance
        )
        .build()

    camera2Control.captureRequestOptions = captureRequestOptions
}
```

**ISO & Shutter Speed:**
```kotlin
fun setManualExposure(
    camera: Camera,
    iso: Int,
    shutterSpeedNanos: Long
) {
    val camera2Control = Camera2CameraControl.from(camera.cameraControl)

    val captureRequestOptions = CaptureRequestOptions.Builder()
        .setCaptureRequestOption(
            CaptureRequest.CONTROL_AE_MODE,
            CaptureRequest.CONTROL_AE_MODE_OFF
        )
        .setCaptureRequestOption(
            CaptureRequest.SENSOR_SENSITIVITY,
            iso
        )
        .setCaptureRequestOption(
            CaptureRequest.SENSOR_EXPOSURE_TIME,
            shutterSpeedNanos
        )
        .build()

    camera2Control.captureRequestOptions = captureRequestOptions
}
```

---

## 17. Extensions API

### 17.1 Available Extensions

**Extension Modes:**
- `BOKEH` - Portrait mode with background blur
- `HDR` - High dynamic range
- `NIGHT` - Night mode
- `FACE_RETOUCH` - Beauty mode
- `AUTO` - Automatic enhancement

### 17.2 Using Extensions

**Check Extension Availability:**
```kotlin
suspend fun checkExtensions(context: Context): Map<Int, Boolean> {
    val cameraProvider = ProcessCameraProvider.getInstance(context).await()
    val extensionsManager = ExtensionsManager.getInstanceAsync(
        context,
        cameraProvider
    ).await()

    val cameraSelector = CameraSelector.DEFAULT_BACK_CAMERA

    return mapOf(
        ExtensionMode.BOKEH to extensionsManager.isExtensionAvailable(
            cameraSelector,
            ExtensionMode.BOKEH
        ),
        ExtensionMode.HDR to extensionsManager.isExtensionAvailable(
            cameraSelector,
            ExtensionMode.HDR
        ),
        ExtensionMode.NIGHT to extensionsManager.isExtensionAvailable(
            cameraSelector,
            ExtensionMode.NIGHT
        ),
        ExtensionMode.FACE_RETOUCH to extensionsManager.isExtensionAvailable(
            cameraSelector,
            ExtensionMode.FACE_RETOUCH
        ),
        ExtensionMode.AUTO to extensionsManager.isExtensionAvailable(
            cameraSelector,
            ExtensionMode.AUTO
        )
    )
}
```

**Enable Extension:**
```kotlin
suspend fun enableExtension(
    context: Context,
    extensionMode: Int
) {
    val cameraProvider = ProcessCameraProvider.getInstance(context).await()
    val extensionsManager = ExtensionsManager.getInstanceAsync(
        context,
        cameraProvider
    ).await()

    val baseCameraSelector = CameraSelector.DEFAULT_BACK_CAMERA

    if (extensionsManager.isExtensionAvailable(baseCameraSelector, extensionMode)) {
        val extensionCameraSelector = extensionsManager.getExtensionEnabledCameraSelector(
            baseCameraSelector,
            extensionMode
        )

        val preview = Preview.Builder().build()
        val imageCapture = ImageCapture.Builder().build()

        cameraProvider.bindToLifecycle(
            lifecycleOwner,
            extensionCameraSelector,
            preview,
            imageCapture
        )
    } else {
        Log.w(TAG, "Extension $extensionMode not available")
    }
}
```

---

## 18. Performance Optimization

### 18.1 Resolution Management

**Match Use Case Resolutions:**
```kotlin
// All use cases should have similar resolutions
val targetResolution = Size(1920, 1080)

val preview = Preview.Builder()
    .setTargetResolution(targetResolution)
    .build()

val imageCapture = ImageCapture.Builder()
    .setTargetResolution(targetResolution)
    .build()

val imageAnalysis = ImageAnalysis.Builder()
    .setTargetResolution(targetResolution)
    .build()
```

**Adaptive Resolution:**
```kotlin
fun getOptimalResolution(deviceCapabilities: DeviceCapabilities): Size {
    return when {
        deviceCapabilities.isHighEnd -> Size(3840, 2160) // 4K
        deviceCapabilities.isMidRange -> Size(1920, 1080) // 1080p
        else -> Size(1280, 720) // 720p
    }
}
```

### 18.2 Frame Rate Control

**Limit Analysis Frame Rate:**
```kotlin
val imageAnalysis = ImageAnalysis.Builder()
    .setTargetResolution(Size(640, 480)) // Lower resolution
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
    .setOutputImageFormat(ImageAnalysis.OUTPUT_IMAGE_FORMAT_YUV_420_888)
    .build()

// Throttle analyzer
class ThrottledAnalyzer(
    private val delegate: ImageAnalysis.Analyzer,
    private val minFrameIntervalMs: Long = 100 // Max 10 fps
) : ImageAnalysis.Analyzer {

    private var lastAnalysisTime = 0L

    override fun analyze(image: ImageProxy) {
        val currentTime = System.currentTimeMillis()

        if (currentTime - lastAnalysisTime >= minFrameIntervalMs) {
            delegate.analyze(image)
            lastAnalysisTime = currentTime
        } else {
            image.close() // Skip frame
        }
    }
}
```

### 18.3 Memory Management

**Image Proxy Pooling:**
```kotlin
class ImageProxyPool(private val poolSize: Int = 3) {
    private val pool = ArrayDeque<ImageProxy>(poolSize)

    fun acquire(): ImageProxy? {
        return synchronized(pool) {
            pool.pollFirst()
        }
    }

    fun release(imageProxy: ImageProxy) {
        synchronized(pool) {
            if (pool.size < poolSize) {
                pool.addLast(imageProxy)
            } else {
                imageProxy.close()
            }
        }
    }
}
```

**Bitmap Recycling:**
```kotlin
class BitmapPool {
    private val pool = mutableMapOf<Pair<Int, Int>, MutableList<Bitmap>>()

    fun obtain(width: Int, height: Int): Bitmap {
        val key = width to height
        val bitmaps = pool[key]

        return if (!bitmaps.isNullOrEmpty()) {
            bitmaps.removeAt(0)
        } else {
            Bitmap.createBitmap(width, height, Bitmap.Config.ARGB_8888)
        }
    }

    fun recycle(bitmap: Bitmap) {
        val key = bitmap.width to bitmap.height
        pool.getOrPut(key) { mutableListOf() }.add(bitmap)
    }
}
```

---

## 19. Best Practices

### 19.1 Lifecycle Management

✅ **DO:**
- Always bind to lifecycle owner
- Unbind use cases in `onDestroyView` / `onDestroy`
- Use `remember` in Compose for stable references
- Let CameraX handle configuration changes

❌ **DON'T:**
- Manually manage camera lifecycle
- Bind use cases without lifecycle owner
- Hold camera references beyond lifecycle scope

### 19.2 Threading

✅ **DO:**
- Use dedicated executor for image analysis
- Use main executor for UI callbacks
- Close ImageProxy in analyzer
- Shutdown executors in cleanup

❌ **DON'T:**
- Use main thread for heavy processing
- Forget to close ImageProxy
- Create new executors repeatedly

### 19.3 Error Handling

✅ **DO:**
- Handle all exceptions
- Provide fallback strategies
- Monitor camera state
- Implement retry logic

❌ **DON'T:**
- Ignore exceptions
- Crash on camera errors
- Assume camera is always available

### 19.4 Use Case Composition

✅ **DO:**
- Bind compatible use cases together
- Match resolutions across use cases
- Use appropriate backpressure strategy

❌ **DON'T:**
- Bind incompatible use cases
- Bind more than 3 use cases
- Bind both VideoCapture and ImageCapture

### 19.5 Performance

✅ **DO:**
- Use appropriate resolutions
- Throttle frame analysis
- Recycle bitmaps
- Profile your implementation

❌ **DON'T:**
- Use 4K for everything
- Process every frame
- Create new bitmaps repeatedly
- Ignore memory usage

---

## Conclusion

CameraX provides a powerful, lifecycle-aware camera API that works consistently across Android devices. This guide covers all major aspects of implementation, from basic setup to advanced features.

### Key Takeaways

1. **Use ProcessCameraProvider** - Single entry point for camera access
2. **Leverage Lifecycle** - Automatic resource management
3. **Compose Use Cases** - Modular camera functionality
4. **Handle Permissions** - Runtime permission flow
5. **Optimize Performance** - Resolution, threading, memory
6. **Handle Errors** - Robust error handling and recovery
7. **Camera2 Interop** - Advanced features when needed
8. **Test on Real Devices** - Emulator limitations

### Additional Resources

- **Official Documentation:** https://developer.android.com/training/camerax
- **Samples:** https://github.com/android/camera-samples
- **Codelab:** https://developer.android.com/codelabs/camerax-getting-started
- **API Reference:** https://developer.android.com/reference/androidx/camera/core/package-summary

---

**Document Version:** 1.0
**CameraX Version:** 1.3.0+
**Last Updated:** 2024
**Author:** Technical Implementation Guide
