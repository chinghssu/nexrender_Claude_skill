---
name: nexrender-asset-fix
description: Fix nexrender asset unlinking problem. Use when building nexrender tools that need audio/music or footage assets to work correctly after AEP is copied to temp directory. Also use when encountering missing footage, broken audio, or unlinked assets in nexrender rendering.
user-invocable: true
argument-hint: [asset-type]
allowed-tools: Read, Grep, Glob, Edit, Write
---

# Nexrender Asset Unlinking Fix Guide

## Problem

After nexrender copies the AEP to a temp directory, all asset links break (Missing Footage).
This causes rendered videos to have no music and missing assets.

## Unreliable Approaches (Do NOT Use)

| Approach | Why It's Unreliable |
|----------|---------------------|
| `item.replace(file)` | Silently fails in aerender headless mode; inconsistent behavior across AE versions |
| `item.footageMissing` + `missingFootagePath` | `missingFootagePath` often returns null |
| nexrender `type: "audio"` asset | Known bug in AE 2024+; fails when `layerName` conflicts with composition name |

## Reliable Solution: Direct Folder Scan + importFile

### How It Works

```
nexrender backs up AEP → C:\Temp\nexrender_xxx\template.aep (all assets unlinked)

Solution: JSX receives the original AEP absolute path
  → Derives the (Footage) folder location
  → Folder.getFiles("*.wav") scans directly
  → app.project.importFile(ImportOptions) imports fresh assets
  → Completely bypasses the AE asset linking mechanism
```

### Implementation: Python Side — Pass the Original AEP Path

```python
# 1. Pass the original AEP path when calling the JSX generation function
script_content = generate_script(
    ae_source_path=original_aep_path  # Original AEP absolute path
)

# 2. Inject the path into the JSX template (escape backslashes)
def safe_js_string(value):
    value = str(value).strip()
    value = value.replace('\\', '\\\\')
    value = value.replace('"', '\\"')
    return value

safe_ae_source_path = safe_js_string(ae_source_path)
# Use in JSX: var aeSourcePath = "{safe_ae_source_path}";
```

### Implementation: JSX Side — Scan and Import

```javascript
// Helper: Check if a file is an audio file
function isAudioFile(fileName) {
    if (!fileName) return false;
    fileName = fileName.toLowerCase();
    return (fileName.indexOf('.wav') !== -1 || fileName.indexOf('.mp3') !== -1 ||
            fileName.indexOf('.m4a') !== -1 || fileName.indexOf('.aac') !== -1);
}

// Helper: Scan a folder for audio files
function scanAudioInFolder(folderPath) {
    var results = [];
    var folder = new Folder(folderPath);
    if (!folder.exists) return results;
    var extensions = ["*.wav", "*.mp3", "*.m4a", "*.aac"];
    for (var e = 0; e < extensions.length; e++) {
        var files = folder.getFiles(extensions[e]);
        for (var f = 0; f < files.length; f++) {
            results.push(files[f]);
        }
    }
    return results;
}

// Two-phase search strategy
var audioAssets = [];

// Phase 1: Search for already-linked audio (normal case)
for (var i = 1; i <= app.project.items.length; i++) {
    var item = app.project.items[i];
    if (!(item instanceof FootageItem)) continue;
    var isMissing = false;
    try { isMissing = item.footageMissing; } catch (e) {}
    if (!isMissing && item.file && isAudioFile(item.file.name)) {
        audioAssets.push(item);
    }
}

// Phase 2: If none found → scan and import from the original AEP's (Footage) folder
if (audioAssets.length === 0) {
    var aeSourcePath = "...";  // Injected by Python — original AEP path
    var aeProjectFile = new File(aeSourcePath);
    var basePath = aeProjectFile.parent.fsName;

    var searchFolders = [
        basePath + "/(Footage)/Audio",
        basePath + "/(Footage)/audio",
        basePath + "/(Footage)/Music",
        basePath + "/(Footage)/music",
        basePath + "/(Footage)"
    ];

    for (var s = 0; s < searchFolders.length; s++) {
        var found = scanAudioInFolder(searchFolders[s]);
        if (found.length > 0) {
            // importFile is the most stable AE API
            for (var a = 0; a < found.length; a++) {
                try {
                    var opts = new ImportOptions(found[a]);
                    var newItem = app.project.importFile(opts);
                    if (newItem) audioAssets.push(newItem);
                } catch (e) {}
            }
            break;
        }
    }
}
```

### Handling Audio After Adding to Composition

```javascript
// Random selection
var idx = Math.floor(Math.random() * audioAssets.length);
var selected = audioAssets[idx];

// Add to composition
var musicLayer = masterComp.layers.add(selected);
musicLayer.startTime = 0;
musicLayer.name = "Background_Music";

// Loop or trim
if (selected.duration < masterComp.duration) {
    var loopCount = Math.ceil(masterComp.duration / selected.duration);
    for (var loop = 1; loop < loopCount; loop++) {
        var dup = musicLayer.duplicate();
        dup.startTime = loop * selected.duration;
        if (dup.startTime + selected.duration > masterComp.duration) {
            dup.outPoint = masterComp.duration;
        }
    }
} else {
    musicLayer.outPoint = masterComp.duration;
}

// Fade out (1.5 seconds recommended for a 15-second video)
var audioLevels = musicLayer.property("Audio").property("Audio Levels");
var fadeStart = musicLayer.outPoint - 1.5;
audioLevels.setValueAtTime(fadeStart, [0, 0]);
audioLevels.setValueAtTime(musicLayer.outPoint, [-48, -48]);
```

## Common Pitfalls

1. **MP3 distortion**: aerender has known issues with MP3; prefer WAV
2. **Backslash escaping**: Python f-string `\\\\` → JS `\\` → actual path `\`
3. **nexrender template must set** `continueOnMissing: true`
4. **Do not use both nexrender asset and JSX to replace the same asset** (they will conflict)
5. **`layerName` must not match the composition name** (known nexrender bug)

## Usage Scenarios

- $ARGUMENTS is `audio`: Fix background music unlinking
- $ARGUMENTS is `footage`: Fix image/video asset unlinking
- No arguments: Full check for all asset types
