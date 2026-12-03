# Tesla FSD v15 · December 3 conversation handoff

Thien chose the **world simulator** for today’s meeting update. For the research experiment, the target is **one minute of a real drive seen from a virtual camera above and behind the car**. The priorities are image detail, correct placement of road users, and continuity through turns. Offline generation is acceptable. The architecture is open.

## Meeting update and video

Suggested meeting wording was “I added a short section on Tesla’s world simulator and a demo showing eight simulated camera views from the same drive. In the seminar, I’ll use the clip to explain how Tesla tests a sequence of FSD decisions in simulation.” Thien wanted to save the architecture details and GPU discussion for later. [World simulator section][world] · [Meeting comment][jira]

- **Problem — evaluating one action.** In recorded-video replay, FSD can choose to brake earlier than the recorded driver, but the next frame still shows the original drive. The replay lets us examine the choice at that moment.
- **Solution — evaluating successive actions.** The simulator predicts what the cameras would see after FSD brakes. FSD makes its next decision from that updated scene, so the effect of an earlier choice carries into the rest of the drive. [Tesla’s ICCV note][iccv]

The 1:16 clip shows eight synthetic camera views of the same drive. The Confluence section plays it through Tesla’s X post. For the meeting, open Jira comment 195180, where the actual file `tesla-world-simulator-camera-rollout.mp4` is now attached inline. The earlier upload attempt from chat could only supply the downloaded file. [Jira video][jira] · [Tesla demo][demo]

## Which papers should we reproduce?

We considered five public projects. **StreetNVS** was the first choice for reproducing the camera angle. Once Thien specified a continuous minute at high quality, **StreetCrafter** became the proposed first experiment because its authors document how to join generation windows. Four papers were saved in this repository. The working copies were downloaded to `/workspace/tesla-reality-view-papers/`.

| Paper | What we can reproduce or measure |
| --- | --- |
| [StreetCrafter](../StreetCrafter.pdf) | The diffusion model generates 25 frames at 1024 × 576 and uses five overlapping frames for longer trajectories. The authors also evaluated a dynamic Gaussian representation at 1600 × 1066 on Waymo. A continuous one-minute elevated drive is our proposed test. [Code and example scenes](https://github.com/zju3dv/street_crafter) |
| [StreetNVS](../StreetNVS.pdf) | The official Waymo example lets us set height, backward offset, and tilt. Its 81-frame run at 832 × 480 and 10 fps lasts about eight seconds. Use a low chase camera for the visual comparison. [Code and camera controls](https://github.com/StreetNVS/StreetNVS/blob/main/data_processing/README.md) |
| [SplatAD](../SplatAD.pdf) | Reconstruct a real drive from cameras and LiDAR, then render another camera path. The paper evaluated full-resolution images at held-out timestamps along the vehicle’s path. A raised camera introduces a separate question about unseen surfaces. [Code and PandaSet example](https://github.com/georghess/neurad-studio) |
| [Instant NuRec](../Instant-NuRec.pdf) | NVIDIA reports reconstruction of 10–20-second multi-camera logs. Its public racetrack video runs 30 seconds and includes a top-down view. The default CLI video uses a recorded camera, so a chase view takes an additional rendering step. [Code](https://github.com/NVIDIA/instant-nurec) · [Racetrack video](https://research.nvidia.com/labs/sil/projects/instant-nurec/assets/race-track.mp4) |

**Generative Camera Dolly** was the fifth reading. Its dashcam-to-elevated-view demo illustrates the desired perspective from one RGB video. The paper’s 14-frame, 384 × 256 setting made it a lower priority for this experiment. [Demo and paper](https://gcd.cs.columbia.edu/)

## Where to resume

1. **Review the existing StreetNVS result.** The earlier laptop handoff records a 33-second KITTI-360 city drive at 416 × 256. Around 13.5 s the lead car becomes hard to identify in the generated view. Around 18.8 s pedestrians and parked vehicles blur. Use those moments as examples of what the next method should improve. [Earlier GPU handoff](tesla-fsd-v15-gpu-experiment-handoff-2026-11-30.md) · [City run record](https://github.com/LuThanhThien/novel-view-flow-lab/blob/4fc2a87b058ecd7f63b21e8375e3910d8c3cd45d/results/kitti360-city-left/run.json)
2. **Test accuracy on a short drive.** Keep synchronized drone images out of the model inputs, render the drone’s actual camera poses, and compare lane edges, vehicle positions, and disappearing road users. MV² provides paired car and drone observations. [Benchmark](https://mv2-dataset.github.io/)
3. **Test continuity on one uninterrupted minute.** Use a continuous source drive with moving traffic and a turn. Inspect object identity and flicker across window boundaries. Report the native resolution and actual driving duration alongside the side-by-side video.

Today’s work covered the literature and experiment design. The five projects provide evidence for individual capabilities. A claim of Tesla-comparable fidelity would require matched scenes, camera poses, and reference images. The reviewed sources do not establish that comparison.

[world]: https://bos-semi.atlassian.net/wiki/x/UQBLLQ#Tesla-World-Simulation-Model
[jira]: https://bos-semi.atlassian.net/browse/AISW-1954?focusedCommentId=195180
[iccv]: https://x.com/aelluswamy/article/1981644831790379245
[demo]: https://x.com/Tesla/status/1982255564974641628
