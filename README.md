# So-boring
真是的
mkdir -p app/src/main/java/com/example/lazycapture app/src/main/res/xml .github/workflows

cat > settings.gradle.kts <<'EOF'
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "LazyMathCapture"
include(":app")
EOF

cat > build.gradle.kts <<'EOF'
plugins {
    id("com.android.application") version "8.5.2" apply false
    id("org.jetbrains.kotlin.android") version "1.9.24" apply false
}
EOF

cat > gradle.properties <<'EOF'
android.useAndroidX=true
org.gradle.jvmargs=-Xmx2048m
EOF

cat > app/build.gradle.kts <<'EOF'
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.lazycapture"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.example.lazycapture"
        minSdk = 28
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = "17"
    }
}

dependencies {
    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.appcompat:appcompat:1.7.0")
    implementation("androidx.camera:camera-core:1.3.4")
    implementation("androidx.camera:camera-camera2:1.3.4")
    implementation("androidx.camera:camera-lifecycle:1.3.4")
    implementation("androidx.camera:camera-view:1.3.4")
}
EOF

cat > app/src/main/AndroidManifest.xml <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.CAMERA" />
    <uses-feature android:name="android.hardware.camera.any" android:required="false" />

    <application
        android:label="懒人拍题"
        android:theme="@style/Theme.AppCompat.Light.NoActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <provider
            android:name="androidx.core.content.FileProvider"
            android:authorities="${applicationId}.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/file_paths" />
        </provider>
    </application>
</manifest>
EOF

cat > app/src/main/res/xml/file_paths.xml <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<paths xmlns:android="http://schemas.android.com/apk/res/android">
    <files-path name="files" path="." />
</paths>
EOF

cat > app/src/main/java/com/example/lazycapture/MainActivity.kt <<'EOF'
package com.example.lazycapture

import android.Manifest
import android.content.Intent
import android.content.pm.PackageManager
import android.graphics.Bitmap
import android.graphics.BitmapFactory
import android.graphics.Color
import android.net.Uri
import android.os.Bundle
import android.os.Handler
import android.os.Looper
import android.view.Gravity
import android.view.ViewGroup
import android.widget.Button
import android.widget.LinearLayout
import android.widget.TextView
import androidx.activity.result.contract.ActivityResultContracts
import androidx.appcompat.app.AppCompatActivity
import androidx.camera.core.Camera
import androidx.camera.core.CameraSelector
import androidx.camera.core.ImageCapture
import androidx.camera.core.ImageCaptureException
import androidx.camera.core.Preview
import androidx.camera.lifecycle.ProcessCameraProvider
import androidx.camera.view.PreviewView
import androidx.core.content.ContextCompat
import androidx.core.content.FileProvider
import java.io.File
import java.util.concurrent.Executors
import kotlin.math.abs

class MainActivity : AppCompatActivity() {

    private lateinit var previewView: PreviewView
    private lateinit var statusView: TextView
    private lateinit var btnShot: Button
    private lateinit var btnAuto: Button
    private lateinit var btnShare: Button
    private lateinit var btnClear: Button

    private var imageCapture: ImageCapture? = null
    private var camera: Camera? = null
    private val executor = Executors.newSingleThreadExecutor()
    private val handler = Handler(Looper.getMainLooper())
    private var auto = false
    private var busy = false
    private var lastSaved: File? = null

    private val batchDir: File by lazy {
        File(filesDir, "batch").apply { mkdirs() }
    }

    private val permLauncher =
        registerForActivityResult(ActivityResultContracts.RequestPermission()) { ok ->
            if (ok) startCamera() else statusView.text = "没有相机权限"
        }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(buildUi())

