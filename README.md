# South Tamil Nadu Street Cutscene

A Unity 2D interactive cutscene set in South Tamil Nadu. A tanker arrives, women bring their pots and cans to the road, and the sequence ends in a small character-selection fighting game.

The project is built with **Unity 6000.6.6f1** and the Universal Render Pipeline (URP). All gameplay objects, effects, captions, health bars, and victory UI are created or controlled by the C# scripts in `Assets/Scripts`.

## Features

- Animated tanker arrival and parking sequence
- Two queues of women carrying pots and water cans
- Pot placement, hose, water-fill, and walking animations
- Dynamic orthographic camera framing
- Character selection with keyboard or mouse
- Movement, punching, throwing, dodging, enemy AI, and health bars
- Victory score based on remaining player health
- Runtime smoke particles and procedural UI/shapes
- Automatic replay from the `R` key

## Requirements

### To play and edit the project

- **Unity Hub**
- **Unity Editor 6000.6.6f1** (the exact editor version shown as `6000.6.6f1`)
- **Desktop platform support** for the platform on which you plan to run the game
- Optional: Visual Studio, Visual Studio Code, JetBrains Rider, or another C# editor
- Git, if installing from the command line

Internet access may be required the first time Unity downloads the editor or resolves Unity packages.

### Supported builds

The checked-in project can be opened and played on:

- Windows
- macOS
- Linux
- Mobile devices after platform configuration and touch UI/input support

The existing source is **not yet ready as an iPhone build**. It uses keyboard and mouse controls and has no iPhone-compatible movement or action buttons.

## Install

### Option 1: Download a ZIP

1. Open <https://github.com/sriram-kannan-07/game>.
2. Click **Code**, then **Download ZIP**.
3. Extract the ZIP to a folder you have permission to write to.
4. Install Unity Hub and Unity Editor `6000.6.6f1`.
5. Open Unity Hub.
6. Select **Open** or **Add project from disk**.
7. Choose the extracted repository folder—the folder containing `Assets`, `Packages`, and `ProjectSettings`.
8. Allow Unity to import the project and resolve packages.

### Option 2: Clone with Git

```bash
git clone https://github.com/sriram-kannan-07/game.git
cd game
```

Then open the repository folder in Unity Hub using **Open** or **Add project from disk**.

Do not open only the `Assets` folder. Unity must open the repository root.

## Open and play in the Unity Editor

1. Open the project in Unity Hub with Unity `6000.6.6f1`.
2. Wait for package resolution and asset importing to finish.
3. In the Project window, open:

   ```text
   Assets/Scenes/SampleScene.unity
   ```

4. Open `Assets/Scenes/SampleScene.unity` in the Scene view.
5. Press the **Play** button in the top toolbar.

The scene bootstraps its own `Street Cutscene` component at runtime, so the cutscene starts automatically after the scene loads.

### Controls

| Action | Keyboard | Mouse |
|---|---|---|
| Select a woman during character choice | Left/Right Arrow or A/D | Click a front-row woman |
| Confirm character choice | Enter, Space, or J | Click a front-row woman |
| Move during the fight | WASD or Arrow keys | None |
| Punch | J | Left click |
| Throw | K | None |
| Dodge | Left or Right Shift while moving | None |
| Replay after victory or defeat | R | None |

The new Input System package is included, but the combat logic reads keyboard and mouse devices directly.

## Project flow

1. The scene opens with a quiet street.
2. A tanker fades in and moves from the waiting position to the curb.
3. Eight women leave the tea shop and take places in two lines.
4. They set pots and cans on the ground.
5. The player chooses one of the front-row women.
6. The player fights the remaining women.
7. Victory or defeat is announced, and `R` restarts the sequence.

## Repository structure

```text
Assets/
├── Editor/
│   └── CutsceneSpriteImport.cs       Editor-side sprite import configuration
├── Resources/
│   └── Cutscene/                     Runtime-loaded PNG sprites
├── Scenes/
│   └── SampleScene.unity             Main enabled build scene
├── Scripts/
│   ├── StreetCutscene.cs             Cutscene, scene construction, crowds, camera, UI
│   └── StreetFight.cs                Character choice and fighting logic
└── Settings/
    ├── InputSystem_Actions.inputactions
    └── URP assets                     Universal Render Pipeline configuration

Packages/
├── manifest.json                     Unity package dependencies
└── packages-lock.json                Resolved package versions

ProjectSettings/                      Unity project and player settings
2d/                                  Source/reference 2D PNG images
```

