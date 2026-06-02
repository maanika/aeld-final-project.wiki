# Overview

This project measures the performance of Embedded Linux for real-time audio processing
applications by implementing a low-latency guitar effects processor on a Raspberry Pi 5.

The system will capture audio from a guitar through a USB audio interface, process the
audio in real time using a custom audio engine written in C, and output the processed
audio back to the USB audio interface.

Hardware controls such as a push button and rotary encoder will be integrated using
Linux Device Tree Overlays and existing kernel subsystems.

The project will explore Embedded Linux system integration, ALSA audio programming,
real-time scheduling behaviour, and performace analysis under both standard Linux and
`PREEMPT_RT` configuration.

## Audio Engine

The audio engine is the core userspace application written in C.
Responsibilities include:

- Audio capture through ALSA
- Real-time audio processing
- Audio playback through ALSA
- Effect parameter management
- Hardware control integration

### Audio Effects

The initial implementation will provide a single overdrive/distortion effect.

## System Architecture

### Audio Path

```mermaid
flowchart LR

    Guitar[Guitar]
    Spark[USB Audio Interface]

    ALSA[ALSA]

    AudioEngine[Audio Engine]

    Effect[Overdrive DSP]

    Output[Speaker / Headphones]

    Guitar --> Spark
    Spark --> ALSA

    ALSA --> AudioEngine

    AudioEngine --> Effect
    Effect --> AudioEngine

    AudioEngine --> ALSA

    ALSA --> Spark
    Spark --> Output
```

### Control Path

```mermaid
flowchart LR

    PushButton[Push Button]
    Encoder[Rotary Encoder]

    DTS[Device Tree Overlay]

    InputSubsystem[Linux Input Subsystem]

    ControlApp[Control Logic]

    AudioEngine[Audio Engine]

    PushButton --> DTS
    Encoder --> DTS

    DTS --> InputSubsystem

    InputSubsystem --> ControlApp

    ControlApp --> AudioEngine
```

# Objectives

The primary objective of the project is to develop a low-latency real-time audio effects
processor on Embedded Linux.

The following secondary objectives for the project are as follows:

1. ALSA audio programming
2. Integrate hardware controls using Device Tree
3. Measure audio processing latency
4. Build a reproducible Buildroot-based embedded Linux system
5. Compare standard Linux versus `PREEMPT_RT` behaviour

# Target Build System
The project will use [Buildroot](https://buildroot.org/) as the build system.

# Hardware

1. Raspberry Pi 5 - Buildroot supports the [Pi5](https://github.com/buildroot/buildroot/tree/master/board/raspberrypi)

2. USB Audio Interface - I will be using a Positive Grid Spark GO for this project

3. A Push Button - Used to enable/disable the audio effect

4. Rotary Encoder - Used be to adjust the effect parameter

## Hardware Components

![Hardware Diagram](./assets/hardware_diagram.png)

# Open Source Projects Used

1. [Buildroot](https://buildroot.org/) - Used to build the root filesystem, configure packages and create deployable images.

2. [Raspberry Pi Linux Kernel](https://github.com/raspberrypi/linux) - Used as the baseline kernel for the project

3. [ALSA](https://github.com/alsa-project) - Used for audio programming

# Previously Discussed Content
1. Buildroot usage

# New Content
1. Device Tree Overlays
2. ALSA programming
3. Performance analysis on Linux

# Shared Material

No code resued from previous work

# Source Code Organization

Buildroot repository will be hosted at [aeld-final-project](https://github.com/maanika/aeld-final-project)

The audio engine application will be hosted at [embedded-audio-platform](https://github.com/maanika/embedded-audio-platform)

## Group Overview

This is an induvidual project

# Schedule Page

The schedule page is located [here](https://github.com/users/maanika/projects/2/views/1)

