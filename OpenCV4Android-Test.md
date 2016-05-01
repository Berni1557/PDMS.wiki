[OpenCV for Android, Version 3.1] (http://opencv.org/downloads.html)

Setup instructions: see [OpenCV4Android] (http://docs.opencv.org/2.4/doc/tutorials/introduction/android_binary_package/O4A_SDK.html)

OpenCV4Android works with Replicant! 

Accept one newer Camera class "android.hardware.camera2", which replaces the Camera class 

Doku: replicant-sdk_linux-x86/docs/reference/android/hardware/package-summary.html

Fix:
- Import OpenCV Samples in eclipse
- Uncomment Camera2Renderer.java file in OpenCV Library - 3.1.0 project
- Replace line 53:56 in CameraGLSurfaceView.java with "mRenderer = new CameraRenderer(this);"

Some sample projects use NDK which compiles c++ somehow... maybe tesseract can be compiled this way...I will check this out

Doku: replicant-sdk_linux-x86/docs/tools/sdk/ndk/index.html#Installing

Fix:
- Download NDK
- Unzip
- Set eclipse cpp compiler path to ndk-stack

Seems to be a nice lib for image capturing and image preprocessing.


