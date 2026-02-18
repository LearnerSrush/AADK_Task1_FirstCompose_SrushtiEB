# FirstCompose_SrushtiEB

## 📌 Project Overview

This project is a basic Jetpack Compose Android application created to verify the successful setup of Android Studio, SDK configuration, Gradle build system, and Android Emulator.

The application demonstrates how UI can be built using Kotlin and Jetpack Compose without XML layout files.

---

## 👩‍🎓 Student Details

- **Name:** Srushti EB
- **Course/Unit:** Android Application Development
- **Internship Platform:** Mindmatrix
- **Task:** Task 1 – Development Environment Setup
- **Date:** 18/02/2026

---

## 🛠 Development Environment

- **IDE:** Android Studio
- **Language:** Kotlin
- **UI Toolkit:** Jetpack Compose
- **Minimum SDK:** API 24
- **Compile SDK:** API 36
- **Emulator Used:** Medium Phone API 36.1 (Android 16)
- **Build System:** Gradle

---

## 🚀 Setup Steps

1. Opened Android Studio.
2. Created a new project using **Empty Compose Activity**.
3. Named the project `FirstCompose_SrushtiEB`.
4. Allowed Gradle sync to complete.
5. Installed required SDK components (if prompted).
6. Launched emulator (Medium Phone API 36.1).
7. Ran the application successfully.
8. Resolved emulator error:
   - Error: "Device already running as process"
   - Solution: Stopped emulator and restarted it.

---

## 🧠 Code Explanation

### What does `setContent {}` do?

The `setContent {}` block defines the UI of the app using Jetpack Compose. It replaces traditional XML layout files and sets the UI directly using Kotlin code.

### What is `@Composable`?

`@Composable` is an annotation that marks a function as a UI-building function in Jetpack Compose. These functions describe how the UI should look and behave.

---

## 💻 MainActivity.kt Code

```kotlin
package com.example.firstcompose_srushtieb

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.tooling.preview.Preview

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            MaterialTheme {
                Surface {
                    Greeting("Android")
                }
            }
        }
    }
}

@Composable
fun Greeting(name: String) {
    Text(text = "Hello $name!")
}

@Preview(showBackground = true)
@Composable
fun GreetingPreview() {
    Greeting("Android")
}