## Sprite import behavior

PNG files below `Assets/Resources/Cutscene` are processed as single sprites by `Assets/Editor/CutsceneSpriteImport.cs`.

The processor configures:

- Sprite import mode
- No mipmapping
- Uncompressed textures
- Alpha transparency
- A 100 pixels-per-unit scale
- Bottom-center pivots for characters and props
- A centered pivot for the street background

You can verify required runtime sprites from Unity’s command line by running:

```bash
/path/to/Unity -batchmode -projectPath /path/to/game \
  -executeMethod CutsceneSpriteImport.VerifySprites -quit
```

Replace `/path/to/Unity` and `/path/to/game` with the Unity Editor executable and repository paths on your machine.

## Build a desktop application

1. Open the project in Unity.
2. Choose **File > Build Profiles** or **File > Build Settings**.
3. Select the target platform:
   - Windows
   - macOS
   - Linux
4. Install the matching Build Support module in Unity Hub.
5. Select `Assets/Scenes/SampleScene.unity` in **Scenes In Build**.
6. Click **Switch Platform** if necessary.
7. Click **Build** and choose an output folder.
8. Run the generated executable.

The project currently contains a relatively small 2D asset set and has no dedicated production build configuration. Desktop builds should use Development Builds during testing.

## Android build

Android support can be added through the existing project:

1. In Unity Hub, install **Android Build Support** with Android SDK and NDK tools.
2. Open **File > Build Profiles**.
3. Select **Android** and switch the platform.
4. In **Player Settings**, set:
   - Unique application ID
   - Product name
   - Package name
   - Minimum API level supported by the project
   - Keystore/signing settings
5. Build an APK or Android App Bundle.

Touch controls must still be added before Android play is comfortable. The current keyboard and mouse checks do not respond to Android touch input.

## iPhone and iPad build

iPhone support requires additional work and cannot be enabled only by changing a platform setting.

Required software:

- macOS
- Xcode
- Unity iOS Build Support module
- Apple Developer account for signing and App Store or TestFlight distribution

Development steps:

1. Add a mobile movement control and on-screen Punch, Throw, and Dodge buttons.
2. Replace or supplement direct keyboard/mouse checks with Input System touch/gamepad bindings.
3. Adjust screen orientation, safe areas, and text/UI scale.
4. Set the iOS Bundle Identifier and signing team.
5. Switch to **iOS** in Unity Build Profiles.
6. Build the Unity project to generate an Xcode project.
7. Open the Xcode project, select a signing team, and build/run on a registered iPhone or iPad.

For a one-device personal test, a free Apple Developer account may support local development and signing subject to Apple’s current account and device limits. App Store distribution requires an accepted paid Apple Developer organization or individual account.

## Troubleshooting

### Unity Hub says this is a different editor version

Install Unity Editor `6000.6.6f1` in Unity Hub. The exact version is recorded in `ProjectSettings/ProjectVersion.txt`.

### The project does not open or package resolution fails

1. Confirm that you opened the repository root, not a subfolder.
2. In Unity, open **Window > Package Manager**.
3. Use **Reset Packages** or reopen the project after the editor packages finish downloading.
4. Do not copy only `.unity` or `.cs` files into a new project.

### “Missing sprite” errors appear

Confirm that all PNG files exist below:

```text
Assets/Resources/Cutscene/
```

Sprites must be imported as `Sprite (2D and UI)`. Reimport them through Unity, or delete the affected generated Library cache only if package resolution and project import are healthy.

### The scene is blank

Open `Assets/Scenes/SampleScene.unity` before pressing Play. Confirm `Assets/Scenes/SampleScene.unity` is enabled in Build Settings and that the URP packages resolved successfully.

### The cutscene starts immediately and cannot be replayed

This is deliberate. Runtime initialization installs the `Street Cutscene` component after the scene loads. Press `R` to replay it.

### No sound is configured

The project source and assets do not define a soundtrack or gameplay sound effects. Audio support would require adding AudioSources or a small runtime audio manager.
