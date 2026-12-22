# Kid Face Lock (Android)

A lightweight, 100% offline Android app that monitors the front camera in the background and **immediately locks the phone** if either of your registered children looks at the screen — while leaving the phone unlocked for your mother or anyone else.

## Key Features
- **100% Offline & Private:** Face detection (Google ML Kit) and matching run locally on the phone.
- **Dark-Room / Low-Light Support:**
  - Automatic CameraX exposure boost in dim rooms.
  - Fast LUT-based gamma & contrast enhancement (`LowLightEnhancer`) to recover faces lit only by the phone screen.
  - Optional **Dark-Room Screen Glow** (brief 220ms soft-white overlay if the room is pitch black).
- **Survives Phone Restarts:** `BootReceiver` listens for `BOOT_COMPLETED`, `LOCKED_BOOT_COMPLETED`, and Tecno/MTK `QUICKBOOT_POWERON` to restart protection automatically.
- **Parent PIN & Uninstall Protection:** Protected by a 4–6 digit Parent PIN and Android `DevicePolicyManager` (prevents kids from uninstalling the app).

---

## How to Build the `.apk`

### Option A: Using GitHub Actions (No Android Studio needed on your PC)
1. Upload the `KidFaceLock` folder to a new GitHub repository.
2. Open the **Actions** tab on GitHub and run **Build KidFaceLock APK**.
3. Download `KidFaceLock-debug-apk` (`app-debug.apk`) and copy it to your mother's Tecno Spark 2 Go.

### Option B: Locally with Android Studio
1. Open `d:\YouTube Automation\KidFaceLock` in **Android Studio**.
2. Wait for Gradle sync to finish.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Copy `app/build/outputs/apk/debug/app-debug.apk` to the phone and install it.

*(Optional High-Accuracy Upgrade: If you place a standard `mobilefacenet.tflite` file into `app/src/main/assets/mobilefacenet.tflite` before building, the app automatically switches from the built-in ML Kit descriptor to MobileFaceNet TFLite embeddings.)*

---

## Tecno Spark 2 Go (HiOS) One-Time Setup Checklist
After installing the APK on your mother's Tecno phone:
1. Open **Kid Face Lock** and set a **Parent PIN** (don't share it with the kids).
2. Tap all 4 permission buttons in the app:
   - **Camera & Notifications** -> Allow
   - **Enable Auto-Lock (Device Admin)** -> Activate
   - **Disable Battery Saver (Tecno Fix)** -> Allow
   - **Allow Dark-Room Screen Glow (Overlay)** -> Allow
3. **Important Tecno HiOS Settings** (so Tecno never kills the app):
   - Open **Phone Master** (or **Settings -> Battery -> Battery Optimization / App Launch**).
   - Find **Kid Face Lock** and enable **Auto-Start** and **Allow Background Running** (turn off DuraSpeed optimization for Kid Face Lock).
4. Add **2–3 clear front-facing photos** for each of the 2 girls (tap **From Gallery** or **Take Photo** and type the child's name).
5. Turn **ON** the **Kid Face Guard** switch at the top!
