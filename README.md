# PhotoChooser

A simple Android application built with **Jetpack Compose**, **Material 3**, and **MVVM architecture** that allows users to:

- Select an image from the device gallery
- Capture a new photo using the device camera
- Display the selected image
- Persist access to selected gallery images across app restarts

## Features

✅ Pick images from the Android Photo Picker

✅ Capture photos using the external Camera application

✅ Persist URI permissions for selected gallery images

✅ Display selected images using Coil

✅ State management with ViewModel

✅ Built with Jetpack Compose and Material 3


## Tech Stack

- Kotlin
- Jetpack Compose
- Material 3
- Android ViewModel
- StateFlow
- Activity Result APIs
- Coil 3

## Project Structure

```text
com.example.photochooser
│
├── MainActivity.kt
├── PhotoChooserViewModel.kt
├── PhotoFiles.kt
├── PhotoRoute.kt
├── PhotoScreen.kt
├── PhotoFileProvider.kt
└── MediaStorePhotoRepository.kt
```

### File Responsibilities

| File | Purpose |
|--------|--------|
| MainActivity.kt | Entry point of the application |
| PhotoChooserViewModel.kt | Manages UI state and business logic |
| PhotoRoute.kt | Connects ViewModel and Compose UI |
| PhotoScreen.kt | Main Compose screen |
| PhotoFiles.kt | File creation and storage utilities |
| PhotoFileProvider.kt | Secure URI sharing with FileProvider |
| MediaStorePhotoRepository.kt | MediaStore interaction and photo persistence |

## Dependencies

```kotlin
implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.9.4")
implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:2.9.4")
implementation("io.coil-kt.coil3:coil-compose:3.3.0")
```

## Minimum Requirements

| Requirement | Version |
|------------|---------|
| Android Studio | Latest Stable |
| Kotlin | 2.2.0 |
| Minimum SDK | API 29 (Android 10) |
| Target SDK | Latest Available |

## Gallery Access Persistence

When a user selects an image from the photo picker, the app requests persistent read access:

```kotlin
context.contentResolver.takePersistableUriPermission(
    uri,
    Intent.FLAG_GRANT_READ_URI_PERMISSION
)
```

This allows the app to continue accessing the selected image after the picker closes.

## Running the Project

1. Clone the repository:

```bash
git clone https://github.com/abigiyaty/PhotoChooser.git
```

2. Open the project in Android Studio.

3. Sync Gradle.

4. Run the app on:
   - Android Emulator
   - Physical Android Device

## Testing

### Select an Existing Image

1. Click **Choose Image**
2. Select an image from the Android Photo Picker
3. The image will be displayed in the app

### Capture a New Photo

1. Click **Take Photo**
2. Capture an image using the Camera app
3. Approve and save the photo
4. The image will be displayed in the app

## Screenshots

Add screenshots here after completing the project.

```text
screenshots/
├── home-screen.png
├── image-selected.png
└── camera-capture.png
```

## Learning Objectives

This project demonstrates:

- Modern Android development with Jetpack Compose
- Activity Result APIs
- Working with URI permissions
- FileProvider configuration
- MediaStore integration
- MVVM architecture
- Image loading with Coil

## 🤝 Contributing <a name="contributing"></a>

Contributions, issues, and feature requests are welcome!

Feel free to fork this repository and submit a pull request.
