# Steven Yang

I’m a computer science graduate student at Columbia University focused on model training for physical AI. I build [world models for robotics](https://github.com/corl2026-memory/corl2026-memory.github.io/blob/main/papers/051.pdf), develop [computer vision systems for 3D reconstruction](https://stevenybuilder.github.io/rgb-to-3d-asset/) and use [reinforcement learning to train autonomous driving policies](https://stevenybuilder.github.io/driving-rl/).

At Experian, I led three engineering teams that built AI agents with Google Gemini to explain which factors affected a person’s credit score.

| Project | What I built | Results |
| :--- | :--- | :--- |
| [**BADAS 3.0**](https://github.com/stevenybuilder/driving-rl) | Sped up GRPO training **12.4× per round** by scoring trajectories in CUDA. All 204,876 scores matched the CPU reference within 6e-8. | [GPU benchmark](https://stevenybuilder.github.io/driving-rl/#gpu) · [Driving policy](https://stevenybuilder.github.io/driving-rl/#open-loop) |
| [**PhysicsNeMo**](https://github.com/stevenybuilder/fluid-dynamics-wm) | Trained a 3D latent grid to predict airflow and temperature. **46% lower temperature error** than a UNet on 192 held-out server rooms. | [CUDA kernels](https://github.com/stevenybuilder/fluid-dynamics-wm/tree/main/gpu) · [Simulations](https://stevenybuilder.github.io/latent-grid-cfd/) |
| [**VGGT-1B**](https://github.com/stevenybuilder/rgb-to-3d-asset) | Repurposed a camera pose model to track object rotation. The share of frames within 30° rose from **68.9% to 82.7%** on held-out HO-Cap video. | [Training code](https://github.com/stevenybuilder/vggt-object-tracking/tree/main/train) · [3D gallery](https://stevenybuilder.github.io/rgb-to-3d-asset/#gallery) |

[![A paddle in the original video, hand and object masks, and the textured 3D reconstruction.](https://raw.githubusercontent.com/stevenybuilder/rgb-to-3d-asset/main/assets/media/teaser.jpg)](https://stevenybuilder.github.io/rgb-to-3d-asset/#gallery)

*From left to right, the input video, hand and object masks, and the reconstructed mesh. [Explore the reconstructions →](https://stevenybuilder.github.io/rgb-to-3d-asset/)*

## Research papers

**CoRL 2026** · *MemJEPA* · [Paper repository](https://github.com/corl2026-memory/corl2026-memory.github.io/blob/main/papers/051.pdf)  
Memory for Robot Foundation Models. I trained a recurrent world model to predict a robot’s state when it disappears from view. Success under occlusion rose from 13% to 78% across reaching, pushing and navigation.

**NeurIPS 2026** · *Second-Read Divergence* · [Code and results](https://github.com/stevenybuilder/jepa_steering)  
Long-Context Foundation Models. A planner can predict the same next state and still choose a different action. I traced the discrepancy to how it rereads actions from memory.

More research · [Steering motion in V-JEPA 2](https://github.com/stevenybuilder/jepa_physics) · [Following instructions in π0.5](https://stevenybuilder.github.io/pick-it-up/)

I previously studied spatial navigation and memory in UC Irvine’s Stark Lab and taught sections of Stanford’s Probability for AI.

**Hackathon wins**

- **Google DeepMind Hackathon** · Best Use of DigitalOcean for [AI Meeting Autopilot](https://github.com/stevenybuilder/ai-meeting-autopilot), March 2026
- **AI Valley Robotics & Hardware Hackathon** · Best Use of Convex for an ESP32 project, November 2025

[Writing](https://stevenybuilder.github.io/) · [LinkedIn](https://www.linkedin.com/in/stevenyang99) · [X](https://x.com/stevenytechs) · [Email](mailto:stevenybusiness@gmail.com)
