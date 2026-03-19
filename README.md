# Hello World Variations

A simple Android app demonstrating LinearLayout with a TextView and Button. Tapping the button toggles between two text messages.

---

## Output Screenshots
<p align="center">
  <img src="https://github.com/user-attachments/assets/1878ac19-698e-48bf-b72f-da52f7fc5a02" width="23%"/>
  <img src="https://github.com/user-attachments/assets/629a7cbb-5bbd-45e9-b601-2b7195bf3419" width="23%"/>
</p>

---

## Features

- LinearLayout with vertical orientation, centered content
- TextView toggles between `"Hello World!"` and `"Greetings from Android!"`
- Button click handled via `setOnClickListener`
- String resources used for all text
- Material Components theme (purple)

---

## Project Structure

```
src/main/
├── java/hello/casestudy1/
│   └── MainActivity.kt         ← Toggle logic
└── res/
    ├── layout/activity_main.xml ← LinearLayout
    └── values/strings.xml       ← String resources
```

---

## Layout Used

**LinearLayout** — vertical orientation, `gravity="center"` to center both views on screen.

---

## Requirements

- Android Studio Hedgehog or later
- Min SDK: 24
- Language: Kotlin
