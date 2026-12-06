
<div align="center">

# 🌍 EarthEcho

### Every Place Has a Story. Every Change Has a Sound.

**An Interactive Earth Data Sonification Platform**

Developed by **Team SHIELD5** for the
**2026 NASA Space Apps Challenge**

[![NASA Space Apps](https://img.shields.io/badge/NASA-Space%20Apps%202026-0B3D91?style=for-the-badge)](https://www.spaceappschallenge.org/2026/find-a-team/shield5/?tab=project)
[![Live Demo](https://img.shields.io/badge/Live-Demo-00A67E?style=for-the-badge&logo=vercel)](https://earthecho-six.vercel.app/)
[![GitHub](https://img.shields.io/badge/Source-Code-181717?style=for-the-badge&logo=github)](https://github.com/vagabonded7-blip/Earthecho)

[Live Demo](https://earthecho-six.vercel.app/) ·
[Official Project Submission](https://www.spaceappschallenge.org/2026/find-a-team/shield5/?tab=project)

</div>

---

## 📖 Overview

**EarthEcho** is an interactive web-based platform that transforms
Earth observation datasets into meaningful auditory experiences
through data sonification, generative audio, and interactive
3D visualization.

Developed for the 2026 NASA Space Apps Challenge, EarthEcho
explores an alternative approach to understanding Earth science
by allowing users to listen to geographical patterns,
environmental variations, and changes over time.

Rather than relying entirely on traditional visual maps and
charts, EarthEcho introduces sound as an additional medium
for scientific data exploration, with the goal of making
Earth observation data more engaging and accessible.

---

## 🚀 NASA Space Apps Challenge

| Detail | Information |
|---|---|
| Event | NASA Space Apps Challenge 2026 |
| Team | SHIELD5 |
| Challenge | The Earth Information Jukebox |
| Project | EarthEcho |
| Category | Data Sonification, Earth Science & Accessibility |

**Official Submission:**

https://www.spaceappschallenge.org/2026/find-a-team/shield5/?tab=project

---

## 🎯 Problem Statement

Earth observation satellites generate enormous amounts of
scientific data about our planet, including urban illumination,
ocean conditions, vegetation patterns, and environmental changes.

However, most of this information is communicated through
visual formats such as maps, graphs, satellite images, and
animated visualizations.

This creates several challenges:

- Visual data can be difficult for non-technical users
  to interpret.
- Individuals with visual impairments may face barriers
  when exploring traditional scientific visualizations.
- Understanding geographical patterns and temporal changes
  can require complex visual analysis.
- Conventional visualization approaches primarily depend
  on a single sensory channel.

EarthEcho addresses these challenges by introducing an
interactive, sound-based approach to Earth data exploration.

---

## 💡 Our Solution

EarthEcho converts numerical and geographical data into
structured soundscapes using data-driven audio parameters.

Users can explore an interactive Earth globe, select locations,
listen to scientific datasets, compare environmental changes
across different time periods, and generate unique audio
fingerprints.

The platform combines:

- Scientific data processing
- Data sonification
- Generative audio synthesis
- Interactive geographical visualization
- Temporal data comparison
- Accessibility-oriented interface design

The resulting experience allows users to explore Earth
through both sight and sound.

---

## ✨ Key Features

### 1. Interactive 3D Earth Observatory

- Interactive globe-based geographical exploration.
- Location selection for localized data exploration.
- Scientific data visualization alongside audio playback.
- Atmospheric effects and an immersive observatory interface.

### 2. Data-Driven Sonification Engine

- Converts normalized scientific values into sound parameters.
- Generates audio in the browser.
- Supports dataset-specific sound profiles.
- Provides configurable volume and playback controls.

### 3. Multi-Dataset Exploration

Explore different types of Earth observation data through
distinct auditory experiences.

- Night-time illumination
- Ocean-related observations
- Vegetation and NDVI patterns

Different sound profiles help distinguish between different
scientific datasets.

### 4. Location-Based Sonification

Select a geographical location and listen to the sound
generated from its associated scientific data.

This enables localized exploration of environmental
characteristics.

### 5. Temporal Comparison

Explore differences between available dataset time frames.

Users can listen to changes over time instead of relying
solely on visual comparisons.

### 6. Audio Fingerprint Studio

Generate deterministic audio fingerprints based on selected
locations and dataset values.

The same input produces a consistent fingerprint, enabling
repeatable exploration.

### 7. Interactive Soundscape

Experience geographical data through synchronized
audio playback and visual feedback.

### 8. Accessibility-Oriented Exploration

EarthEcho explores auditory alternatives to conventional
visual scientific information.

The interface includes audio legends, playback controls,
and complementary visual representations to support
multiple modes of exploration.

---

## 🛰️ Scientific Datasets

EarthEcho uses preprocessed scientific data to support
its interactive sonification experience.

| Dataset | Scientific Information | Purpose |
|---|---|---|
| Night Lights | Night-time illumination intensity | Explore urban illumination and human activity patterns |
| Ocean Data | Ocean-related environmental observations | Explore spatial variations in ocean conditions |
| Vegetation / NDVI | Vegetation greenness and density indicators | Explore vegetation patterns and temporal changes |

The preprocessing pipeline converts source datasets into
structured, browser-compatible geographical data.

Dataset-specific metadata and sonification profiles help
maintain consistency between scientific information and
its auditory representation.

### Dataset Processing

- Raster and scientific data ingestion
- Geographical data transformation
- Numerical normalization
- Structured grid generation
- JSON conversion
- Schema validation
- Dataset manifest registration

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Earth Observation Datasets] --> B[Python Data Processing]
    B --> C[Normalization and Geographic Grids]
    C --> D[JSON Dataset and Metadata]
    D --> E[Dataset Loader and Schema Validation]
    E --> F[Sonification Engine]
    E --> G[Interactive Earth Visualization]
    F --> H[Dataset-Specific Audio Profiles]
    H --> I[Soundscape Playback]
    H --> J[Location Sonification]
    H --> K[Temporal Comparison]
    H --> L[Audio Fingerprints]
    G --> M[Interactive User Interface]
    I --> M
    J --> M
    K --> M
    L --> M
```

EarthEcho follows a modular architecture separating
scientific data preparation, dataset management,
audio synthesis, visualization, and user interaction.

---

## 🎵 Sonification Methodology

Data sonification is the process of representing information
using non-speech audio.

EarthEcho uses scientific data values as inputs to an
audio-generation pipeline rather than playing a fixed
soundtrack.

The general workflow is:

1. Retrieve the selected dataset and time frame.
2. Identify the geographical cell or region.
3. Extract and normalize relevant scientific values.
4. Select the appropriate dataset-specific audio profile.
5. Map values to supported audio characteristics.
6. Generate and play the resulting sound.
7. Synchronize audio playback with visual exploration.

Possible audio characteristics include:

- Pitch and frequency
- Loudness
- Rhythm and event density
- Timbre
- Spatial positioning

The exact mapping depends on the dataset and its
implemented sonification profile.

### Dataset-Specific Sound Profiles

| Scenario | Audio Character |
|---|---|
| Night Lights | Electronic and synthesizer-inspired textures |
| Ocean | Ambient and flowing sound textures |
| Vegetation | Organic and nature-inspired textures |
| Temperature | Atmospheric, temperature-inspired sound profile |

Sound profiles are designed to provide distinguishable
auditory experiences.

The availability of a sound profile does not necessarily
indicate that a corresponding standalone dataset is
included in the current dataset manifest.

---

## 🛠️ Technology Stack

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

- React
- JavaScript
- Vite
- CSS
- Interactive 3D visualization

### Audio Engineering

- Web Audio API
- Browser-based audio synthesis
- Data-driven audio mapping
- Dataset-specific audio presets
- Deterministic audio fingerprint generation

### Scientific Data Processing

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

- Python
- Scientific dataset processing
- Raster and geographical data transformation
- JSON-based data representation
- Dataset schema validation

### Deployment and Version Control

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

- Git and GitHub
- Branch-based collaborative development
- Pull requests
- Vercel

---

## 📂 Project Structure

```text
Earthecho/
├── docs/               # Project documentation
├── public/
│   └── data/           # Processed scientific datasets
├── scripts/           # Scientific data processing scripts
├── src/
│   ├── audio/          # Audio synthesis and sonification
│   └── data/           # Dataset loading and schemas
├── tests/             # Software tests
├── .gitattributes
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

---

## ⚙️ Getting Started

### Prerequisites

- Node.js and npm
- Git
- Python 3 for dataset preprocessing
- A modern browser supporting the Web Audio API

### 1. Clone the repository

```bash
git clone https://github.com/vagabonded7-blip/Earthecho.git
cd Earthecho
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

Open the local development URL displayed in the terminal.

### 4. Build for production

```bash
npm run build
```

### 5. Preview the production build

```bash
npm run preview
```

The repository includes preprocessed datasets for browser-based
exploration. Python preprocessing is only needed when
regenerating or extending those datasets.

---

## 🧭 How to Use EarthEcho

1. Open the EarthEcho web application.
2. Launch the interactive Earth observatory.
3. Select an available scientific dataset.
4. Choose a geographical location or dataset time frame.
5. Start the sonification playback.
6. Explore the relationship between the data and sound.
7. Compare available historical data frames.
8. Generate an audio fingerprint for a selected location.

For the best auditory experience, headphones are recommended.

---

## 🧪 Testing and Validation

EarthEcho incorporates software testing and scientific
dataset validation as part of its development workflow.

Testing focuses on:

- Dataset loading and schema compatibility
- Sonification profile selection
- Deterministic audio fingerprint generation
- Audio engine behavior
- Scientific data validation
- Playback functionality

A development commit reported 75 passing JavaScript
test cases across the audio engine and presets.

See the repository's `tests/` directory and commit history
for implementation and testing details.

---

## ♿ Accessibility and Impact

EarthEcho is designed to explore how auditory interfaces
can complement conventional scientific visualizations.

Potential applications include:

- Accessible Earth science education
- Multisensory learning experiences
- Environmental awareness
- Interactive science exhibitions
- Scientific data exploration
- Public engagement with Earth observation data

The project aims to reduce reliance on exclusively visual
representations.

Further usability testing with blind and low-vision users
is needed to assess and improve its accessibility.

---

## ⚠️ Limitations

EarthEcho is a hackathon prototype.

Current limitations include:

- Dependence on available preprocessed scientific datasets.
- Reduced geographical detail due to data normalization
  and gridding.
- Browser-dependent audio behavior.
- Limited temporal coverage of available datasets.
- The need for further validation of auditory interpretation
  and accessibility with target users.

Sonification is intended to complement scientific
visualization, not replace quantitative scientific analysis.

---

## 🔮 Future Scope

- Expand support for additional Earth observation datasets.
- Improve geographical and temporal resolution.
- Introduce more configurable sonification mappings.
- Enhance keyboard navigation and screen-reader support.
- Conduct accessibility testing with blind and low-vision users.
- Improve audio export and sharing capabilities.
- Develop guided Earth science learning experiences.
- Extend support for near-real-time environmental datasets.

---

## 👥 Team SHIELD5

EarthEcho was collaboratively developed by Team SHIELD5
during the 2026 NASA Space Apps Challenge.

### Contributors

- [Niharika C](https://github.com/Niharikaneelu)
- [Swathi Lakshmi O](https://github.com/vagabonded7-blip)
- [Sreelakshmi P V](https://github.com/SREELAKSHMI-PV-07)

See the complete contributor history:

[GitHub Contributors](https://github.com/vagabonded7-blip/Earthecho/graphs/contributors)

### Development Contributions

The project involved collaborative work across:

- Scientific data acquisition and preprocessing
- Dataset management and validation
- Audio engine development
- Data sonification
- Frontend development
- Interactive geographical visualization
- Testing and integration

---

## 📚 Data Sources and Acknowledgements

We acknowledge NASA and the scientific teams responsible
for the Earth observation datasets used in EarthEcho.

- [NASA Space Apps Challenge](https://www.spaceappschallenge.org/)
- [NASA Earth Information Center](https://earth.gov/)
- [NASA Earthdata](https://www.earthdata.nasa.gov/)

EarthEcho is an independent participant-developed
hackathon project.

It is not an official NASA product and does not imply
NASA endorsement.

---

## 📄 License

License information has not yet been specified.

Please contact the project contributors regarding reuse
or redistribution of source code and project assets.

---

<div align="center">

## 🌍 Listen to the Earth. Discover the Change.

**Built by Team SHIELD5**

**NASA Space Apps Challenge 2026**

[Explore EarthEcho](https://earthecho-six.vercel.app/) ·
[Official Project Submission](https://www.spaceappschallenge.org/2026/find-a-team/shield5/?tab=project)

</div>
