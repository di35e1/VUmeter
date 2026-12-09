# VU Meter

A real-time audio level monitoring and frequency analysis tool for macOS. The app lets you track volume, prevent overload (clipping), and record high-quality audio.

<img src="./screenshot.png" alt="VU Meter App" width="600">

[▶ Watch the demo video](https://github.com/user-attachments/assets/5fdd9148-fc0a-492e-b3ee-05eab52a1db5)

## Key Features

* **Level meters (VU Meter)**: Separate monitoring of the left (L) and right (R) channels.
  * *Green*: Safe signal level.
  * *Yellow/Orange*: Optimal level for recording.
  * *Red*: Peak values.
  * Includes a *Peak Hold* feature (thin red marks) that shows the loudest moment from the recent past.
* **Spectrum analyzer**: Real-time visualization of the frequency distribution from 20 Hz (bass) to 20 kHz (treble).
* **Metering modes**:
  * *RMS + PEAK* (default): Monitoring of perceived loudness.
  * *PEAKs + RMS*: Strict peak control to protect against overload (for example, from sudden sounds or plosive consonants).
* **Integration Time**: Adjustable smoothing and meter response speed (50 ms by default).
* **Audio recording (Rec)**: Records in WAV format and automatically saves files to the `~/Records` directory.

## How to Use

* **Recording:** click the **Rec** button or press `Cmd+R`. Pressing it again stops the recording. WAV files are saved to `~/Records/<date>/`.
* **Spectrum analyzer:** `Cmd+=` turns the spectrum on and off; on a numeric keypad, `Cmd+Plus` works as well.
* If the meters do not move, check the selected input device in macOS sound settings and the microphone access permission.

## Requirements and Dependencies

To run the source code and build the app, you will need:
* **OS**: macOS
* **Python**: 3.8+
* **System utilities**: `bash`, `sed`, `codesign`, `hdiutil`, `osascript` (built into macOS).

Install the required Python libraries:
```bash
pip3 install PyQt6 numpy scipy sounddevice pyinstaller
```

## Running Without Building

After installing the dependencies, the app can be run directly from the source code:

```bash
python3 VUmeter3.py
```

## Building

Open Terminal, go to the project folder, and run:
```bash
chmod +x build_VUmeter.sh
./build_VUmeter.sh
```

What the script does:

PyInstaller: Compiles the code into a VU Meter.app bundle without a console window.

Info.plist patch: Adds the NSMicrophoneUsageDescription key required by macOS. Without it, the system will block microphone access and the spectrum analyzer will not work.

Codesign: Re-signs the app bundle to bypass basic Gatekeeper restrictions.

DMG creation: Packages the app into a disk image. Using AppleScript, the script automatically sets the window size and positions the icons on a custom background.

Important: During the process, the script will pause the terminal. You will be able to visually check the icon layout in the DMG window that opens and move the icons with the mouse if needed. After that, press any key in the terminal to finish the build.

## If macOS Blocks the App

* **No microphone access:** open System Settings → Privacy & Security → Microphone and allow access for VU Meter.
* **Gatekeeper will not let you open the app:** right-click the app and choose "Open". If macOS still blocks the launch, allow it in System Settings → Privacy & Security.

## License and Disclaimer

This project is distributed under the [MIT](LICENSE) license.  
The software is provided "as is", without warranties of any kind. The author is not liable for any failures, loss of audio recordings, or any damage related to the use of this software — you use it entirely at your own risk.
