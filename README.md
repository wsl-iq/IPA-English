# Articulatory Phonetics & Phonology

An interactive bilingual educational platform designed to help English
language students understand articulatory phonetics, speech organs,
places of articulation, English vowel sounds, and the International
Phonetic Alphabet (IPA).

The platform combines visual explanations, interactive anatomical
diagrams, pronunciation examples, vowel comparisons, and knowledge
assessments in one learning experience.

## Overview

Learning phonetics requires more than memorizing definitions and
symbols. Students need to understand how speech sounds are produced,
where they originate, and how they differ in pronunciation.

This project provides a visual and interactive learning environment with
educational explanations in Arabic and English, practical examples, and
interactive exercises.

## Features

### 1. Vocal Tract and Speech Organs

-   Introduction to the vocal tract and speech production.
-   Explanations of the oral and nasal cavities.
-   Interactive exploration of the main articulators.
-   Visual explanations of airflow during speech production.

### 2. Interactive Articulatory Organs

Explore the articulators through an interactive sagittal cross-section
diagram.

The platform covers:

-   Pharynx
-   Soft Palate (Velum)
-   Hard Palate
-   Tongue
-   Teeth
-   Lips

Additional interactive features include:

-   Selecting articulators from the diagram or navigation controls.
-   Viewing anatomical descriptions and phonetic information.
-   Exploring the five divisions of the tongue: tip, blade, front, back,
    and root.
-   Toggling the soft palate position to understand oral and nasal
    airflow.
-   Listening to pronunciation examples.

### 3. Places of Articulation

An educational reference covering:

-   Velar
-   Palatal
-   Dental
-   Bilabial
-   Labiodental

Each category includes phonetic symbols, an explanation of the
articulation mechanism, English examples, and audio playback.

### 4. Short and Long Vowels

Learn to distinguish short and long English vowel sounds.

Topics include:

-   Short vowel rules.
-   Long vowel rules.
-   IPA vowel length notation.
-   The length mark (ː).
-   Examples of English vowel sounds.

The platform provides six interactive word comparisons:

  Short / First Word   Long / Second Word
  -------------------- --------------------
  Cat                  Cake
  Jet                  Feet
  Fish                 Kite
  Ship                 Sheep
  Pull                 Pool
  Hat                  Heart

Each comparison provides phonetic transcriptions, explanations, relative
duration indicators, and audio playback.

### 5. Interactive IPA Vowel Quadrilateral

Explore English vowel positions through an interactive vowel chart.

Features include:

-   Visual representation of vowel positions.
-   Front, central, and back vowel classification.
-   Close, close-mid, open-mid, and open vowel positions.
-   Interactive IPA vowel symbols.
-   Individual vowel descriptions and examples.
-   Short and long vowel filters.
-   Audio demonstrations.

The chart includes 12 vowel representations: 7 short vowels and 5 long
vowels.

### 6. Interactive Knowledge Quiz

Test your understanding through an interactive multiple-choice
assessment.

Features include:

-   Multiple-choice questions.
-   Immediate answer feedback.
-   Correct and incorrect answer indicators.
-   Explanations for answers.
-   Score tracking.
-   Progress visualization.

The questions cover the educational topics presented throughout the
platform.

### 7. Audio and Pronunciation

The platform uses browser-based audio technologies for pronunciation
demonstrations.

-   **Web Audio API:** Generates formant-based sound demonstrations.
-   **Speech Synthesis API:** Provides spoken English word examples.
-   **Interactive controls:** Allow learners to play pronunciation
    samples.

Audio availability may depend on browser support, permissions, and
installed speech synthesis voices.

## Languages

The platform provides bilingual educational content:

-   **Arabic:** Explanations, instructions, and educational
    descriptions.
-   **English:** Phonetic terminology, IPA symbols, vocabulary, and
    pronunciation examples.

## Technology Stack

  Technology             Purpose
  ---------------------- -------------------------------------------------
  HTML5                  Page structure and content
  CSS3                   Layout, styling, and responsive design
  JavaScript (ES6+)      Interactive functionality and application logic
  SVG                    Interactive anatomical and phonetic diagrams
  Web Audio API          Audio synthesis and demonstrations
  Speech Synthesis API   Spoken word pronunciation
  Lucide Icons           Interface icons
  Google Fonts           Typography

## Design and User Experience

The interface focuses on readability and educational clarity.

-   Light visual theme.
-   Responsive layouts.
-   Bilingual typography.
-   Interactive visual elements.
-   Keyboard-accessible interactions.
-   Reduced-motion support.

## Getting Started

The project uses standard web technologies and does not require a
frontend framework or build system.

### Run Locally

1.  Clone the repository:

    ``` bash
    git clone https://github.com/USERNAME/REPOSITORY.git
    ```

2.  Navigate to the project directory:

    ``` bash
    cd REPOSITORY
    ```

3.  Open `index.html` in your browser.

Alternatively, start a local development server:

``` bash
python -m http.server 8000
```

Then open:

``` text
http://localhost:8000
```

## Browser Compatibility

Use a modern browser with support for:

-   JavaScript ES6+
-   SVG
-   Web Audio API
-   Speech Synthesis API
-   CSS Grid and Flexbox

Some audio features may behave differently depending on the browser and
available speech synthesis voices.

## Educational Purpose

This project is intended as a supplementary learning resource for
English language students, particularly those studying phonetics and
phonology.

It helps learners review theoretical concepts, explore speech production
visually, practice pronunciation, and assess their understanding through
interactive exercises.

## License

This project is provided for educational purposes. Add an appropriate
open-source license to the repository if you intend to distribute or
reuse the source code under specific licensing terms.

------------------------------------------------------------------------

**Developer:** Mohammed Al-Baqer

**Copyright © 2026, Inc. All rights reserved.**
