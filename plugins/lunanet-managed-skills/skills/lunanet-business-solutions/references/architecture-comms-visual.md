# HLD Pack — Communications, Visual, AV and Spatial

## Navigation
1 Communication Architecture
2 Visual / Display Architecture
3 AV Architecture
4 Real-Time 3D / Spatial / XR Architecture

## 1. Communication Architecture
**Trigger:** voice, SIP, UC, contact center, messaging or omnichannel capabilities are material.  
**HLD decisions:** channel/service composition; concurrency/capacity; number/identity/routing intent; media flow; provider/API/license constraints; CRM/ticketing integration; recording/history/audit; availability/fallback; security/privacy and support dependencies.  
**Excludes:** platform/device configuration and runtime integration → Engineering.

## 2. Visual / Display Architecture
**Trigger:** signage/display/interactive visual endpoints or content-distribution systems materially affect the solution.  
**HLD decisions:** display/signage/interactive topology; content delivery; endpoint/media-player/control/distribution class; connectivity; scheduling/remote management; monitoring; availability/lifecycle and physical dependencies.  
**Excludes:** artwork/content creation and detailed experience design; implementation/configuration.

## 3. AV Architecture
**Trigger:** audio/video, conferencing, switching/distribution, codec/media or room/system control is material.  
**HLD decisions:** A/V composition; signal-flow intent; conferencing/media services; switching/distribution; codec/media class; room/system/control dependencies; connectivity, latency, redundancy, monitoring and physical requirements.  
**Excludes:** detailed wiring/programming/DSP/control configuration → Engineering/qualified AV implementation.

## 4. Real-Time 3D / Spatial / XR Architecture
**Trigger:** real-time 3D, AR/VR/MR/XR, spatial computing, rendering/tracking or immersive streaming is material.  
**HLD decisions:** rendering architecture; tracking/sensing; device topology; content/runtime delivery; streaming/latency; spatial data; interaction-system dependencies; compute/GPU/network requirements; safety/operational constraints.  
**Excludes:** experience interaction design → Design & Product UIUX; engine/code/device runtime implementation → Engineering.

Each family output must capture target decisions, dependencies, technical cost/value drivers and acceptance intent at HLD depth.
