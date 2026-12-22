---
layout: category
title: Keynote
---

**When:** Saturday, January 9, 2027, **09:15–10:25** (during the [workshop program]({{ '/category/program' | relative_url }}))

**Speaker:** Prof. Roberto Cavicchioli, University of Modena and Reggio Emilia, Italy

<img src="{{ '/assets/images/roberto-cavicchioli.jpg' | relative_url }}" alt="Prof. Roberto Cavicchioli" style="max-width: 220px; width: 100%; height: auto; border-radius: 6px;" />

## Cutting Latency Where It Counts: Ten Years of Time-Critical Mobility at the MASA Living Lab

### Abstract

Time-criticality is rarely a property of a single device; it is what survives a decade of architectural compromises. This keynote follows one urban living lab MASA (the Modena Automotive Smart Area) through ten years of attempts to cut latency in cooperative mobility, and argues that latency was never "reduced": it was moved.

The story starts with the H2020 CLASS project, when MASA cameras streamed native H.264 video with no edge device at all: the entire latency budget was consumed by video transport, with delays of at least 250 ms, and "real-time" meant, at best, a well-behaved local network. With 5G-META, inference moved to the edge and multi-access edge computing (MEC) entered the picture: video stopped travelling, and latency became a design choice rather than a physical tax. In the dAIEDGE era, the question shifted again, from milliseconds to models, energy and messaging infrastructure, as distributed AI at the edge forced us to measure efficiency, not just speed; the metadata itself was re-encoded: we adopted Protocol Buffers, replacing verbose JSON text with compact binary buffers to cut encoding and transmission cost.

Today, MASA feeds a digital twin with georeferenced occupancy metadata at 10 Hz over MQTT, 114 kbps per camera and less than 70 ms end-to-end, while new cameras, services and calibration routines keep the environment growing.

### Speaker bio

Roberto Cavicchioli is an Associate Professor of Computer Science at the Department of Communication and Economics, University of Modena and Reggio Emilia, Italy, and a member of the HiPeRT Lab. His research spans real-time systems, edge AI, digital twins and smart mobility, with a long-standing focus on measuring, rather than assuming, latency in deployed systems. He was unit leader for the University in the H2020 CLASS project, contributed to the 5G-META and dAIEDGE projects, and leads experiments at the MASA urban living lab in Modena. He holds a Ph.D. in Computer Science (2014) and serves as a reviewer and editor for several journals and conferences in real-time embedded systems and the Internet of Things.
