# Steven Yang

I’m a computer science graduate student at Columbia University focused on model training for physical AI. I build <ins>world models</ins> for robotics, develop <ins>computer vision</ins> systems for 3D reconstruction and use <ins>reinforcement learning</ins> to train autonomous driving policies.

Previously, I led three teams to build AI agents in Google Gemini using the Google Agent Development Kit ([ADK](https://adk.dev/)).

[Website](https://stevenybuilder.github.io/) · [LinkedIn](https://www.linkedin.com/in/stevenyang99) · [X](https://x.com/stevenyangt) · [Email](mailto:stevenybusiness@gmail.com)

### Selected projects

[BADAS 3.0](https://github.com/stevenybuilder/driving-rl) · Autonomous driving  
CUDA scoring sped up GRPO training rounds **12.4×**. All 204,876 scores matched the CPU reference within 6e-8.

[PhysicsNeMo](https://github.com/stevenybuilder/fluid-dynamics-wm) · Computational fluid dynamics<br>
My 3D latent grid cut temperature error by **46%** versus a UNet on 192 held-out server rooms.

[VGGT-1B](https://github.com/stevenybuilder/rgb-to-3d-asset) · 3D reconstruction  
Adapting VGGT’s camera head raised rotation accuracy within 30° from **68.9% to 82.7%** on held-out HO-Cap video.

[![From video to a 3D mesh. A strainer in the input video, its segmentation and the rotating reconstruction.](https://raw.githubusercontent.com/stevenybuilder/stevenybuilder/main/assets/strainer.gif)](https://stevenybuilder.github.io/#cube)
<sub>RGB input · Segmentation · 3D mesh &nbsp; [Interactive demo](https://stevenybuilder.github.io/#cube)</sub>

<details>
<summary>Benchmarks and code</summary>

- BADAS 3.0 · [GPU benchmark](https://stevenybuilder.github.io/driving-rl/#gpu) · [Driving policy](https://stevenybuilder.github.io/driving-rl/#open-loop)
- PhysicsNeMo · [CUDA kernels](https://github.com/stevenybuilder/fluid-dynamics-wm/tree/main/gpu) · [Simulations](https://stevenybuilder.github.io/latent-grid-cfd/)
- VGGT-1B · [Training code](https://github.com/stevenybuilder/vggt-object-tracking/tree/main/train) · [3D gallery](https://stevenybuilder.github.io/rgb-to-3d-asset/#gallery)

</details>

### Research papers

**CoRL 2026** · [MemJEPA](https://github.com/corl2026-memory/corl2026-memory.github.io/blob/main/papers/051.pdf) · Memory for Robot Foundation Models  
A recurrent world model tracked the robot when it disappeared from view. Success under occlusion rose from 13% to 78% across reaching, pushing and navigation.

**NeurIPS 2026** · [Second-Read Divergence](https://github.com/stevenybuilder/jepa_steering) · Long-Context Foundation Models  
A planner can predict the same next state and still choose a different action. I traced the discrepancy to how it rereads actions from memory.

More research · [Steering motion in V-JEPA 2](https://github.com/stevenybuilder/jepa_physics) · [Following instructions in π0.5](https://stevenybuilder.github.io/pick-it-up/)

### Background

I previously studied spatial navigation and memory in UC Irvine’s Stark Lab and taught sections of Stanford’s Probability for AI.

- Google DeepMind Hackathon · Best Use of DigitalOcean for [AI Meeting Autopilot](https://github.com/stevenybuilder/ai-meeting-autopilot), March 2026
- AI Valley Robotics & Hardware Hackathon · Convex Challenge Winner · Vision-guided ESP32 robotic arm, November 2025
