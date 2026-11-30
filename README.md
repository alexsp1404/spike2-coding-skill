# Spike2 Coding Skill

A comprehensive skill for learning and writing **Spike2 script language (.s2s)** for Cambridge Electronic Design's Spike2 data acquisition and analysis software.

This skill is designed to be used with AI assistants (like Claude Code) to generate, understand, and modify Spike2 scripts for neurophysiology data analysis, automated scoring, signal processing, and experiment automation.

## 📚 What's Included

### Core Documentation
- **[SKILL.md](spike2-coding/SKILL.md)** — Complete language reference with core concepts, 400+ built-in functions organized by category, common patterns, debugging tips, and quick reference card
- **[Function Reference](spike2-coding/references/function-reference.md)** — Alphabetical list of ~200 Spike2 functions with signatures and descriptions
- **[Common Patterns](spike2-coding/references/common-patterns.md)** — 14 practical patterns extracted from real Spike2 scripts
- **[Quick Reference](spike2-coding/references/quick-reference.md)** — One-page cheat sheet for syntax and common operations
- **[Prompt Templates](PROMPT_TEMPLATES.md)** — Ready-to-use prompts for AI-assisted script generation
- **[Contributing Guide](CONTRIBUTING.md)** — How to contribute patterns, functions, and examples

### Working Examples
- **[examples/01-interval-histogram.s2s](examples/01-interval-histogram.s2s)** — Interval histogram with toolbar UI
- **[examples/02-psth-analysis.s2s](examples/02-psth-analysis.s2s)** — Peri-stimulus time histogram (PSTH)
- **[examples/03-burst-detection.s2s](examples/03-burst-detection.s2s)** — Burst detection with interactive revision
- **[examples/04-power-spectrum.s2s](examples/04-power-spectrum.s2s)** — Power spectrum with FFT and averaging
- **[examples/05-waveform-average.s2s](examples/05-waveform-average.s2s)** — Waveform averaging aligned to triggers

### Example Scripts Referenced
The skill is based on analysis of real-world Spike2 scripts including:
- Instantaneous frequency histogram with toolbar UI
- Burst detection with graphical/dialog parameter selection
- Poisson surprise burst detection
- Sleep scoring with MATLAB integration
- Automated rat sleep staging

## 🚀 Quick Start

### For AI Assistants (Claude Code, etc.)
1. Copy the `spike2-coding/` folder to your skills directory:
   ```bash
   git clone https://github.com/alexsp1404/spike2-coding-skill.git ~/.claude/skills/spike2-coding
   # OR
   cp -r spike2-coding ~/.claude/skills/
   ```
2. Invoke the skill:
   ```
   /spike2-coding
   ```
3. Ask for Spike2 scripts:
   > "Create a Spike2 script to compute peri-stimulus histograms for selected channels"

### For Manual Learning
Read the files in this order:
1. [Quick Reference](spike2-coding/references/quick-reference.md) — Syntax basics
2. [SKILL.md](spike2-coding/SKILL.md) — Core concepts and functions
3. [Common Patterns](spike2-coding/references/common-patterns.md) — Real-world examples
4. [Prompt Templates](PROMPT_TEMPLATES.md) — AI prompt templates
5. [Function Reference](spike2-coding/references/function-reference.md) — Detailed function list
5. [Examples](examples/) — Complete working scripts

## 📖 Spike2 Script Language Overview

Spike2 scripts (`.s2s` files) are used to automate CED Spike2 software for:
- **Neurophysiology data analysis** (spike sorting, LFP analysis, event detection)
- **Automated scoring** (sleep staging, seizure detection, behavior classification)
- **Signal processing** (filtering, spectral analysis, histogram generation)
- **Experiment automation** (stimulation protocols, data acquisition control)

### Key Features
- **View-based architecture** — Time views, Result views, XY views, Text views
- **Channel operations** — Waveform, Event, Marker, WaveMark, RealMark, RealWave channels
- **Built-in analysis** — Interval histograms, PSTH, Power spectra, Phase histograms
- **Array arithmetic** — High-performance vector/matrix operations
- **Toolbar UI** — Custom toolbars with callback functions
- **Dialog system** — Parameter dialogs with validation
- **Digital filtering** — FIR and IIR filter design and application

## 🛠️ Usage Examples

### Generate a Basic Script
```bash
# With the skill loaded, ask:
"Write a Spike2 script that opens a file, creates an interval histogram of channel 3, and saves the result"
```

### Create a Toolbar-Driven Analysis Tool
```bash
"Create a complete Spike2 script with toolbar UI for burst detection using the Poisson surprise method"
```

### Convert Manual Analysis to Script
```bash
"I manually create a PSTH with 100 bins, 10ms width, 50ms pre-trigger. Write a script that does this automatically for all marker channels"
```

### Use Prompt Templates
See [PROMPT_TEMPLATES.md](PROMPT_TEMPLATES.md) for ready-to-use prompts for:
- Simple analysis scripts
- PSTH with trigger channels
- Burst detection
- Waveform processing pipelines
- Multi-channel batch analysis
- Interactive parameter optimization
- MATLAB/Python integration
- Automated scoring/classification
- Domain-specific (sleep, epilepsy, behavioral neuroscience)

## 📁 Repository Structure

```
spike2-coding-skill/
├── README.md                    # This file
├── LICENSE                      # MIT License
├── CONTRIBUTING.md              # Contribution guide
├── PROMPT_TEMPLATES.md          # AI prompt templates
├── VERSION                      # Current version (1.0.0)
├── spike2-coding/
│   ├── SKILL.md                 # Main skill documentation
│   └── references/
│       ├── function-reference.md # Alphabetical function list
│       ├── common-patterns.md    # 14 real-world patterns
│       └── quick-reference.md    # One-page cheat sheet
└── examples/
    ├── 01-interval-histogram.s2s
    ├── 02-psth-analysis.s2s
    ├── 03-burst-detection.s2s
    ├── 04-power-spectrum.s2s
    └── 05-waveform-average.s2s
```

## 📦 Releases

This skill uses **semantic versioning**. Each release includes:
- Updated documentation
- New patterns and examples
- Bug fixes and corrections

**Current Version**: 1.0.0 (see [VERSION](VERSION))

### Release Process
1. Update `VERSION` file
2. Update `CHANGELOG.md` (create if needed)
3. Create GitHub Release with tag `v{version}`
4. Release notes summarize changes

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-pattern`
3. Make changes following the [style guide](CONTRIBUTING.md#style-guide)
4. Test your changes locally
5. Submit a pull request

### Priority Areas
- Additional function documentation
- More real-world script patterns
- Spike2 version-specific notes (v6 through v10+)
- Integration examples (MATLAB, Python, etc.)
- Translations (Spanish, Catalan, French, German, Chinese, Japanese)

## 📄 License

MIT License — See [LICENSE](LICENSE) for details.

## 🔗 Resources

- **CED Spike2 Website**: [ced.co.uk](https://ced.co.uk/spike2/)
- **Spike2 Manual**: Available from CED (this skill is based on v6+ manual)
- **Example Scripts**: Included in Spike2 installation under `Scripts/` folder

## 📝 Citation

If you use this skill in research or publications, please cite:

```bibtex
@misc{spike2-coding-skill,
  title={Spike2 Coding Skill for AI-Assisted Script Generation},
  author={Alex Suarez},
  year={2024},
  url={https://github.com/alexsp1404/spike2-coding-skill}
}
```

---

**Note**: This skill is based on the Cambridge Electronic Design Spike2 script language manual (Version 6+) and real-world scripts from neurophysiology research. It is not officially affiliated with CED.