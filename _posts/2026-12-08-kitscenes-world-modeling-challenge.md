---
layout: post
title: "First place at the KITScenes LongTail World Modeling Challenge"
date: 2026-12-08
---

Team Lucifer AI won first place in the [KITScenes LongTail World Modeling Challenge](https://huggingface.co/spaces/KIT-MRT/KITScenes-LongTail-Challenge), held with the World Models in Physical AI workshop at NeurIPS 2026. For each of 400 rare driving scenes, an entry predicts the next 5 seconds of video on all six cameras, plus the path of the ego car.

Our final entry, lf020, reached perceptual quality (PQ) **100.00 in all seven categories**, ego-motion coherence (EMC) 0.97 and a tie-break (EMC × MMS) of **4.645, first of 55 entries**. Nine teams reached PQ 100.00, so the tie-break decided the ranking; the next best was 4.475.

No model was trained. All local work ran on one 24 GB GPU, and cloud runs (H200 on Hugging Face Jobs) cost about $80 in total.

<figure class="post-video" id="method-video">
  <video src="/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_method_video.mp4" poster="/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_method_video.webp" controls playsinline preload="metadata"></video>
  <figcaption>Method video (3 min 43 s, with narration). <a href="/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_method_video.mp4" download>Download (MP4, 27 MB)</a></figcaption>
</figure>

<figure class="post-video">
  <video src="/assets/posts/kitscenes-world-modeling/architecture.mp4" poster="/assets/posts/kitscenes-world-modeling/architecture.webp" controls muted loop playsinline preload="metadata"></video>
  <figcaption>The pipeline in 20 seconds: one planned path drives every camera.</figcaption>
</figure>

## How it works

Entries are ranked by PQ, the score of the OneAlign (Q-Align) rater, averaged over seven scenario categories such as heavy rain, snow, night and construction zones. Ties are broken by EMC, which asks whether the video moves the way the submitted path says, times the multi-maneuver score (MMS), which compares the path with an expert's.

- **One path drives every camera.** A rule-based planner extends the past path 5 s ahead with a damped constant-turn-rate-and-acceleration model and a cubic Hermite curve. That path is what we submit, and it also sets the camera poses for every video.
- **Front camera: generated.** Wan2.2-Fun-5B with camera control turns the last front frame into 5 s of video along the planned path, and the larger A14B model handles the weakest scenes. Real-ESRGAN sharpens every clip.
- **Other five cameras: warped.** Wan2.2 on the side cameras gave sharp but almost static video, which fails EMC. Instead we reproject the last frame along the same path, assuming a wall 40 m away.
- **One variant per clip.** Each of the 2,400 clips (400 scenes × 6 cameras) comes in several variants: seeds, upscaling and tone maps. A local copy of the official rater and an optical-flow motion check pick one: clear the quality bar by about 1 %, then keep the variant that moves with the path.

<figure class="post-video">
  <video src="/assets/posts/kitscenes-world-modeling/scene0000004_all6.mp4" poster="/assets/posts/kitscenes-world-modeling/scene0000004_all6.webp" controls muted loop playsinline preload="none"></video>
  <figcaption>Test scene 0000004 (intersection), all six cameras of the final entry. The front camera is generated; the other five are warped from the last input frame along the planned path.</figcaption>
</figure>

<figure class="post-video">
  <video src="/assets/posts/kitscenes-world-modeling/front_by_category.mp4" poster="/assets/posts/kitscenes-world-modeling/front_by_category.webp" controls muted loop playsinline preload="none"></video>
  <figcaption>One front clip per long-tail category: the median-rated test scene of each, not the best.</figcaption>
</figure>

## Our entries

All five entries share the same paths (MMS 4.78), so the differences come from the videos alone.

| Entry | What changed | PQ | EMC | Tie-break EMC × MMS |
| --- | --- | --- | --- | --- |
| #1 lf016 | All six cameras warped | 92.35 | 1.00 | 4.777 |
| #2 lf017 | Wan2.2 front cameras | 99.46 | 0.98 | 4.688 |
| #3 lf018 | Highest-rated variant of every clip | 100.00 | 0.31 | 1.466 |
| #4 lf020 | Quality bar first, then motion (final entry) | 100.00 | 0.97 | **4.645** |
| #5 lf019 | Scene-level variant of the lf020 choice | 100.00 | 0.93 | 4.448 |

Values from the final board of 5 December 2026. Ranking is by PQ first, so #1's higher tie-break did not count.

## What we learned

- **Quality and motion pull apart.** Entry #3 took the highest-rated variant of every clip and reached PQ 100, but EMC fell to 0.31: the top-rated clips had often stopped moving. With PQ capped at 100, the best strategy was to clear the bar by a small margin and spend the rest of the choice on motion.
- **Estimate every metric locally, early.** Our local EMC estimate, calibrated on three board results, came on the last day, after one entry had already lost most of its motion score.
- **The rater does not measure realism.** PQ needs no reference video. On validation scene 0000903 (heavy rain), plain Wan2.2 invented traffic and a town the real cameras never saw, yet the rater scored it above the real future on all six cameras (64.8 against 61.8). A single frozen frame rated 63.8.
- **The planner is the biggest gap.** Our MMS was the lowest of the nine teams at PQ 100 (4.78 against 5.00 to 6.84); our lead came from EMC.

<figure class="post-video">
  <video src="/assets/posts/kitscenes-world-modeling/real_vs_generated_front.mp4" poster="/assets/posts/kitscenes-world-modeling/real_vs_generated_front.webp" controls muted loop playsinline preload="none"></video>
  <figcaption>Validation scene 0000903 (heavy rain): Wan2.2's front camera (left) against the real future (right). The generated clip invents traffic the real cameras never saw.</figcaption>
</figure>

## Limits

- **Rater-driven selection.** We chose clips with the same rater that scores them, so PQ 100 measures agreement with OneAlign, not realism. In one snow scene, our front clip is clearer than the real one.
- **Warped side cameras.** Five of six cameras are reprojections of one frame. They show the ego motion, but nothing else in the scene moves.
- **Planner.** It ignores the driving instruction, and its forced first step (at least 0.55 m in the first 0.2 s) passes the official first-step check on slow starts: a quirk of the metric, not better driving.

## Technical report

*KIT World Modeling: First-place method, KITScenes LongTail World Modeling Challenge (NeurIPS 2026)* covers the challenge and its metrics, the planner, the front and side cameras, the selection rule, every entry, what did not work, checks against the real future, and suggestions for the metrics.

<div class="pdf-embed">
  <object data="/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_report.pdf#view=FitH" type="application/pdf" aria-label="Lucifer AI KITScenes technical report (PDF)">
    <p>Your browser can't show the PDF here. <a href="/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_report.pdf">Open the report (PDF, 9 pages)</a>.</p>
  </object>
</div>
<p class="pdf-actions">
  <a href="/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_report.pdf" target="_blank" rel="noopener">Open in a new tab</a>
  &middot;
  <a href="/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_report.pdf" download>Download PDF</a>
</p>

## Slides

The eight slides behind the method video, in their fuller version with our notes on next steps and limits.

<div class="pdf-embed">
  <object data="/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_slides.pdf#view=FitH" type="application/pdf" aria-label="Lucifer AI KITScenes slides (PDF)">
    <p>Your browser can't show the PDF here. <a href="/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_slides.pdf">Open the slides (PDF, 8 slides)</a>.</p>
  </object>
</div>
<p class="pdf-actions">
  <a href="/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_slides.pdf" target="_blank" rel="noopener">Open in a new tab</a>
  &middot;
  <a href="/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_slides.pdf" download>Download PDF</a>
</p>

Thanks to the KIT-MRT team for the KITScenes LongTail dataset and the challenge.

## Links

- [Method video (MP4, 3 min 43 s)](/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_method_video.mp4)
- [Technical report (PDF)](/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_report.pdf)
- [Slides (PDF)](/assets/posts/kitscenes-world-modeling/lucifer_ai_kitscenes_slides.pdf)
- [Code on GitHub](https://github.com/skr3178/kitscenes-longtail-world-model)
- [Submission and videos on Hugging Face](https://huggingface.co/datasets/sangramrout/kitscenes-longtail-lf020) (all 2,400 submitted clips, trajectories and per-clip choices)
- [Challenge page and leaderboard](https://huggingface.co/spaces/KIT-MRT/KITScenes-LongTail-Challenge)
- [KITScenes LongTail dataset paper](https://arxiv.org/abs/2603.23607)
