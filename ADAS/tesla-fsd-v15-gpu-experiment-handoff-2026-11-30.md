# Reality View presentation and GPU inference handoff · November 30, 2026

## Start here tomorrow

The public [GPU experiment repository](https://github.com/LuThanhThien/novel-view-flow-lab) contains the reproducible inference commands, short GIFs and run records. Full MP4s stay in the laptop checkout under `/mnt/c/users/user/documents/code/novel-view-flow-lab/work`. The machine has an RTX 3050 Laptop GPU with 4 GiB VRAM.

- Stage 1 covers general novel-view synthesis. Count distinct author teams and model families. The user set a maximum of five families, with any number of experiments per family. Three were selected: FlashRender, ReCamMaster and Zero123++. All three families completed real GPU inference. FlashRender also produced an initial monocular PandaSet driving transfer. See the laptop handoff below for the output links.
- Stage 2 has a distinct deliverable: a long generated chase-camera video of a moving vehicle from multiple real cameras on one autonomous-driving sequence. The chosen flow-matching model is StreetNVS. The KITTI-360 preset uses two perspective cameras, two fisheyes, Velodyne LiDAR and a 321-pose trajectory. Three full-drive variants are complete. For the presentation open `work/kitti360-chase-dense/comparison.mp4`. Its 321 frames at 416 × 256 and 9.59 FPS cover 33.37 seconds of capture time, using four overlapping inference windows. The requested camera rises 4.5 m and stays 6.5 m behind the front camera. [Model](https://github.com/StreetNVS/StreetNVS) · [Dataset](https://www.cvlibs.net/datasets/kitti-360/documentation.php)
- Keep work inference-only. Continue posting progress in the chat and pushing scripts, manifests and short GIFs. Preserve full videos locally. The first presentable deck is still the presentation priority. [Technical Breakdown](https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/759890001/Tesla+FSD+v15+-+Technical+Breakdown) · [Presentation and experiment plan](https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/760217613/Tesla+FSD+v15+-+Presentation+Plan#Experiment-plan)

## Earlier history

Read the [November 25–29 transcript and deck brief](tesla-fsd-v15-conversation-2026-11-29.md) and the [November 30 handoff from the other agent](tesla-fsd-v15-conversation-2026-11-30.md). The conversation below continues the presentation and GPU experiment thread through the request to save this handoff. It records user messages and final replies. Historical local paths open on the laptop.

## November 30 conversation

### User

pull latest docs to see my today chat with another agent

### Assistant

Pulled `main` to `c200592` and read the [November 30 handoff](/mnt/c/users/user/documents/docs/ADAS/tesla-fsd-v15-conversation-2026-11-30.md). Your local edits are intact.

Today you finished the **v14 versus v15 display comparison** and the **Flow Matching introduction** in Confluence. You also collected two presentation clips: Reality View in traffic and an independent demo of a generated elevated viewpoint.

**Resume with MeanFlow.** Put the two noise-to-car diagrams side by side, explain local versus average velocity, and show the one-network-call benchmark. Then connect that idea back to how Reality View uses shared camera features and the previous generated view. That’s the next section for the first presentable deck.

### User

https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/759890001/Tesla+FSD+v15+-+Technical+Breakdown#Velocity-Field thid part the ball image alone does not show actual velocity field though. field maening like the whole space right? from that what visualization can we add to explain velocity field?

### Assistant

Yes. **At a fixed time, a velocity field gives a velocity vector at every position in the space you’re modeling.** The hill illustration shows the velocities one ball experiences along its path. To show the *field*, freeze time and show what velocity the ball would have at other positions, too.

I made a [slide-ready velocity field diagram](</mnt/c/users/user/documents/docs/CV/Velocity field at one instant.png>) to place directly after the hill image. The orange dot is the ball. Each arrow starts at a different possible position. Its direction shows which way the ball would move there, and its length shows how fast.

**What to say while pointing at it:** “Freeze time. At the orange dot, the ball would move up and right. Put it in the upper-left corner at that same instant, and it would move down and right. All those arrows together show the velocity field.”

Then bridge to Flow Matching in one sentence: **“Here, a position represents where the ball is. In Flow Matching, a position represents one possible image state, and its arrow tells us how the image would change over the next small step.”**

### User

open me that image

### Assistant

Opened the [velocity field diagram](</mnt/c/users/user/documents/docs/CV/Velocity field at one instant.png>) in your Windows image viewer.

### User

At constant velocity, x(t) = x(0) + vt. If the ball starts at zero, this simplifies to x(t) = vt.

When velocity can vary with position and time, dx(t)/dt = v(x(t), t). we need to explain what is x

### User

stop

### Assistant

Stopped before making any changes to Confluence.

### User

ok now update agiain, i just update some part of the confluence page

### Assistant

Updated the [Velocity Field section](https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/759890001/Tesla+FSD+v15+-+Technical+Breakdown#Velocity-Field) so it defines **x** before the first equation.

> Let **x** denote the ball’s position. **x(0)** is its starting position, and **x(t)** is its position at time *t*. For example, **x(2) = 3 m** means the ball is at the 3-meter mark after 2 seconds.

### User

*Attached image — noise-to-car trajectory with four local velocity arrows.*

for meanflow before the "MeanFlow" section iwant to use same image but draw the "average velocity" line start from x0 straight to x1

### Assistant

Added the diagram immediately before **“Why this leads to MeanFlow”** on the [Technical Breakdown page](https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/759890001/Tesla+FSD+v15+-+Technical+Breakdown#Inference-%C2%B7-Follow-the-arrows-from-fresh-noise).

The orange arrows show the **instantaneous velocities** along the curve. The new teal arrow goes straight from \(x_0\) to \(x_1\). Since the elapsed time is one unit, that displacement also represents the **average velocity**.

[Open the updated diagram](</mnt/c/users/user/documents/docs/CV/MeanFlow figures/03 - Local and average velocity.png>)

### User

now to part3, i want u to Part 3: Tesla Reality View with Conditional MeanFlow draw similar image like the link mentioned in that section

### User

but make it animated like actual show the flow how reality view are created

### User

ok show me local just now

### Assistant

Opened the [Reality View animation](</mnt/c/users/user/documents/docs/ADAS/Reality View - conditional MeanFlow.gif>) in Microsoft Edge. It loops through two chunks so you can see how the previous view gets noise, camera features guide generation, and the eight new frames play before the output feeds the next cycle. Playback is slowed for the presentation.

### User

can we make a kind of video so i can like go back to the position of it's going fastrr than my saying

### Assistant

Opened the [60-second Reality View video](</mnt/c/users/user/documents/docs/ADAS/Reality View - conditional MeanFlow.mp4>) in Edge. Click **Pause** whenever you want to explain a frame, or drag the timeline back to any stage.

| Time | Stage |
|---|---|
| 0:00 | Add noise to the previous view |
| 0:05 | Bring in the camera features |
| 0:11 | Generate the next view |
| 0:17 | Play the eight generated frames |
| 0:25 | Feed the output into the next cycle |

The second cycle starts at **0:30**, so you can show how one chunk becomes the starting point for the next.

### User

open me folder with that video

### Assistant

Opened the **ADAS** folder in Windows Explorer with [Reality View - conditional MeanFlow.mp4](</mnt/c/users/user/documents/docs/ADAS/Reality View - conditional MeanFlow.mp4>) selected.

### User

ok so far so good already, i think next few days is working on running actual experiment on GPU then if possible on the company NPU. ...  → Report performance + computation https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/760217613/Tesla+FSD+v15+-+Presentation+Plan#Experiment-plan this is my newly added plan. This is so exciting

### Assistant

I like that the first milestone is something you can **show and measure on the GPU**, even if the NPU port takes longer. Your plan has a clear order: reproduce a published novel-view synthesis + MeanFlow example, try the six-camera nuScenes data you used for SSR, then take the working model to the company NPU if feasible. [Experiment plan](https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/760217613/Tesla+FSD+v15+-+Presentation+Plan#Experiment-plan)

For the **first GPU run**, I’d aim for one slide with two things:

- **A clip** showing the input footage beside the generated elevated view. Start with the model authors’ example so you have a working reference before adapting the six-camera input.
- **A measurement row** with the GPU, resolution, precision, number of network calls (NFE), end-to-end latency per generated view or chunk, and peak GPU memory. If you report estimated FLOPs, label what the estimate covers.

That gives you a concrete question for the NPU run: **can we generate the same view at the same resolution and quality, and how does the latency change?** Keeping that first GPU clip as the reference will make the comparison much easier to explain.

### User

i have my local laptop here with the GPU. Can you create under code/ folder a new repo? using my LuThanhThien accoount doing researching on firt 1? a model that with mean-flow and novel view syunthesis no need autonomous driving yet running some real GPU exerpiment for inference for me generate actual outputs. remember only inference no trainig or evaluation. u can search on many appraoch as possible, first do the research first list out what are possible to run on my GPU. remember should better novel view synthesis and flow-matching, if there is a mean-flow is better.the research paper should be high ranked, or at least reprooductable with good quality. u can name this repo whatever u want, make it public and push to my git account periodically when do this task. u can take like 3-4 hours with this laptop as muych as u can

### User

oh at first make a history of our chat so farr put in docs and pushso tomorrow i can chat with another agent

## Laptop inference handoff

The public experiment repository is [LuThanhThien/novel-view-flow-lab](https://github.com/LuThanhThien/novel-view-flow-lab). Its README has the environment and commands for a fresh machine. The laptop checkout is at `/mnt/c/users/user/documents/code/novel-view-flow-lab`.

The follow-up requests were to make runs reproducible, keep full videos local, publish short GIFs, and finish a general novel-view example before trying an elevated driving view. For driving, prioritize MeanFlow or flow matching and use nuScenes or a comparable calibrated driving dataset. The user also asked for periodic updates in the chat and canceled the request to open a Windows player.

| Completed local inference | Where to pick up |
| --- | --- |
| FlashRender Stage 2, a coffee-cup orbit, 17 frames and four model calls | [GIF and run record](https://github.com/LuThanhThien/novel-view-flow-lab/tree/main/results/coffee-orbit) |
| FlashRender final Stage 3, an elevated camera on PandaSet, 17 frames and four model calls | [GIF and run record](https://github.com/LuThanhThien/novel-view-flow-lab/tree/main/results/pandaset-elevated) |
| FlashRender final Stage 3, a cat portrait orbit, 25 frames and four model calls | [GIF and run record](https://github.com/LuThanhThien/novel-view-flow-lab/tree/main/results/cat-orbit) |
| ReCamMaster, coffee arc-left, 9 frames at native 832 × 480, 100 denoiser calls | [GIF and run record](https://github.com/LuThanhThien/novel-view-flow-lab/tree/main/results/recam-coffee) |
| Zero123++ v1.1, one object photograph to 6 fixed viewpoints (256 × 256 each), 28 denoising steps | [GIF and run record](https://github.com/LuThanhThien/novel-view-flow-lab/tree/main/results/zero-coffee) |

Those five MP4s are under the experiment checkout at `work/<experiment>/generated.mp4`. Each run used the 4 GiB RTX 3050 Laptop GPU. On the driving clip, the left panel is the recorded front-camera footage, and the right panel is the generated target. The prescribed trajectory ends 3 m above the source camera, 2 m behind it and pitched down 20°. The angle is a camera command. PandaSet supplies no simultaneous recording from this virtual viewpoint.

The closest driving-specific public paper found is StreetNVS. It uses flow matching, surround cameras and sparse LiDAR. The authors release a Waymo bird’s-eye preset and recommend at least 64 GB VRAM for their 81-frame example. The initial PandaSet run used the front camera alone. The multiview StreetNVS experiment uses KITTI-360. [Paper](https://arxiv.org/html/2606.01590v2) · [Authors’ code](https://github.com/StreetNVS/StreetNVS)

The additional general models use pretrained implementations from other authors. The ReCamMaster result is heavily speckled. The six-view Zero123++ grid preserves the cup at some angles, with fragmented shapes at other angles. FlashRender’s coffee clip is the clearest short general demonstration. For the driving stage, the full input inspection video is already available in `work/kitti360-inputs.mp4`. It contains all four measured camera feeds and the projected LiDAR colors. This input can be shown before the neural result to explain the unobserved regions.


## First multiview driving run · December 1

The first 320 × 192 run is available in the experiment checkout at `work/kitti360-chase/comparison.mp4`. It shows the two perspective cameras, two side fisheyes and neural chase view together. The clean version is `work/kitti360-chase/generated.mp4`. Both files decoded successfully across all 321 frames. The recorded drive covers 273.3 m in 33.37 seconds. There are 65 measured four-camera and LiDAR times, and 321 measured vehicle poses. Full MP4s stay local. [Short GIF, run record and reproduction commands](https://github.com/LuThanhThien/novel-view-flow-lab#four-camera-driving-result)

The real laptop inference took 50 min 34 s with 40 StreetNVS flow-network calls and a 2,406 MiB PyTorch peak. The virtual viewpoint follows the road; the capture vehicle has no reliably visible generated body, and roadside textures stretch or disappear. KITTI-360 input data and its derived previews are CC BY-NC-SA 3.0. [Dataset and terms](https://huggingface.co/datasets/danny042/KITTI-360-fisheye)


## Final presentation clip and reproducible handoff

**Play `work/kitti360-chase-dense/comparison.mp4`** from the laptop checkout. Four real camera feeds appear on the left, with the 416 × 256 generated chase view on the right. The clean seekable output is `work/kitti360-chase-dense/generated.mp4`. The sequence runs at 9.59 FPS for 321 frames. Both MP4s were checked by decoding every frame and validating their recorded SHA-256 hashes. [GIF and run record](https://github.com/LuThanhThien/novel-view-flow-lab/tree/main/results/kitti360-chase-dense) · [Reproduction commands](https://github.com/LuThanhThien/novel-view-flow-lab#additional-inference-presets)

The final run used the pretrained StreetNVS flow-matching model, the two front and two side KITTI-360 cameras and real Velodyne sweeps. Up to four adjacent measured sweeps fill holes in the central projection. Observed input coverage rose from 43.9% to 75.4% on average. Four windows, each with 20 flow steps, took 38 min 31 s of model inference on the 4 GiB RTX 3050 Laptop GPU. Each of the 80 forwards batched both guidance predictions. Peak PyTorch GPU allocation was 2,751 MiB. The camera rises and follows bends, but the car body is absent, curbs can warp, and the road sometimes looks too narrow.

The other driving variant uses the same 33.37 seconds and measured geometry at 2.40 FPS (81 frames at 416 × 256 in one window). The extra Zero123++ run produced six 320 × 320 object views in 62.72 seconds. These experiments use the same model families as the earlier runs. No model training, quality benchmark or company NPU run was performed. [Lower-cadence driving GIF](https://github.com/LuThanhThien/novel-view-flow-lab/tree/main/results/kitti360-chase-detail) · [Native-size object GIF](https://github.com/LuThanhThien/novel-view-flow-lab/tree/main/results/zero-coffee-native)

For another agent, clone the public experiment repo and follow the README. Only short GIFs and run records are published. Full videos are regenerated locally, with weights and source data kept in a separate cache. A fresh checkout reproduced the expected driving input fingerprints using the cached dataset. Independently, the FlashRender coffee experiment produced byte-identical MP4, GIF and final PNG files when rerun from a clean clone on the same laptop.

## City chase experiment and conversation handoff · December 1

**Thien asked** for one more StreetNVS inference experiment in a city with more cars, pedestrians and sidewalks, a left view, and an explanation of its architecture and whether it was already the best choice. He requested a push to the experiment repository and this history, and authorized Windows sleep after completion.

**What to open.** In the laptop experiment checkout, play `work/kitti360-city-left/comparison.mp4` for four real camera views beside the generated chase view. The clean video is `work/kitti360-city-left/generated.mp4`. The public repository carries a short GIF, run parameters and commands to regenerate the full MP4s. [Short city GIF](https://github.com/LuThanhThien/novel-view-flow-lab/blob/4fc2a87b058ecd7f63b21e8375e3910d8c3cd45d/results/kitti360-city-left/preview.gif) · [Reproduce the city run](https://github.com/LuThanhThien/novel-view-flow-lab/tree/4fc2a87b058ecd7f63b21e8375e3910d8c3cd45d#city-street-with-a-left-offset-chase-camera)

**Which city scene.** KITTI-360 Karlsruhe drive `0010`, frames 3001–3321, covers 302.3 m in 33.34 s. A tram corridor runs past a transit shelter, shops, paved sidewalks and occupied and parked lanes. The 65 four-camera and Velodyne measurements come from the official archives, alongside 321 measured ego poses. Using KITTI-360’s labels, at least one annotated pedestrian center within 35 m projected into the front-left image at 37/65 city timestamps, versus 4/65 on the previous residential clip. For cars it was 63/65 versus 41/65. These are input-scene counts. [Dataset and annotation downloads](https://www.cvlibs.net/datasets/kitti-360/download.php)

**What the result shows.** We interpreted “left” as a 1.5 m leftward camera offset, with the previous 4.5 m rise, 6.5 m pullback and 24° downward pitch. Pause around 2 s to see the raised view behind the white car and the shelter in the recorded cameras. Around 13.5 s the lead car is still visible in the source and hard to identify in the synthesis. At 18.8 s, the recorded pedestrians and parked vehicles on the right become blurred in the elevated view. Use the side-by-side video to explain the difference between generating a plausible viewpoint and preserving individual road users.

**Architecture and model choice.** StreetNVS is the closest match among our completed runs for a long, multiview driving video. We have only run one driving-specific model with this sensor setup, so we cannot rank all public models by quality here. StreetNVS projects LiDAR into the requested cameras as color, depth and visibility. A video VAE encodes these signals and the surround images. A Wan 2.2 diffusion transformer uses Reference-Enhanced Camera Attention, with relative camera-ray encoding, to align reference and target features. It estimates velocity in video latent space across 20 flow-matching steps per window. The VAE decodes the result to RGB. FlashRender remains the separate MeanFlow demonstration. The StreetNVS authors report their own Waymo sparse-LiDAR comparisons in Table 1. [Architecture, Figure 3](https://arxiv.org/html/2606.01590v2#S3.F3) · [Authors’ comparison, Table 1](https://arxiv.org/html/2606.01590v2#S4.T1)

**Run and verification.** Four overlapping 81-frame windows yielded 321 distinct frames at 416 × 256 and 9.60 FPS. Inference including model loads took 23 min 44 s on the 4 GiB RTX 3050 Laptop GPU, with 2,751 MiB peak PyTorch allocation. Each of the 80 network forwards batched two guidance predictions. Both MP4s passed hash verification and a full frame decode. [Pinned run record](https://github.com/LuThanhThien/novel-view-flow-lab/blob/4fc2a87b058ecd7f63b21e8375e3910d8c3cd45d/results/kitti360-city-left/run.json)
