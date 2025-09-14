# VisionWalk

A demo using LiquidAI's LFM2-VL-450M model to understand images and assist blind individuals in navigating their environment. The system analyzes images for potential obstacles and delivers the information via audio using the Bark text-to-speech model.

## Overview

This project demonstrates how lightweight AI models can be combined to create an assistive technology for visually impaired individuals. The system works in two stages:

1. **Image Understanding**: The LFM2-VL-450M model analyzes an uploaded image to identify potential obstacles and navigation challenges for a blind person.
2. **Audio Delivery**: The Bark model converts the textual analysis into spoken audio, providing real-time auditory feedback.

## Features

- **Lightweight Models**: Uses efficient models suitable for edge devices or mobile applications.
- **Image Analysis**: Identifies obstacles and navigation challenges in real-world environments.
- **Text-to-Speech**: Converts analysis results into spoken audio for user feedback.
- **Accessible Design**: Specifically designed to assist visually impaired users.

## Use Cases

1. **Navigation Assistance**: Help visually impaired individuals navigate unfamiliar environments by analyzing photos of walking paths.
2. **Obstacle Detection**: Identify potential hazards like construction barriers, low-hanging objects, or crowded areas.
3. **Accessible Technology**: Demonstrate how AI can be used to create affordable assistive devices for people with disabilities.
4. **Edge Computing**: Showcase the capabilities of running AI models on resource-constrained devices.

## Benefits of Using Lightweight Models

- **Low Resource Requirements**: Can run on mobile devices or edge hardware without requiring powerful GPUs.
- **Fast Inference**: Lightweight models typically provide faster response times, which is crucial for real-time applications.
- **Privacy**: Processing happens locally on the device, keeping user data private.
- **Accessibility**: Makes AI technology more accessible by reducing hardware requirements.
- **Cost-Effective**: Lower hardware requirements translate to more affordable solutions for end users.

## Requirements

- Python 3.x
- transformers library
- Pillow (PIL)
- PyTorch
- Google Colab (for file uploads and audio playback)

## Installation

```bash
pip install -U transformers pillow torch
```

## Usage

1. Run the notebook in Google Colab.
2. Upload an image of a walking path or environment.
3. The LFM2-VL-450M model will analyze the image and describe potential obstacles.
4. The Bark model will convert the analysis into spoken audio.

## Models Used

- **LFM2-VL-450M**: A lightweight vision-language model for image understanding.
- **Bark**: A lightweight text-to-speech model for generating audio.

## License

This project is open-source and available under the MIT License.