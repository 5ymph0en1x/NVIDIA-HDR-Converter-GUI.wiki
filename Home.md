# NVIDIA_HDR_Converter v2.0.0

Welcome to the **NVIDIA_HDR_Converter v2.0.0** Wiki! This version brings significant enhancements, new features, and optimizations to provide a superior HDR image conversion experience leveraging NVIDIA's CUDA capabilities.

---

## Table of Contents

1. [Overview](#overview)
2. [New Features](#new-features)
3. [Improvements](#improvements)
4. [Installation](#installation)
5. [Getting Started](#getting-started)
6. [Usage](#usage)
    - [Single File Conversion](#single-file-conversion)
    - [Batch Processing](#batch-processing)
7. [Advanced Features](#advanced-features)
    - [Tone Mapping Options](#tone-mapping-options)
    - [Real-Time Previews and Histograms](#real-time-previews-and-histograms)
8. [Troubleshooting](#troubleshooting)
9. [Contributing](#contributing)
10. [License](#license)
11. [Acknowledgements](#acknowledgements)

---

## Overview

**NVIDIA_HDR_Converter** is a powerful application designed to convert and enhance HDR (High Dynamic Range) images efficiently. Utilizing NVIDIA's CUDA technology, it offers accelerated processing, ensuring quick and high-quality conversions. The application features an intuitive user interface built with **TKinterModernThemes**, providing a seamless user experience.

**Version 2.0.0** introduces major updates, including batch processing capabilities, advanced tone mapping algorithms, enhanced real-time previews, and significant performance optimizations.

---

## New Features

### 🚀 Batch Processing Support

- **Convert Multiple JXR Files Simultaneously**: Effortlessly convert entire folders containing JXR files in one go.
- **Automated Output Organization**: Automatically creates output folders (`Converted_JPGs`) to keep your converted images organized.

### 🎨 Advanced Tone Mapping Options

- **New Tone Mapping Algorithms**:
  - **Filmic**
  - **ACES**
  - **Uncharted2**
- **Adaptive Tone Mapping**: Automatically selects the best tone mapping algorithm based on the image's luminance characteristics.

### 🖼️ Real-Time Preview Enhancements

- **Faster Preview Generation**: Improved algorithms ensure quicker generation of real-time previews.
- **Color Histograms**: Visualize color distributions before and after conversion with integrated histograms.

### 🖥️ Enhanced User Interface

- **Modern UI Design**: Updated layout using **TKinterModernThemes** for a more intuitive and visually appealing interface.
- **Dark Mode Support**: Switch between light and dark modes to suit your preference and environment.

### 🛠️ Performance Optimizations

- **CUDA Utilization**: Enhanced CUDA support for accelerated image processing tasks.
- **Memory Management**: Optimized tensor operations reduce memory usage, allowing for smoother performance during large image conversions.

---

## Improvements

### 🖥️ Device Management Enhancements

- **Seamless Device Switching**: Easily switch between CPU and GPU processing with improved error handling.
- **Automatic CUDA Core Detection**: The application now automatically detects available CUDA cores to maximize performance.

### 📈 Enhanced Logging and Error Handling

- **Detailed Logging**: Comprehensive logs capture detailed error messages and application states, aiding in troubleshooting.
- **User-Friendly Error Messages**: More descriptive error messages provide clearer guidance when issues arise.

### 🐞 Bug Fixes

- **Resolved DLL Dependencies**: Fixed missing DLL dependencies related to `imagecodecs`, ensuring smoother image decoding.
- **Stability Enhancements**: Addressed crashes during the loading of corrupted or unsupported JXR files and improved preview generation reliability.
- **GUI Responsiveness**: Enhanced the responsiveness of the GUI during long-running conversion tasks, preventing the application from freezing.

---

## Installation

### Prerequisites

- **Operating System**: Windows 10 or higher
- **NVIDIA CUDA Toolkit**: Version **12.6** or higher
- **NVIDIA GPU**: Compatible with CUDA

### Steps

1. **Download the Latest Release**

   - Visit the [Releases](https://github.com/5ymph0en1x/NVIDIA_HDR_Converter/releases) page on GitHub.
   - Download the `NVIDIA_HDR_Converter_v2.0.0.exe` executable.

2. **Install CUDA Toolkit**

   - Ensure that the NVIDIA CUDA Toolkit version **12.6** or higher is installed on your system.
   - [Download CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) if not already installed.

---

## Getting Started

### Launching the Application

1. **Run the Executable**

   - Double-click the downloaded `NVIDIA_HDR_Converter_v2.0.0.exe` file.
   - The GUI appears after a few seconds.
   - If you encounter any issues, refer to the [Troubleshooting](#troubleshooting) section.

2. **Initial Setup**

   - Upon first launch, the application will detect available CUDA-enabled GPUs.
   - Choose your preferred UI mode (Light/Dark) and layout size (Big/Small).

3. **Loading an Image**

   - Select either **Single File** or **Batch Processing** mode.
   - Browse and select your JXR files or folder containing JXR files.

---

## Usage

### Single File Conversion

1. **Select Single File Mode**

   - In the **Mode Selection** section, choose **Single File**.

2. **Browse Input JXR File**

   - Click the **Browse...** button next to **Input JXR**.
   - Select the JXR file you wish to convert.

3. **Specify Output JPG File**

   - Click the **Browse...** button next to **Output JPG**.
   - Choose the destination and filename for the converted JPEG image.

4. **Configure Parameters**

   - **Tone Map**: Select your preferred tone mapping algorithm.
   - **Gamma**: Adjust the pre-gamma value as needed.
   - **Exposure**: Set the auto-exposure level.

5. **Enable AI Enhancement (Optional)**

   - Check the **Enable AI Enhancement** box.
   - Adjust **Color Enhancement** and **Edge Enhancement** sliders to fine-tune image enhancements.

6. **Convert**

   - Click the **Convert** button to start the conversion process.
   - Monitor progress through the progress bar and status messages.

### Batch Processing

1. **Select Batch Processing Mode**

   - In the **Mode Selection** section, choose **Folder**.

2. **Browse Input Folder**

   - Click the **Browse...** button next to **Input Folder**.
   - Select the folder containing multiple JXR files for conversion.

3. **Configure Parameters**

   - Similar to single file conversion, configure tone mapping, gamma, exposure, and AI enhancements as desired.

4. **Convert All**

   - Click the **Convert** button to start batch conversion.
   - Converted images will be saved in a newly created `Converted_JPGs` folder within your selected input directory.

---

## Advanced Features

### Tone Mapping Options

**NVIDIA_HDR_Converter v2.0.0** offers a variety of tone mapping algorithms to suit different HDR image characteristics:

- **Adaptive**: Automatically selects the best tone mapping based on image luminance.
- **Filmic**: Provides a film-like color grading for more cinematic results.
- **ACES**: Utilizes the Academy Color Encoding System for standardized color grading.
- **Uncharted2**: Mimics the tone mapping used in the game Uncharted 2 for vibrant visuals.
- **Reinhard**: A classic tone mapping operator balancing detail and contrast.
- **Hable**: Implements the Hable curve for smooth and natural-looking results.

### Real-Time Previews and Histograms

- **Preview Generation**: Instantly visualize the effects of your settings before finalizing the conversion.
- **Color Histograms**: Analyze the color distribution of your images before and after conversion to ensure quality and consistency.

---

## Troubleshooting

### Common Issues and Solutions

#### 1. **CUDA-Related Errors**

**Issue**: Errors related to CUDA during image processing.

**Solution**:
- Confirm that your NVIDIA GPU supports CUDA and that the correct CUDA Toolkit version is installed.
- Update your GPU drivers to the latest version.
- Restart your computer to ensure CUDA services are properly initialized.

#### 2. **Application Crashes or Freezes**

**Issue**: The application becomes unresponsive or crashes during conversion.

**Solution**:
- Check system resources to ensure sufficient memory and GPU availability.
- Disable AI Enhancement features and attempt the conversion again.
- Review the log file (`hdr_converter.log`) for detailed error messages.

#### 3. **Preview Generation Fails**

**Issue**: The application fails to generate a preview of the HDR image.

**Solution**:
- Ensure that the input JXR file is not corrupted and is properly formatted.
- Reinstall or update the `imagecodecs` package to resolve decoding issues.
- Check the log file for specific error messages and address them accordingly.

### Checking Logs

- All logs are saved in the `hdr_converter.log` file located in the application's directory.
- Review this file for detailed information on errors and application states.

---
