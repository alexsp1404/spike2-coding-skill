# Prompt Templates for Spike2 Script Generation

Use these templates with the spike2-coding skill to get better results from AI assistants.

## Basic Templates

### 1. Simple Analysis Script
```
Create a Spike2 script that:
- Opens a data file (with file dialog)
- Creates an interval histogram of channel [CHANNEL] with [BINS] bins of [WIDTH] seconds
- Processes the entire file
- Saves the result view as a CSV file
- Has a toolbar with Setup, Process, and Quit buttons
```

### 2. PSTH with Trigger Channel
```
Write a Spike2 script for peri-stimulus time histogram (PSTH):
- Spike channel: [CHANNEL TYPE: Event/WaveMark/RealMark]
- Trigger channel: [CHANNEL TYPE: Marker/WaveMark/TextMark]
- Pre-stimulus time: [X] seconds
- Post-stimulus time: [Y] seconds
- Bin width: [Z] seconds
- Scale output to Hz (spikes/second)
- Include sweep count in channel comment
```

### 3. Burst Detection
```
Create a Spike2 script for burst detection in event data:
- Uses BurstMake with max interval = [X] seconds
- Minimum events per burst = [N]
- Optional: BurstRevise to merge bursts closer than [Y] seconds
- Optional: Delete bursts shorter than [Z] seconds
- Save bursts as level channel to disk
- Interactive cursor-based time range selection
```

### 4. Waveform Processing Pipeline
```
Write a Spike2 script that:
1. Opens a file and lets user select a waveform channel
2. Applies a [FILTER TYPE: bandpass/highpass/lowpass] filter [FREQ RANGE]
3. Rectifies the signal (absolute value)
4. Smooths with [WINDOW SIZE] ms moving average
5. Creates an output channel with the processed waveform
6. Includes toolbar for parameter adjustment
```

### 5. Multi-Channel Analysis
```
Create a script for batch analysis of multiple channels:
- Iterates over all visible [CHANNEL TYPE] channels
- For each channel: computes [ANALYSIS TYPE: INTH/PSTH/Power Spectrum]
- Saves each result to a separate result view
- Exports all results to a single CSV with channel identifiers
- Progress indicator during processing
```

## Advanced Templates

### 6. Interactive Parameter Optimization
```
Create a Spike2 script with real-time parameter adjustment:
- Toolbar with sliders/dialogs for [PARAMETERS]
- Live preview updates as parameters change
- Uses Idle function to update display
- Apply button to commit changes
- Reset to defaults button
```

### 7. MATLAB/Python Integration
```
Write a Spike2 script that exports data for external analysis:
- Selects time range with cursors
- Exports selected channels to binary format
- Writes header file with channel info, sample rates, timestamps
- Calls external script via ProgRun()
- Imports results back as new channels
```

### 8. Automated Scoring/Classification
```
Create a template for automated event classification:
- Extracts features from events (amplitude, width, waveform PCA)
- Applies user-defined thresholds or simple classifier
- Creates marker channel with classification codes
- Includes manual review mode with cursor navigation
- Saves classification results to disk
```

## Domain-Specific Templates

### Sleep Research
```
Spike2 script for sleep staging (rat/mouse):
- EEG channel: bandpass filter [0.5-4] Hz (delta) and [6-10] Hz (theta)
- EMG channel: rectify and smooth
- Compute theta/delta ratio
- Epoch duration: [20] seconds
- Scoring rules: Wake/NREM/REM based on thresholds
- Output: State channel with color-coded epochs
```

### Epilepsy/Seizure Detection
```
Spike2 script for seizure detection:
- Multi-channel EEG monitoring
- Detect high-frequency oscillations (HFOs) [80-500 Hz]
- Line length / energy / STLmax features
- Event detection with refractory period
- Output: Seizure event channel with confidence scores
- Summary table with seizure count, duration, frequency
```

### Behavioral Neuroscience
```
Spike2 script for trial-aligned analysis:
- Trigger channel: TTL pulses from behavior system
- Neural channels: Spike times (WaveMark) or LFP (Waveform)
- Event channels: Behavioral events (licks, lever presses, etc.)
- Per-trial rasters and PSTHs
- Trial selection by behavioral outcome
- Export to MATLAB/Python for further analysis
```

## Prompt Engineering Tips

### Be Specific About:
1. **Channel types** — Waveform, Event, Marker, WaveMark, RealMark, RealWave, TextMark
2. **Time ranges** — Whole file, cursor range, specific times, relative to triggers
3. **Output format** — Result view, XY view, text file, CSV, binary, memory channel
4. **UI requirements** — Toolbar, dialogs, cursors, progress bar, live preview
5. **Spike2 version** — v6, v7, v8, v9, v10+ (affects available functions)

### Include Example Parameters:
```
- Sample rate: 20 kHz (waveform), 1 kHz (events)
- Typical event rate: 5-50 Hz
- File duration: 30 min - 24 hours
- Number of channels: 1-128
```

### Mention Constraints:
- Memory limits (large files)
- Real-time vs offline processing
- Compatibility with specific Spike2 versions
- Integration with existing scripts

## Using with the Skill

1. Load the skill: `/spike2-coding`
2. Paste a template and fill in brackets
3. Add any specific requirements
4. Ask for the complete script

### Example Session:
```
User: /spike2-coding

User: Create a Spike2 script that:
- Opens a data file (with file dialog)
- Creates an interval histogram of channel 3 with 100 bins of 0.01 seconds
- Processes the entire file
- Saves the result view as a CSV file
- Has a toolbar with Setup, Process, and Quit buttons

Assistant: [Generates complete .s2s script based on patterns in skill]
```

## Common Modifications to Request

After initial generation, ask for:
- "Add error handling for missing channels"
- "Make the bin width adjustable via dialog"
- "Add a progress bar for long files"
- "Save preferences between sessions using Profile()"
- "Add a user guide accessible from toolbar"
- "Support both memory and disk channels"
- "Add cursor-linked time range selection"
- "Export both histogram data and summary statistics"

## Testing Generated Scripts

Always test in Spike2:
1. Save as `.s2s` file
2. Open in Spike2 script window
3. Compile (check for syntax errors)
4. Run with test data
4. Verify outputs match expectations

---

**Pro Tip**: The skill includes 5 complete working examples in `examples/`. Reference them in your prompts:
> "Base the script on the pattern in examples/01-interval-histogram.s2s but add..."