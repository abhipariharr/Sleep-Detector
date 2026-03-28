# Sleep Detector for Drivers

## Project Overview
- **Type**: Browser-based real-time detection
- **Core Functionality**: Monitor driver's face via webcam, detect eye closure lasting more than 3 seconds, and trigger a custom alarm
- **Target Users**: Drivers who need to stay alert

## Visual & Rendering Specification

### Scene Setup
- Full-screen camera feed display
- Semi-transparent overlay for status indicators
- Dark, non-distracting UI theme

### UI Elements
- Live webcam feed (centered, mirrored)
- Eye status indicator (Open/Closed)
- Timer showing consecutive eye closure duration
- Alarm status display
- Sensitivity controls

### Color Palette
- Background: #0a0a0f (near black)
- Accent: #00ff88 (alert green)
- Warning: #ff4444 (alarm red)
- Text: #ffffff

## Detection Specification

### Technology
- MediaPipe Face Detection (lightweight, fast)
- EAR (Eye Aspect Ratio) calculation for blink detection

### Parameters
- **Eye closure threshold**: 3.0 seconds
- **EAR threshold**: 0.21 (below = eyes closed)
- **Frame processing**: Every frame from video stream
- **Cooldown**: 1 second after alarm before re-trigger

### EAR Calculation
- Use facial landmark points around the eyes
- EAR = (vertical_distance) / (horizontal_distance)
- Average both eyes for stability

## Audio Specification

### Alarm Sound
- Custom Web Audio API generated tone (default)
- Frequency: 800Hz + 1000Hz dual tone (unpleasant warning)
- Pattern: Pulsing effect via LFO modulation
- Volume: User configurable
- **Custom Audio File**: Users can load their own audio file (MP3, WAV, OGG, etc.)

## Interaction Specification

### Controls
- Start/Stop monitoring button
- Sensitivity slider (EAR threshold adjustment)
- Volume slider
- Camera selection dropdown (if multiple cameras)
- Custom alarm audio file loader

### Feedback
- Visual flash when alarm triggers
- On-screen "DROWSINESS DETECTED!" message
- Audio alarm continues until eyes open for 2+ seconds

## Acceptance Criteria

1. ✓ Camera feed displays and is mirrored correctly
2. ✓ Face detection works in various lighting conditions
3. ✓ Eyes detected and tracked in real-time
4. ✓ Alarm triggers after exactly 3 seconds of eye closure
5. ✓ Alarm sound plays until driver opens eyes
6. ✓ No false positives during normal driving
7. ✓ Works on Chrome, Firefox, Edge
8. ✓ UI is clear and non-distracting while driving
