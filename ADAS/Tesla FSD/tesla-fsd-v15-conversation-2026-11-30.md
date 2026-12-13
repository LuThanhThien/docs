# Tesla FSD v15 · November 30 conversation handoff

Today we built the v14/v15 display comparison and the flow-matching introduction in the presentation’s Confluence page. **Resume with MeanFlow.** The audience has already seen how a generator follows a sequence of local velocity arrows. The next question is whether one prediction can cover a whole interval. [Technical Breakdown, Part 2][part2] · [November 29 handoff](tesla-fsd-v15-conversation-2026-11-29.md)

## Part 1 · What feeds the driving display?

| v14 driving visualization | v15 Reality View |
| --- | --- |
| Separate outputs describe lanes, vehicles and people. A graphics renderer draws lane lines and places stock 3D objects at the detected positions. Daniel Luedke illustrates the renderer at 0:32. [Video][luedke] | Features from recent camera frames leave the Universal Vision Encoder and fork. The driving branch produces steering and acceleration. The display generator uses the same features and the previous view with added noise to generate the next overhead frames. [Architecture note][musk] |

“Driving model” names the same **job** in both diagrams. Tesla reported an upgraded end-to-end driving network for v15. The public notes leave open which layers or weights carried over from v14. Tesla also reports lower compute for the new **visualization** without giving a percentage. [Side-by-side architecture diagram][part1] · [Tesla release notes][release]

## Part 2 · How to explain flow matching

1. **Start with distributions.** A fresh Gaussian noise sample can become a different handwritten digit on each run. The figure has three columns labeled *Gaussian noise*, *Generated digits* and *Training data digits*. Each has a schematic curve below it. The approximation sign sits between the two digit **curves**. Thien preferred this over a histogram or a comparison sign between individual digits. [Distribution figure][distribution]
2. **Introduce velocity with the rolling ball.** An arrow gives the ball’s direction and speed at its current position and time. For constant velocity, **x(t) = x(0) + vt**. Starting at zero gives **x(t) = vt**. When velocity varies, **dx(t)/dt = v(x(t), t)**. For generation, the whole image takes the role of the ball. [Ball illustration and equations][velocity]
3. **Train with the blue car.** Pick an independent noise image and a training image, choose a time, then mix them along a straight path. The network learns to predict the change from noise to image. The Expand works through one pixel channel: −0.4 to 0.8 gives a target velocity of 1.2. A prediction of 0.9 gives a squared error of 0.09. [Training and inference walkthrough][part2] · [Flow Matching paper](https://arxiv.org/abs/2210.02747)
4. **Generate from fresh noise.** The trained network predicts a local arrow, the solver takes a step, and the network predicts again. The sampling path can curve even when the training pairs use straight paths. The handwritten-digit animation makes those updates visible. [Sampling demo](https://github.com/iliailmer/tinyflow/blob/7dfef86204dc1402a32ee61fb0644ea96c432c6f/generation_mnist_3x3.gif)

The appendix answers “How do we calculate a visual data distribution?” with an observed frequency. Two neighboring center pixels were both bright in **4,728 of 10,000 MNIST test images (47.28%)**. Their separate brightness rates would predict **30.52%** under independence. That measures one spatial pattern. The appendix gives the threshold, coordinates, four counts and reproducible code. [Visual Data Distribution][appendix]

## Videos for the report

| Clip | What to show | Where to get it |
| --- | --- | --- |
| Tesla Reality View downtown · 25.5 s | An owner’s recording of the v15 display in traffic. | Attached to [AISW-1954][jira] as `Tesla-FSD-v15-Reality-View-downtown.mp4`. [Original post](https://x.com/niccruzpatane/status/2124354639399370872) |
| Generative Camera Dolly, real street · 2.1 s | The same moving scene from the original street camera and a generated elevated viewpoint. Use it to explain **novel view synthesis**. This is an independent research demo. | Attached to [AISW-1954][jira] as `generative-camera-dolly-real-street-elevated-view.mp4`. [Original MP4](https://gcd.cs.columbia.edu/media/real3a.mp4) |
| Generative Camera Dolly, segmentation · 2.1 s | A synthetic street scene beside the predicted per-pixel semantic categories from a new viewpoint. | [Original MP4](https://gcd.cs.columbia.edu/media/sem1a.mp4) · [Project page](https://gcd.cs.columbia.edu/) |

## Next session

- Use the same noise and car endpoints to introduce **average velocity over an interval**. Put the flow-matching and MeanFlow illustrations side by side. The worked comparison and one-network-call benchmark are already in the research notes. [MeanFlow notes][mean-notes] · [MeanFlow paper](https://arxiv.org/abs/2505.13447)
- For Part 3, map that intuition back to the noisy previous view and the shared camera features. Tesla’s account identifies a conditional mean-flow model. Its exact training objective and number of neural-network evaluations per display update remain open. [Musk’s description][musk]
- Keep the main explanation short, put calculations in Expands, cite claims with short links, and preserve unresolved Confluence comments.

One separate repository task also finished today. The FastOFT demo-app branch in `bos-semi/p2m` was rebased onto `develop` and force-pushed with a lease. The verified remote tip at the time was `51af9c6`.

[part1]: https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/759890001/Tesla+FSD+v15+-+Technical+Breakdown#Reality-View-Generator
[part2]: https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/759890001/Tesla+FSD+v15+-+Technical+Breakdown#Part-2%3A-Flow-match-and-Mean-flow-for-Generative-Modeling
[distribution]: https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/759890001/Tesla+FSD+v15+-+Technical+Breakdown#Generative-Modeling-as-Distribution-Transformation
[velocity]: https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/759890001/Tesla+FSD+v15+-+Technical+Breakdown#Velocity-Field
[appendix]: https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/759890001/Tesla+FSD+v15+-+Technical+Breakdown#Visual-Data-Distribution
[mean-notes]: https://bos-semi.atlassian.net/wiki/spaces/~712020787c4a9996e44f6c9a67bab1fcdb48ac/pages/759627858/Tesla+FSD+v15+-+Source+Notes#%5B3rdP%5D-MeanFlow-for-generative-task
[luedke]: https://teapawt.net/break_the_build/status/2124896492037267967#m
[musk]: https://x.com/elonmusk/status/2124458557525397780
[release]: https://x.com/TeslaSI/status/2124229673056113100
[jira]: https://bos-semi.atlassian.net/browse/AISW-1954