        if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
            == PackageManager.PERMISSION_GRANTED
        ) {
            startCamera()
        } else {
            permLauncher.launch(Manifest.permission.CAMERA)
        }
        updateStatus("准备中")
    }

    private fun buildUi(): ViewGroup {
        val root = LinearLayout(this).apply { orientation = LinearLayout.VERTICAL }

        previewView = PreviewView(this)
        root.addView(
            previewView,
            LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.MATCH_PARENT,
                0,
                1f
            )
        )

        statusView = TextView(this).apply {
            gravity = Gravity.CENTER
            textSize = 16f
            setPadding(16, 8, 16, 8)
        }
        root.addView(statusView)

        val row = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }

        btnShot = Button(this).apply {
            text = "拍一张"
            setOnClickListener { takeShot() }
        }
        btnAuto = Button(this).apply {
            text = "连续抓取"
            setOnClickListener { if (auto) stopAuto() else startAuto() }
        }
        btnShare = Button(this).apply {
            text = "一键发送"
            setOnClickListener { shareBatch() }
        }
        btnClear = Button(this).apply {
            text = "清空"
            setOnClickListener { clearBatch() }
        }

        listOf(btnShot, btnAuto, btnShare, btnClear).forEach {
            row.addView(
                it,
                LinearLayout.LayoutParams(0, LinearLayout.LayoutParams.WRAP_CONTENT, 1f)
            )
        }
        root.addView(row)
        return root
    }

    private fun startCamera() {
        val future = ProcessCameraProvider.getInstance(this)
        future.addListener({
            val provider = future.get()

            val preview = Preview.Builder().build().also {
                it.setSurfaceProvider(previewView.surfaceProvider)
            }

            imageCapture = ImageCapture.Builder()
                .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
                .build()

            val selector = CameraSelector.Builder().addCameraFilter { infos ->
                val ext = infos.filter {
                    it.lensFacing == CameraSelector.LENS_FACING_EXTERNAL
                }
                if (ext.isNotEmpty()) ext else infos
            }.build()

            try {
                provider.unbindAll()
                camera = provider.bindToLifecycle(
                    this,
                    selector,
                    preview,
                    imageCapture
                )
                updateStatus("摄像头已连接")
            } catch (e: Exception) {
                updateStatus("绑定失败：${e.message}")
            }
        }, ContextCompat.getMainExecutor(this))
    }

    private fun takeShot() {
        val cap = imageCapture
        if (cap == null) {
            updateStatus("摄像头还没准备好")
            return
        }
        if (busy) return
        busy = true

        val file = File(batchDir, "page_${System.currentTimeMillis()}.jpg")
        val opts = ImageCapture.OutputFileOptions.Builder(file).build()

        cap.takePicture(opts, executor, object : ImageCapture.OnImageSavedCallback {
            override fun onImageSaved(outputFileResults: ImageCapture.OutputFileResults) {
                val duplicate = lastSaved?.let { isSimilar(file, it) } ?: false
                if (duplicate) {
                    file.delete()
                    runOnUiThread {
                        busy = false
                        updateStatus("画面未变化，已跳过")
                    }
                } else {
                    lastSaved = file
                    runOnUiThread {
                        busy = false
                        updateStatus("已抓取")
                    }
                }
            }

            override fun onError(exception: ImageCaptureException) {
                runOnUiThread {
                    busy = false
                    updateStatus("拍照失败：${exception.message}")
                }
            }
        })
    }

    private fun startAuto() {
        auto = true
        btnAuto.text = "停止连续"
        autoLoop()
    }

    private fun stopAuto() {
        auto = false
        btnAuto.text = "连续抓取"
        handler.removeCallbacksAndMessages(null)
        updateStatus("已停止")
    }

    private fun autoLoop() {
        if (!auto) return
        takeShot()
        handler.postDelayed({ autoLoop() }, 2500)
    }

    private fun shareBatch() {
        val files = batchDir.listFiles()
            ?.filter { it.extension.equals("jpg", true) }
            ?.sortedBy { it.name }
            ?: emptyList()

        if (files.isEmpty()) {
            updateStatus("还没有图片")
            return
        }

        val uris = ArrayList<Uri>()
        files.forEach {
            uris.add(FileProvider.getUriForFile(this, "$packageName.fileprovider", it))
        }

        val intent = Intent(Intent.ACTION_SEND_MULTIPLE).apply {
            type = "image/jpeg"
            putParcelableArrayListExtra(Intent.EXTRA_STREAM, uris)
            putExtra(
                Intent.EXTRA_TEXT,
                "请帮我整理这些数学/物理题：按题号整理，给出解题思路和答案。"
            )
            addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
        }

        startActivity(Intent.createChooser(intent, "发送给AI整理"))
    }

    private fun clearBatch() {
        stopAuto()
        batchDir.listFiles()?.forEach { it.delete() }
        lastSaved = null
        updateStatus("已清空")
    }

    private fun countFiles(): Int =
        batchDir.listFiles()?.count { it.extension.equals("jpg", true) } ?: 0

    private fun updateStatus(msg: String) {
        statusView.text = "$msg（共 ${countFiles()} 张）"
    }

    private fun isSimilar(a: File, b: File): Boolean {
        val ba = BitmapFactory.decodeFile(a.absolutePath) ?: return false
        val bb = BitmapFactory.decodeFile(b.absolutePath) ?: return false

        val size = 16
        val xa = Bitmap.createScaledBitmap(ba, size, size, true)
        val xb = Bitmap.createScaledBitmap(bb, size, size, true)

        var sum = 0.0
        for (y in 0 until size) {
            for (x in 0 until size) {
                val pa = xa.getPixel(x, y)
                val pb = xb.getPixel(x, y)
                val ga = (Color.red(pa) + Color.green(pa) + Color.blue(pa)) / 3
                val gb = (Color.red(pb) + Color.green(pb) + Color.blue(pb)) / 3
                sum += abs(ga - gb)
            }
        }

        ba.recycle()
        bb.recycle()
        xa.recycle()
        xb.recycle()

        return sum / (size * size) < 6.0
    }
}
EOF

cat > .github/workflows/build.yml <<'EOF'
name: Build APK
on: [push, workflow_dispatch]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: '8.7'

      - run: gradle assembleDebug --no-daemon

      - uses: actions/upload-artifact@v4
        with:
          name: app-debug
          path: app/build/outputs/apk/debug/app-debug.apk
EOF

git add .
git commit -m "build app" || true
git push origin HEAD || git push -u origin HEAD