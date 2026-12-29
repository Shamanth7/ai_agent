# MultiModal AI (Inside The Scenes)


This module introduces **MultiModal AI**—explaining what modalities are, why text-only LLMs are limited, and how **Images, Documents, Audio, and Video** are converted into numbers under the hood so an LLM can understand them.

## 1. What Is MultiModal AI?

Until now, our workflows only sent **text** to an LLM, which converted that text into numbers (embeddings) and returned numbers that were converted back into text.

### The Five Human Senses Analogy

Humans do not rely on a single sense organ—we have **five sense organs** (eyes, ears, skin, tongue, and nose) to experience the world in different ways. **Modality** refers to the way or form in which something is experienced:

* You cannot tell whether an object is hard or soft, or hot or cold, just by smelling or looking at it—you must touch it.

* You cannot tell how something looks just by touching it—you must see it.

Similarly, restricting an LLM to text alone severely limits its capabilities. Modern AI systems (such as ChatGPT, Claude, and Gemini) support multiple input modalities: **Text**, **Images**, **Documents** (text PDFs and scanned images), **Audio**, and **Video**.

### The Core Principle: Everything Becomes Numbers

Just as the human brain only receives electrical signals regardless of whether you smell, eat, hear, or feel something, an LLM only understands **numbers**. Every modality—text, image, audio, or video—follows the same fundamental pipeline:

```text
[ Input Modality: Text / Image / Document / Audio / Video ]
                           │
                           ▼  (Modality-Specific Conversion)
                [ Numerical Representation ]
                           │
                           ▼
                       [  LLM  ]
                           │
                           ▼
               [ Final Output / Response ]
```

The entire engineering challenge of MultiModal AI lies in how each modality is converted into numbers and interpreted.

## 2. How Each Modality Works Under the Hood

### 1. Images (Pixels, RGB & Vision Encoders)

Computers do not have eyes and cannot see a photo the way humans do:

* **Pixels**: A computer divides an image (such as a `.jpg` photo) into a grid of tiny squares called pixels.

* **RGB Values**: Every pixel's color is defined by three numbers—Red, Green, and Blue (RGB)—each ranging from $0$ to $255$:

  * $(0, 0, 0)$ = Perfect Black

  * $(255, 255, 255)$ = Perfect White

  * All other colors lie in between based on their RGB mix.

* **Numerical Size**: A standard $224 \times 224$ image contains $224 \times 224 \times 3 = 150,528$ numerical values.

* **Vision Encoder**: These numbers are passed into a **Vision Encoder** (trained via reinforcement learning on crores of images to recognize objects, such as distinguishing a dog from a cat). The Vision Encoder outputs a textual description of what is happening in the image, which is then passed to the LLM (image classification / recognition).

### 2. Documents (Text Parsers, OCR & Vision Encoders)

Documents fall into two categories:

1. **Standard Digital Documents (`.pdf`, `.docx`)**: Text can be extracted directly with a parser and sent to the LLM.

2. **Scanned Documents, Handwritten Notes & Charts**:

   * **OCR (Optical Character Recognition)**: Scans an image and extracts all visible text.

   * **Where OCR Fails**: On visual documents like a sales bar chart (`2024: 30%`, `2025: 40%`, `2026: 20%`), OCR only outputs disconnected text (`30 2024 40 2025 20`), stripping away the visual meaning.

   * **Combined Approach**: Advanced AI models combine **OCR + Vision Encoding** so the model reads the text and understands spatial relationships (recognizing that the image is a sales chart showing percentages across years).

### 3. Audio (Air Vibrations, Speech Recognition & Spectrograms)

* **Sound as Numbers**: Speaking creates vibrations in the air. A microphone captures these air waves in real time and converts them into numbers—for example, a $16\text{ kHz}$ signal produces $16,000$ numbers per second representing how the air vibrates.

* **Speech Recognition**: Models trained on crores of audio samples (clapping, barking, laughing, speaking, crying) convert those numbers into text. Free tools like **Whisper** perform this audio-to-text transcription.

* **Capturing Tone with Spectrograms**: Plain transcription loses emotion—the exact same words (e.g., *"Hat pagal"*) can be said playfully or angrily. To capture tone, systems use a **Spectrogram** (a graph of Time vs. Frequency) that shows how pitch rises and falls over the audio clip, giving the LLM emotional and tonal context.

### 4. Video (Frames, Sampling & Temporal Learning)

In computer science, a video is not a separate data type—it is a collection of images (**frames**) displayed rapidly:

* **FPS (Frames Per Second)**: $30\text{ FPS}$ means $30$ images shown in $1$ second; $60\text{ FPS}$ means $60$ images per second (appearing smoother to the human eye).

* **Why Analyzing Every Frame Is Expensive**: A $10$-second video at $30\text{ FPS}$ contains $300$ images, and running a Vision Encoder on each image consumes thousands of tokens—quickly filling the context window and increasing cost.

* **Interval Sampling**: Models skip redundant frames by sampling at intervals (for example, analyzing every $10\text{th}$ frame to reduce $300$ images down to $30$).

* **Temporal Learning**: Instead of viewing frames in isolation, the model extracts the meaning of each sampled frame (e.g., $\text{hand down} \rightarrow \text{hand in the middle} \rightarrow \text{hand raised}$) and combines them sequentially to understand motion and action across time. Because of this heavy compute and token cost, platforms like ChatGPT and Claude restrict video length rather than accepting 1-hour or 3-hour movies.

## 3. Summary Table

| Modality | Raw Representation | Key Processing Technique | Output Passed / Used |
| :--- | :--- | :--- | :--- |
| **Text** | Words / Tokens | Embeddings (Numerical Arrays) | Numerical vectors to/from LLM |
| **Image** | Pixel Grid ($\text{RGB } 0\text{--}255$) | Vision Encoder | Visual description / context for LLM |
| **Document** | PDF / Scanned Image | Parser or OCR + Vision Encoder | Text + visual chart/layout context |
| **Audio** | Air vibrations ($\text{Hz}$ samples) | Speech Recognition (e.g., Whisper) + Spectrogram | Transcribed text + tone/frequency context |
| **Video** | Sequence of Image Frames ($\text{FPS}$) | Interval Sampling + Vision Encoder + Temporal Learning | Combined cross-frame action/meaning |

*(Note: Touch and smell are not part of standard LLM modalities, as touch applies to robotics.)*

## 4. Next Steps

In upcoming, these multimodal concepts will be brought together in a hands-on project combining multiple modalities.