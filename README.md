# Hi, I'm Jeremy 👋

**AI Evaluation Specialist · Prompt Engineer · Music Producer**

I work where AI meets audio. I create and review training data that teaches AI systems about sound and music, and I've been writing, recording, and producing my own music for years.

## Projects & downloads

**Built by JermBubble** — practical audio tools for Mac.

| Project | What it does | Mac app | Source & releases |
| --- | --- | --- | --- |
| **JermBubble Visualizer** | Nine audio-reactive scenes with ocean waves, kick-driven strands and instrument-reactive lighting. | **[Download v1.4](https://github.com/JermBubble/jermbubble-visualizer/releases/download/v1.4/JermBubble-Visualizer-Mac-v1.4.zip)** | [Repository](https://github.com/JermBubble/jermbubble-visualizer) · [All downloads](https://github.com/JermBubble/jermbubble-visualizer/releases) |
| **Blind Mix A/B** | Compare WAV/MP3 mixes with LUFS matching, blind labels, and synchronized A/B playback. | **[Download v1.0](https://github.com/JermBubble/blind-mix-ab/releases/download/v1.0/Blind-Mix-AB-Mac-v1.0.zip)** | [Repository](https://github.com/JermBubble/blind-mix-ab) · [All downloads](https://github.com/JermBubble/blind-mix-ab/releases) |
| **Audio Export Checker** | Inspect WAV/MP3 exports and measure integrated LUFS and true peak. | **[Download v1.2.1](https://github.com/JermBubble/audio-export-checker/releases/download/v1.2.1/Audio-Export-Checker-Mac-v1.2.1.zip)** | [Repository](https://github.com/JermBubble/audio-export-checker) · [All builds](https://github.com/JermBubble/audio-export-checker/releases) |

All three apps support Apple silicon and Intel Macs on macOS 12 or later. Unzip the download and open the app; no Terminal is needed. Audio stays on your Mac. These are early releases, locally signed and not Apple-notarized; see the release notes for scope and testing.

## What I do

- **AI evaluation and training data:** I write audio tasks and the rubrics used to grade them, from mixing goals and loudness targets (LUFS, peak ceilings) to clear, observable grading criteria.
- **Quality review:** I review other contributors' tasks and rubrics, catch gaps, and give written feedback that helps them meet the standard.
- **Image description accuracy:** I've labeled and refined AI-generated image descriptions, checking that every object, position, and detail is really in the image.

## Why this work matters

A lot of people are still uneasy about AI, and I understand why. These systems are becoming part of how we search, create, learn and make decisions, and they learn from the examples people give them. That's where my work sits. Every task I write, every rubric I review and every AI-generated description I check is a chance to catch something wrong before it becomes part of what a model learns: a detail that isn't really in an image, a confident answer that isn't true, or a standard too vague to hold anyone to. I take that responsibility seriously. To me, good evaluation means holding AI to the same values I'd hold a person to: be honest about what you know, get the facts right, and keep growing when you fall short. Human judgment is still one of the most important safeguards in this field, and I want to be one of the people making sure this technology grows in a direction people can trust. We are here to enforce safety, truth, and integrity within the AI/SI space.

## Learning

- **CS50's Introduction to Artificial Intelligence with Python**, Harvard University (CS50 Certificate, 2026) · [View certificate](https://cs50.harvard.edu/certificates/44135e7d-9d73-49e2-a363-f7a6fda39613)
  Search, logic, probability, optimization, machine learning, neural networks, and natural language processing, through 12 Python projects using TensorFlow, scikit-learn, NLTK, and Hugging Face Transformers.
  *Course solutions aren't posted here, in line with CS50's academic honesty policy.*

### Machine Learning Specialization

**Stanford Online & DeepLearning.AI · Coursera · 2026**

Completed all three courses and earned individual course certificates:

- **Supervised Machine Learning: Regression and Classification** — August 28, 2026 · [Certificate](https://coursera.org/verify/LEJSKKCB9NXU)
- **Advanced Learning Algorithms** — September 11, 2026 · [Certificate](https://coursera.org/verify/TO04SWH8N3N8)
- **Unsupervised Learning, Recommenders, Reinforcement Learning** — September 17, 2026 · [Certificate](https://coursera.org/verify/2YG7DOZ9OQ22)

Covered supervised learning, neural networks, decision trees, clustering, anomaly detection, recommender systems, and reinforcement learning using **Python, NumPy, scikit-learn, and TensorFlow**.

## Audio tools

Studio One · Logic Pro · FL Studio · Ardour · Audacity · LMMS

## Music

Multi-instrumentalist (guitar, bass, drums, keys/synths, vocals) writing and recording original music across rock, metal, alternative, electronic, and cinematic styles, with an Official Artist Channel on YouTube.

▶️ [Listen on YouTube](https://youtube.com/@JermBubble)

## Currently building

### [Blind Mix A/B](https://github.com/JermBubble/blind-mix-ab) — v1.0

My second native Mac audio app: a listening tool for choosing between alternate mixes without losing your place in the song.

- **Fairer comparisons:** drag in two WAV/MP3 mixes and match their full-file integrated LUFS before listening.
- **One playback clock:** switch A/B at the same position, with Play, Pause, Stop, seeking, and looping.
- **Blind listening:** randomized A/B labels hide names, waveforms, and measurements until reveal; record preferences and notes.
- **Explore together:** Both plays both mixes simultaneously; Split balances A left and B right with adjustable separation. These modes can reinforce/cancel frequencies and change stereo balance, so solo A/B remains the main quality comparison.

Built with **Swift, AppKit, AudioToolbox, libebur128, and minimp3**, with AI assistance. Validation includes **32 core assertions and 9 audio integration tests**. Audible playback still needs listening checks on individual output devices.

**[Download for Mac](https://github.com/JermBubble/blind-mix-ab/releases/download/v1.0/Blind-Mix-AB-Mac-v1.0.zip)** · [Source code](https://github.com/JermBubble/blind-mix-ab) · [Release notes](https://github.com/JermBubble/blind-mix-ab/releases/tag/v1.0)

### [Audio Export Checker](https://github.com/JermBubble/audio-export-checker) — v1.2.1

A native Mac app for inspecting music exports before release.

- **Measure masters:** full-file integrated LUFS and maximum true peak (dBTP) for mono/stereo WAV and decoded MP3.
- **Inspect the file:** duration, sample rate, channels, encoding, and applicable bit depth.
- **Work locally:** drag and drop a file, track or cancel its scan, and copy the report. Audio is never modified or uploaded.

Built with **Swift, AppKit, libebur128, and minimp3**, with AI assistance. Version **1.2.1** adds the **Built by JermBubble** credit; measurement behavior is unchanged from v1.2.

**[Download for Mac](https://github.com/JermBubble/audio-export-checker/releases/download/v1.2.1/Audio-Export-Checker-Mac-v1.2.1.zip)** · [Source code](https://github.com/JermBubble/audio-export-checker) · [All builds](https://github.com/JermBubble/audio-export-checker/releases)

### [JermBubble Visualizer](https://github.com/JermBubble/jermbubble-visualizer) — v1.4

My third native Mac audio app: nine song-reactive scenes with local drag and drop, kick-driven strands, stereo lighting and 1920 × 1080 frame export. Built with Swift, AppKit, Metal, Accelerate, AudioToolbox and minimp3, with AI assistance. Version 1.4 passed 68 audio/core assertions, five integration tests and nine GPU scene checks on Apple silicon. **[Download for Mac](https://github.com/JermBubble/jermbubble-visualizer/releases/download/v1.4/JermBubble-Visualizer-Mac-v1.4.zip)** · [Source code](https://github.com/JermBubble/jermbubble-visualizer) · [Release notes](https://github.com/JermBubble/jermbubble-visualizer/releases/tag/v1.4).

## Connect

[LinkedIn](https://www.linkedin.com/in/jeremy-calvar-a25779101/) · Socials: @jermbubble
