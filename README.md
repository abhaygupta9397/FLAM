# FLAM
#Plan for the project
🚀 EdgeViewer – Android OpenCV Canny Edge Detection (Java + OpenCV AAR)

A minimal Android image-processing application demonstrating OpenCV integration, image transformation, and edge detection using Canny.
This project was built as part of a fast-paced technical assessment focusing on:

Android development

OpenCV integration

Image processing pipeline

Basic native/JNI readiness (Native C++ template included)

Ability to structure and ship a working demo quickly

🔍 Project Overview

EdgeViewer loads an input image, processes it using OpenCV’s Canny Edge Detection algorithm, and displays the processed output on screen.

Although simplified to meet time constraints, the project still demonstrates:

Android UI setup

Loading images (Bitmap → Mat)

OpenCV image transformations

OpenCV Java API usage

Clean project structure

Proper dependency integration

Build-ready mobile visualization

✨ Features
✔ OpenCV Integration (4.7.0 AAR)

OpenCV is integrated directly using the lightweight .aar package — no NDK setup required.

✔ Canny Edge Detection

Transforms input image from RGBA → Grayscale → Edges → RGBA.

✔ Real-time Display

The processed image is displayed immediately using an ImageView.

✔ Clean Project Structure

Created using Android Studio’s Native C++ template (JNI-ready), but optimized using OpenCV Java API for faster build.

✔ Lightweight & Emulator-Friendly

No requirement for device camera or heavy GPU rendering.
Runs easily on any emulator.
