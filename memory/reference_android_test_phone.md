---
name: reference_android_test_phone
description: My Android test phone is a Galaxy S23 (USB debugging on); how Claude installs, launches and screenshots builds on it with adb.
type: reference
---

Test phone: Samsung Galaxy S23, the only phone targeted for now; no Google Play (2026-12-13). USB debugging is on;
if adb can't see it, I unplug/replug and tap "Allow" on the phone.
adb (from Unity's Android module): `C:\Program Files\Unity\Hub\Editor\6000.6.12f1\Editor\Data\PlaybackEngines\AndroidPlayer\SDK\platform-tools\adb.exe`
- install: `adb install -r <apk>`; launch: `adb shell monkey -p <app id> -c android.intent.category.LAUNCHER 1`
- screenshot to check by eye: `adb exec-out screencap -p > shot.png`; tap: `adb shell input tap X Y` (screen 2340x1080)
Dice Mage's details (app id, build menu): its `GameDevMemory/ANDROID_PORT.md`.

Related: [[project_dice_mage]], [[feedback_unity_headless_ok]]
