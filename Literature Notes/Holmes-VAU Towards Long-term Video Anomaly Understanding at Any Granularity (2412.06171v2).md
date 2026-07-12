---
paper id: 2412.06171v2
title: "Holmes-VAU: Towards Long-term Video Anomaly Understanding at Any Granularity"
authors: [Huaxin Zhang, Xiaohao Xu, Xiang Wang, Jialong Zuo, Xiaonan Huang, Changxin Gao, Shanjun Zhang, Li Yu, Nong Sang]
publication date: 2024-12-09T03:05
abstract: "How can we enable models to comprehend video anomalies occurring over varying temporal scales and contexts? Traditional Video Anomaly Understanding (VAU) methods focus on frame-level anomaly prediction, often missing the interpretability of complex and diverse real-world anomalies. Recent multimodal approaches leverage visual and textual data but lack hierarchical annotations that capture both short-term and long-term anomalies. To address this challenge, we introduce HIVAU-70k, a large-scale benchmark for hierarchical video anomaly understanding across any granularity. We develop a semi-automated annotation engine that efficiently scales high-quality annotations by combining manual video segmentation with recursive free-text annotation using large language models (LLMs). This results in over 70,000 multi-granular annotations organized at clip-level, event-level, and video-level segments. For efficient anomaly detection in long videos, we propose the Anomaly-focused Temporal Sampler (ATS). ATS integrates an anomaly scorer with a density-aware sampler to adaptively select frames based on anomaly scores, ensuring that the multimodal LLM concentrates on anomaly-rich regions, which significantly enhances both efficiency and accuracy. Extensive experiments demonstrate that our hierarchical instruction data markedly improves anomaly comprehension. The integrated ATS and visual-language model outperform traditional methods in processing long videos. Our benchmark and model are publicly available at https://github.com/pipixin321/HolmesVAU."
comments: Accepted by CVPR2025
pdf: "[[Assets/Holmes-VAU Towards Long-term Video Anomaly Understanding at Any Granularity (2412.06171v2).pdf]]"
url: https://arxiv.org/abs/2412.06171v2
tags: []
---

---

## TL;DR
Holmes-VAU makes a multimodal LLM *understand* (not just score) video anomalies across short-to-long time scales by (a) building a hierarchical instruction dataset and (b) feeding the LLM only the anomaly-rich frames via a learned sampler.

- **Problem:** traditional Video Anomaly Detection (VAD) only outputs a per-frame anomaly *score* with no explanation, and existing multimodal datasets annotate at a single temporal granularity — so models can't reason about anomalies that span from a single frame (explosion) to minutes (theft, arson).
- **What they did:** an LLM-assisted "data engine" produces **HIVAU-70k** (70k+ instruction annotations at clip/event/video levels), and the **Holmes-VAU** model pairs an **Anomaly-focused Temporal Sampler (ATS)** with an InternVL2 VLM (LoRA-tuned) so only the highest-anomaly frames reach the LLM.
- **Result:** SOTA detection (87.68 AP on XD-Violence, 88.96 AUC on UCF-Crime) *and* far better reasoning text than 7–8B MLLMs, using only a **2B** model — plus lower latency than uniform sampling at equal frame budget.

## Problem & Motivation
The gap is **temporal-granularity + explainability**, together. Classic VAD (RTFM, UR-DMU, MGFN, etc.) frames the task as: assign every frame an anomaly score, threshold, done. That is a closed-set, non-interpretable pipeline — it tells you *when* something is off but never *what* or *why*, which is useless for the open-world diversity of real surveillance/violence footage. The newer multimodal wave (CLIP-based prompting, and LLM/VLM approaches) adds language, but the paper's key observation is that every existing anomaly-understanding dataset annotates at **one** temporal level: clip-level dense captions (e.g. CUVA-style) *or* video-level instructions (e.g. Holmes-VAD, HAWK). A single level can't cover both a transient anomaly visible in one frame (explosion, fight) and a sustained event that only makes sense over long context (theft, arson) — the annotation structure itself limits what the model can learn to reason about.

**Why prior work fails, concretely:**
- **Non-explainable VAD** (RTFM, UR-DMU, VadCLIP): strong scores, zero explanation.
- **LAVAD** (the training-free LLM-over-captions baseline that already has a note in this vault): explainable, but *training-free* means the LLM has no injected anomaly knowledge, so it underperforms on detection (62.01 AP / 80.28 AUC vs. Holmes-VAU's 87.68 / 88.96).
- **General MLLMs** (Video-ChatGPT, Video-LLaMA, Video-LLaVA, QwenVL2, InternVL2): decent clip-level perception but weak event/video-level anomaly reasoning because they never trained on real anomaly data.
- **Frame sampling** for long video is a forced choice: uniform sampling misses the crucial anomaly frames; dense/window sampling (LAVAD) is redundant and expensive.

**Why it matters now:** surveillance, violent-content moderation, and autonomous driving all need systems that both localize *and* justify anomalies over arbitrary durations — and VLMs finally make the "justify" part feasible if you give them the right data and don't drown them in irrelevant frames.

## Method
**In plain language.** Holmes-VAU has two halves. The first is a **data engine** (Figure 2) that builds hierarchical training data without hand-writing every annotation: humans mark the temporal boundaries of each anomaly event and split it into clips; a video-caption model (LLaVA-Next-Video, plus the manually-annotated UCA captions for UCF-Crime) captions each clip; then a text-only **LLM (Llama-3)** recursively summarizes clip captions into *event* summaries and event summaries into a *video* summary — each summary structured as **Judgment** (is it anomalous, and which class), **Description** (what happens), and **Analysis** (why it's anomalous). The ground-truth anomaly class label is injected into the LLM prompt to keep summaries reliable, and humans review/correct at the end. Turning these free-text annotations into `{Q: instruction, A: response}` pairs yields **HIVAU-70k**.

The second half is the **model** (Figure 4). Video frames → frozen InternVL2 visual encoder → the **Anomaly-focused Temporal Sampler (ATS)** picks which frames the LLM actually sees → projector → LLM (LoRA-tuned) generates the anomaly explanation. ATS is the core trick: rather than uniformly sampling frames, it samples *more densely where anomalies are*.

**Key innovations:**
1. **HIVAU-70k — hierarchical, multi-granularity anomaly instruction data.** 70k+ annotations at three levels (clip / event / video), built from UCF-Crime + XD-Violence via the recursive LLM data engine (5,443 videos → 11,076 events → 55,806 clips; the decoupling took 5 annotators ~20 hours). Clip level = perception (captions only, since short clips can't support anomaly analysis); event & video levels = reasoning (Judgment/Description/Analysis). This is what lets one model span transient and sustained anomalies — and the paper's central empirical claim is that this *hierarchy* is what drives reasoning quality.
2. **Anomaly-focused Temporal Sampler (ATS).** An **anomaly scorer** ϕ_s (a lightweight UR-DMU-style VAD head on the frozen CLS tokens) produces a per-frame score; a **density-aware sampler** treats the score sequence as a probability mass function, takes its cumulative sum `S_cumsum`, uniformly samples N points along the *cumulative* axis, and maps them back to frame indices. Effect: high-anomaly regions get more frames, low regions fewer — so a fixed budget of N frames concentrates on the anomaly. A temperature τ (default 0.1) controls how uniform vs. peaked the sampling is. This gives the accuracy of focusing on anomalies without the latency of processing all frames.
3. **Efficient two-stage training on a small (2B) backbone.** Stage 1 trains the anomaly scorer with frame-level BCE supervision (Eq. 5) — notably this is *supervised* frame labels from HIVAU-70k, stronger than the weak/unsupervised signals prior VAD used. Stage 2 freezes the scorer and LoRA-tunes (r=64, α=128) the InternVL2-2B LLM on all instruction data. LoRA rank is deliberately capped at 64 because larger r improves VAU but *degrades* general video ability (measured on Video-MME).

**Key figure — Figure 4** (the model pipeline). Shows video frames encoded to visual tokens, the ATS block (anomaly scorer → anomaly distribution → density-aware sampler → cumulative-sum `S_cumsum` → sampled frame indices), token selection & flattening, projection, and the LoRA-tuned LLM consuming selected visual tokens + the text prompt to emit the anomaly description. The takeaway the figure encodes: the LLM never sees all frames — a learned anomaly signal decides its input.

**Core math:**
- *Cumulative-sum sampling (Eq. 2):* `S_cumsum(t) = Σ_{i=1}^{t} (s_i + τ)`, where `s_i` is frame i's anomaly score and τ controls uniformity. Uniformly sampling N points on the `S_cumsum` axis and inverting back to frame indices yields the anomaly-weighted frame set G.
- *Anomaly-scorer loss (Eq. 5):* frame-level binary cross-entropy `L_AS = −Σ_i [ŷ_i log s_i + (1−ŷ_i) log(1−s_i)]` against frame labels ŷ.

**Glossary:** *VAU/VAD* = Video Anomaly Understanding / Detection. *Granularity* = temporal scale of annotation (clip ≈ seconds, event ≈ tens of seconds, video ≈ whole clip). *ATS* = Anomaly-focused Temporal Sampler. *Anomaly scorer* = small per-frame VAD network on CLS tokens. *Density-aware sampler* = the cumulative-sum inversion that biases sampling toward high-score regions. *LoRA* = low-rank adapters for cheap LLM fine-tuning; *r* = adapter rank (capacity). *AUC/AP* = detection metrics (area under ROC / precision-recall). *BLEU/CIDEr/METEOR/ROUGE* = text-generation quality metrics vs. ground-truth reasoning text. *UCA* = a pre-existing manual caption set for UCF-Crime, reused here.

## Experiments & Results
**Datasets:** built on **UCF-Crime** (1,900 untrimmed surveillance videos, 128h, 13 anomaly classes) and **XD-Violence** (4,754 videos, 217h, 6 classes, from surveillance/movies/car-cams/games). HIVAU-70k reorganizes these into 70k+ hierarchical instructions; the reasoning **test set** is 3,300 annotator-reviewed samples (2,200 clip / 732 event / 398 video).

**Metrics:** *Detection* — AUC (UCF-Crime), AP (XD-Violence), evaluated at video level. *Reasoning* — BLEU (cumulative 1–4), CIDEr, METEOR, ROUGE against ground-truth text, reported separately at clip (C) / event (E) / video (V) levels. *Efficiency* — latency to first token.

**Baselines:** detection vs. semi-/un-/weakly-supervised VAD (Conv-AE, GODS, RTFM, MSL, S3R, MGFN, UR-DMU, CLIP-TSA, VadCLIP) plus explainable multimodal (Zero-Shot CLIP, LLaVA-1.5, LAVAD); reasoning vs. general MLLMs (Video-ChatGPT, Video-LLaMA, Video-LLaVA, LLaVA-Next-Video, QwenVL2 7B, InternVL2 8B).

**Headline detection results (Table 1):**

| Method | Backbone | XD-Violence AP % | UCF-Crime AUC % |
|---|---|---|---|
| UR-DMU (AAAI'23) | I3D | 81.66 | 86.97 |
| VadCLIP (AAAI'24) | ViT | 84.51 | 88.02 |
| LAVAD (CVPR'24, training-free) | ViT | 62.01 | 80.28 |
| **Holmes-VAU (Ours)** | ViT | **87.68** | **88.96** |

Holmes-VAU beats the best prior non-explainable VAD (VadCLIP) by **+3.17 AP** on XD-Violence and **+0.94 AUC** on UCF-Crime, while *also* being explainable — something none of the score-only methods offer, and far ahead of the explainable LAVAD baseline.

**Headline reasoning results (Table 2, video-level shown):** Holmes-VAU (2B) vs. the best general MLLM (InternVL2-8B) — BLEU 0.566 vs 0.145, CIDEr 1.437 vs 0.035, ROUGE 0.355 vs 0.122. The gaps are large (often 4–40×), and Holmes-VAU is ¼ the size. The authors attribute this entirely to anomaly-specific instruction tuning; general MLLMs simply never learned anomaly reasoning.

**Ablations:**
- *Hierarchical instruction data (Table 3):* training on all three levels (C+E+V) gives the best or near-best at every level (video CIDEr 1.437). Any single level is weak on the others; each level mainly lifts its own granularity (clip data → perception, event data → judgment, video data → long-span analysis). This is the paper's most important ablation — it justifies the whole hierarchy.
- *Sampler (Table 4):* at every frame budget (8/16/32), **ATS > Uniform > Top-K** on both BLEU and CIDEr. At N=16, ATS 0.566 BLEU / 1.437 CIDEr vs Uniform 0.511 / 1.345. Top-K (just the highest-score frames) underperforms because it over-focuses locally and loses context. Latency scales with N (244ms@8 → 566ms@16 → 1402ms@32); they pick N=16 as the efficiency/quality knee.
- *LoRA rank (Figure 6):* raising r adapts better to VAU but hurts general Video-MME performance; r=64 is the compromise.

**Trade-offs:** the whole design trades *frame budget* for *placement* — ATS spends the same N frames but on the right ones, so it buys accuracy without extra latency vs. uniform. Using a 2B backbone (vs 7–8B baselines) trades raw capacity for domain-tuned data and wins on this task, though presumably at some cost to open-domain generality (hence the LoRA-rank caution).

## Limitations & Critique
**Admitted by the authors:** essentially none — there is no dedicated limitations section, and the conclusion is uniformly positive. The one self-imposed constraint they surface is the LoRA-rank trade-off (too much adaptation erodes general video ability), which implicitly concedes the model is specializing away from general competence.

**Reviewer-style observations:**
- **The data engine leans on other models, so quality is bounded by them.** Clip captions come from LLaVA-Next-Video and the summaries from Llama-3; both can hallucinate, and the "recursive summarization" can compound errors upward from clip → event → video. Human review mitigates but the paper doesn't quantify residual error rates. So HIVAU-70k is partly a distillation of LLaVA-Next-Video + Llama-3 priors (cf. the same critique made of ShareGPT4V in [[Molmo and PixMo Open Weights and Open Data for State-of-the-Art Vision-Language Models]]).
- **Reasoning is evaluated only with n-gram overlap metrics** (BLEU/CIDEr/METEOR/ROUGE) against a *single* LLM-generated-then-human-checked reference. These metrics reward surface text similarity, not factual correctness of the anomaly analysis — a fluent wrong explanation and a correct paraphrase can score similarly. No human preference eval, no hallucination rate, no error bars/seeds.
- **Detection comparison may be slightly favorable.** Holmes-VAU's scorer is trained with *frame-level supervision* from HIVAU-70k, whereas many baselines are weakly-supervised (video-level labels only). The +3 AP could partly reflect a stronger label regime rather than a better method — the paper frames this as an advantage ("more accurate supervision") but it complicates a like-for-like read.
- **Test set overlaps the training source datasets** (UCF-Crime/XD-Violence splits). Strong in-distribution numbers; cross-dataset / truly open-world generalization isn't tested.
- **Reproducibility is good:** code + benchmark released (github.com/pipixin321/HolmesVAU), hyperparameters and hardware (2×A100) given. CVPR 2025 accepted.

## Relevance & Action Items
**Connection.** This is squarely in the video-anomaly space and directly builds on / competes with [[Harnessing Large Language Models for Training-free Video Anomaly Detection]] (LAVAD) — which is the *training-free* captions-then-LLM approach, and appears as a baseline that Holmes-VAU beats decisively on detection (62.01 → 87.68 AP). If your work is on VLM/LLM-based VAD, these two papers are the natural pair: LAVAD = zero-training, explainable-but-weaker; Holmes-VAU = instruction-tuned, stronger-but-needs-data. The **ATS** idea (use a cheap anomaly scorer to decide which frames the expensive LLM sees) is a reusable component you could bolt onto a LAVAD-style pipeline to cut its redundant dense sampling. Separately, [[Molmo and PixMo Open Weights and Open Data for State-of-the-Art Vision-Language Models]] offers an open, grounded captioner that could replace LLaVA-Next-Video in Holmes-VAU's data engine (and Molmo's pointing could add spatial localization the current pipeline lacks).

**Action items:**
- [ ] Clone github.com/pipixin321/HolmesVAU and reproduce Table 1 detection numbers on UCF-Crime to sanity-check the frame-supervision claim.
- [ ] Try ATS as a drop-in frame selector in front of a LAVAD-style captioner and measure latency/accuracy vs. LAVAD's dense sampling.
- [ ] Inspect HIVAU-70k annotation quality on a sample — estimate the hallucination rate the paper doesn't report.
- [ ] Consider a stronger reasoning eval (LLM-as-judge or human preference) since BLEU/CIDEr under-measure factual correctness.

## Open Questions
- Unclear in paper: how much error the recursive clip→event→video summarization introduces, and how the ~20h/5-annotator review actually caught it — no residual-error quantification.
- Unclear in paper: exact prompts for the LLM data engine and the anomaly-class-label injection (deferred to appendix) — central to reproducing HIVAU-70k.
- Unclear to me: whether the anomaly scorer's frame-level supervision gives Holmes-VAU an unfair edge over weakly-supervised baselines in Table 1, and how it would compare under matched supervision.
- How well does ATS+Holmes-VAU transfer to anomaly types/domains absent from UCF-Crime/XD-Violence (industrial, medical, non-surveillance)?

## Read Next
- [[Harnessing Large Language Models for Training-free Video Anomaly Detection]] — LAVAD (Zanella et al., CVPR 2024, arXiv:2404.01014); the direct explainable-VAD baseline Holmes-VAU beats, and the training-free counterpoint to this paper's instruction-tuned approach.
- [[UR-DMU Dual Memory Units with Uncertainty Regulation for Weakly Supervised Video Anomaly Detection]] — UR-DMU (Zhou et al., AAAI 2023, arXiv:2302.05160); the VAD architecture Holmes-VAU borrows for its anomaly scorer, and a top score-only baseline.
- [[InternVL2 / How Far Are We to GPT-4V]] — InternVL (Chen et al., 2023–24, arXiv:2312.14238); the frozen visual encoder + LLM backbone Holmes-VAU fine-tunes, so its capabilities bound Holmes-VAU's ceiling.

---

# 🇹🇭 บันทึกฉบับภาษาไทย (Thai Memo)

> เนื้อหาเดียวกับ memo ภาษาอังกฤษด้านบน แต่เรียบเรียงเป็นภาษาไทย โดยคงศัพท์เทคนิคและชื่อเฉพาะไว้เป็นภาษาอังกฤษเพื่อความแม่นยำ

## สรุปสั้น (TL;DR)
Holmes-VAU ทำให้ multimodal LLM *เข้าใจ* (ไม่ใช่แค่ให้คะแนน) ความผิดปกติในวิดีโอข้ามช่วงเวลาสั้น-ยาว ด้วยการ (ก) สร้างชุดข้อมูล instruction แบบลำดับชั้น (hierarchical) และ (ข) ป้อนเฉพาะเฟรมที่มีความผิดปกติเข้มข้นให้ LLM ผ่าน sampler ที่เรียนรู้มา

- **ปัญหา:** Video Anomaly Detection (VAD) แบบเดิมให้แค่ *คะแนน* ความผิดปกติต่อเฟรมโดยไม่มีคำอธิบาย และชุดข้อมูล multimodal ที่มีอยู่ก็กำกับที่ granularity เดียว — โมเดลจึงให้เหตุผลกับความผิดปกติที่กินเวลาตั้งแต่เฟรมเดียว (ระเบิด) ไปจนถึงหลายนาที (ขโมย, วางเพลิง) ไม่ได้
- **สิ่งที่เขาทำ:** "data engine" ที่ใช้ LLM ช่วย สร้าง **HIVAU-70k** (annotation แบบ instruction กว่า 70k ที่ระดับ clip/event/video) และโมเดล **Holmes-VAU** จับคู่ **Anomaly-focused Temporal Sampler (ATS)** กับ VLM ตัว InternVL2 (จูนด้วย LoRA) เพื่อให้เฉพาะเฟรมที่ผิดปกติที่สุดไปถึง LLM
- **ผลลัพธ์:** detection ระดับ SOTA (87.68 AP บน XD-Violence, 88.96 AUC บน UCF-Crime) *และ* ข้อความให้เหตุผลที่ดีกว่า MLLM ขนาด 7–8B มาก ทั้งที่ใช้โมเดลแค่ **2B** — แถม latency ต่ำกว่า uniform sampling ที่จำนวนเฟรมเท่ากัน

## ปัญหาและแรงจูงใจ
ช่องว่างคือเรื่อง **temporal granularity + explainability** พร้อมกัน VAD แบบคลาสสิก (RTFM, UR-DMU, MGFN ฯลฯ) มองงานเป็น: ให้คะแนนความผิดปกติทุกเฟรม แล้ว threshold จบ ซึ่งเป็น pipeline แบบ closed-set ที่ตีความไม่ได้ — บอกได้แค่ว่าผิดปกติ *เมื่อไหร่* แต่ไม่เคยบอก *อะไร* หรือ *ทำไม* ซึ่งใช้ไม่ได้กับความหลากหลายแบบ open-world ของภาพวงจรปิด/ความรุนแรงจริง ๆ คลื่นลูกใหม่แบบ multimodal (การใช้ CLIP prompt, และวิธีอิง LLM/VLM) เติมภาษาเข้ามา แต่ข้อสังเกตสำคัญของเปเปอร์คือ ชุดข้อมูล anomaly-understanding ที่มีอยู่ทั้งหมดกำกับที่ระดับเวลา **เดียว**: clip-level dense caption (เช่นแนว CUVA) *หรือ* video-level instruction (เช่น Holmes-VAD, HAWK) ระดับเดียวครอบคลุมไม่ได้ทั้งความผิดปกติชั่วขณะที่เห็นในเฟรมเดียว (ระเบิด, ต่อยตี) และเหตุการณ์ที่ต่อเนื่องซึ่งเข้าใจได้ก็ต่อเมื่อดู context ยาว ๆ (ขโมย, วางเพลิง) — ตัวโครงสร้าง annotation เองที่จำกัดว่าโมเดลจะเรียนให้เหตุผลได้แค่ไหน

**ทำไมงานก่อนหน้าถึงไม่พอ (แบบเจาะจง):**
- **VAD ที่อธิบายไม่ได้** (RTFM, UR-DMU, VadCLIP): คะแนนดี แต่ไม่มีคำอธิบายเลย
- **LAVAD** (baseline แบบ training-free ที่ใช้ LLM อ่าน caption ซึ่งมี note อยู่ในคลังนี้แล้ว): อธิบายได้ แต่ *training-free* แปลว่า LLM ไม่มีความรู้เรื่องความผิดปกติฝังมา จึงทำ detection ได้ต่ำ (62.01 AP / 80.28 AUC เทียบกับ Holmes-VAU ที่ 87.68 / 88.96)
- **MLLM ทั่วไป** (Video-ChatGPT, Video-LLaMA, Video-LLaVA, QwenVL2, InternVL2): perception ระดับ clip พอใช้ แต่การให้เหตุผลระดับ event/video อ่อน เพราะไม่เคยฝึกกับข้อมูลความผิดปกติจริง
- **การ sample เฟรม** สำหรับวิดีโอยาวเป็นทางเลือกที่ถูกบังคับ: uniform sampling พลาดเฟรมความผิดปกติสำคัญ; dense/window sampling (LAVAD) ซ้ำซ้อนและแพง

**ทำไมสำคัญตอนนี้:** งานวงจรปิด, การคัดกรองเนื้อหารุนแรง, และรถยนต์ขับเคลื่อนอัตโนมัติ ล้วนต้องการระบบที่ทั้งระบุตำแหน่ง *และ* อธิบายความผิดปกติข้ามช่วงเวลาใด ๆ — และ VLM เพิ่งทำให้ส่วน "อธิบาย" เป็นไปได้จริง ถ้าให้ข้อมูลที่ถูกต้องและไม่ถล่มมันด้วยเฟรมที่ไม่เกี่ยวข้อง

## วิธีการ (Method)
**อธิบายแบบเข้าใจง่าย** Holmes-VAU มีสองส่วน ส่วนแรกคือ **data engine** (รูปที่ 2) ที่สร้างข้อมูลฝึกแบบลำดับชั้นโดยไม่ต้องเขียน annotation ทุกอันด้วยมือ: คนกำกับขอบเขตเวลาของแต่ละ anomaly event แล้วซอยเป็น clip; โมเดล caption วิดีโอ (LLaVA-Next-Video บวกกับ caption ที่คนทำไว้จาก UCA สำหรับ UCF-Crime) เขียน caption แต่ละ clip; จากนั้น **LLM ที่ใช้แค่ข้อความ (Llama-3)** สรุปแบบเรียกซ้ำจาก clip caption → สรุประดับ *event* → สรุประดับ *video* โดยแต่ละสรุปมีโครงเป็น **Judgment** (ผิดปกติไหม คลาสอะไร), **Description** (เกิดอะไรขึ้น), **Analysis** (ทำไมถึงผิดปกติ) มีการฉีด class label ที่เป็น ground-truth เข้าไปใน prompt เพื่อให้สรุปน่าเชื่อถือ และมีคนตรวจแก้ตอนท้าย แล้วแปลง annotation แบบ free-text เหล่านี้เป็นคู่ `{Q: instruction, A: response}` ได้เป็น **HIVAU-70k**

ส่วนที่สองคือ **โมเดล** (รูปที่ 4): เฟรมวิดีโอ → visual encoder ของ InternVL2 (แช่แข็ง) → **Anomaly-focused Temporal Sampler (ATS)** เลือกว่าเฟรมไหนที่ LLM จะได้เห็นจริง → projector → LLM (จูน LoRA) สร้างคำอธิบายความผิดปกติ ATS คือหัวใจของกลไก: แทนที่จะ sample เฟรมแบบสม่ำเสมอ มันจะ sample *ถี่กว่าตรงที่มีความผิดปกติ*

**นวัตกรรมหลัก:**
1. **HIVAU-70k — ข้อมูล instruction ความผิดปกติแบบหลาย granularity** annotation กว่า 70k ที่สามระดับ (clip / event / video) สร้างจาก UCF-Crime + XD-Violence ผ่าน data engine ที่ LLM สรุปแบบเรียกซ้ำ (5,443 วิดีโอ → 11,076 event → 55,806 clip; ขั้นซอยวิดีโอใช้คนกำกับ 5 คน ~20 ชั่วโมง) ระดับ clip = perception (มีแค่ caption เพราะ clip สั้นวิเคราะห์ความผิดปกติไม่ได้); ระดับ event & video = reasoning (Judgment/Description/Analysis) นี่คือสิ่งที่ทำให้โมเดลเดียวครอบคลุมความผิดปกติทั้งชั่วขณะและต่อเนื่อง — และ empirical claim แกนกลางของเปเปอร์คือ *ลำดับชั้นนี้* คือสิ่งที่ขับคุณภาพการให้เหตุผล
2. **Anomaly-focused Temporal Sampler (ATS)** **anomaly scorer** ϕ_s (หัว VAD แบบ UR-DMU น้ำหนักเบา ทำงานบน CLS token ที่แช่แข็ง) ให้คะแนนต่อเฟรม; **density-aware sampler** มองลำดับคะแนนเป็น probability mass function หาผลรวมสะสม `S_cumsum` แล้ว sample N จุดแบบสม่ำเสมอบนแกน *สะสม* จากนั้น map กลับเป็น frame index ผลก็คือ บริเวณที่ผิดปกติสูงได้เฟรมเยอะ บริเวณต่ำได้น้อย — งบเฟรม N คงที่จึงไปกระจุกที่ความผิดปกติ มี temperature τ (ค่าตั้งต้น 0.1) คุมว่า sample จะสม่ำเสมอหรือแหลม วิธีนี้ให้ความแม่นของการโฟกัสความผิดปกติโดยไม่ต้องเสีย latency ประมวลผลทุกเฟรม
3. **การฝึกสองขั้นบน backbone ขนาดเล็ก (2B) อย่างมีประสิทธิภาพ** ขั้น 1 ฝึก anomaly scorer ด้วย supervision ระดับเฟรม BCE (สมการ 5) — จุดที่น่าสังเกตคือใช้ label ระดับเฟรมแบบ *supervised* จาก HIVAU-70k ซึ่งแรงกว่าสัญญาณ weak/unsupervised ที่ VAD ก่อนหน้าใช้ ขั้น 2 แช่แข็ง scorer แล้วจูน LoRA (r=64, α=128) บน LLM ของ InternVL2-2B กับข้อมูล instruction ทั้งหมด โดยจงใจจำกัด rank ของ LoRA ที่ 64 เพราะ r ใหญ่ขึ้นช่วย VAU แต่ *ทำลาย* ความสามารถวิดีโอทั่วไป (วัดบน Video-MME)

**รูปสำคัญ — รูปที่ 4** (pipeline ของโมเดล) แสดงเฟรมวิดีโอที่ถูก encode เป็น visual token, บล็อก ATS (anomaly scorer → anomaly distribution → density-aware sampler → ผลรวมสะสม `S_cumsum` → sampled frame indices), การเลือกและ flatten token, การ project, และ LLM ที่จูน LoRA รับ visual token ที่เลือก + text prompt เพื่อสร้างคำอธิบายความผิดปกติ ใจความที่รูปสื่อ: LLM ไม่เคยเห็นทุกเฟรม — สัญญาณความผิดปกติที่เรียนรู้มาเป็นตัวตัดสิน input ของมัน

**คณิตศาสตร์แกนกลาง:**
- *การ sample ด้วยผลรวมสะสม (สมการ 2):* `S_cumsum(t) = Σ_{i=1}^{t} (s_i + τ)` โดย `s_i` คือคะแนนความผิดปกติของเฟรม i และ τ คุมความสม่ำเสมอ การ sample N จุดแบบสม่ำเสมอบนแกน `S_cumsum` แล้ว invert กลับเป็น frame index ได้เซตเฟรม G ที่ถ่วงน้ำหนักด้วยความผิดปกติ
- *loss ของ anomaly scorer (สมการ 5):* binary cross-entropy ระดับเฟรม `L_AS = −Σ_i [ŷ_i log s_i + (1−ŷ_i) log(1−s_i)]` เทียบกับ label เฟรม ŷ

**อภิธานศัพท์ (Glossary):** *VAU/VAD* = Video Anomaly Understanding / Detection. *Granularity* = ระดับเวลาของ annotation (clip ≈ วินาที, event ≈ หลายสิบวินาที, video ≈ ทั้งคลิป). *ATS* = Anomaly-focused Temporal Sampler. *Anomaly scorer* = เครือข่าย VAD ต่อเฟรมขนาดเล็กบน CLS token. *Density-aware sampler* = การ invert ผลรวมสะสมที่เอนการ sample ไปยังบริเวณคะแนนสูง. *LoRA* = adapter อันดับต่ำสำหรับจูน LLM แบบถูก; *r* = rank ของ adapter (ความจุ). *AUC/AP* = metric ตรวจจับ. *BLEU/CIDEr/METEOR/ROUGE* = metric คุณภาพข้อความเทียบกับ ground-truth. *UCA* = ชุด caption ที่คนทำไว้สำหรับ UCF-Crime นำมาใช้ซ้ำ

## การทดลองและผลลัพธ์
**ชุดข้อมูล:** สร้างบน **UCF-Crime** (วิดีโอวงจรปิด 1,900 คลิป, 128 ชม., 13 คลาส) และ **XD-Violence** (4,754 คลิป, 217 ชม., 6 คลาส จากวงจรปิด/หนัง/กล้องรถ/เกม) HIVAU-70k จัดใหม่เป็น instruction แบบลำดับชั้นกว่า 70k; **test set** ฝั่ง reasoning มี 3,300 ตัวอย่างที่ผ่านการตรวจโดยคนกำกับ (clip 2,200 / event 732 / video 398)

**Metric:** *Detection* — AUC (UCF-Crime), AP (XD-Violence) วัดที่ระดับวิดีโอ. *Reasoning* — BLEU (สะสม 1–4), CIDEr, METEOR, ROUGE เทียบ ground-truth รายงานแยกที่ระดับ clip (C) / event (E) / video (V). *Efficiency* — latency ถึง token แรก

**Baseline:** detection เทียบกับ VAD แบบ semi-/un-/weakly-supervised (Conv-AE, GODS, RTFM, MSL, S3R, MGFN, UR-DMU, CLIP-TSA, VadCLIP) และแบบ explainable multimodal (Zero-Shot CLIP, LLaVA-1.5, LAVAD); reasoning เทียบกับ MLLM ทั่วไป (Video-ChatGPT, Video-LLaMA, Video-LLaVA, LLaVA-Next-Video, QwenVL2 7B, InternVL2 8B)

**ผลลัพธ์หลักฝั่ง detection (ตารางที่ 1):**

| วิธี | Backbone | XD-Violence AP % | UCF-Crime AUC % |
|---|---|---|---|
| UR-DMU (AAAI'23) | I3D | 81.66 | 86.97 |
| VadCLIP (AAAI'24) | ViT | 84.51 | 88.02 |
| LAVAD (CVPR'24, training-free) | ViT | 62.01 | 80.28 |
| **Holmes-VAU (Ours)** | ViT | **87.68** | **88.96** |

Holmes-VAU ชนะ VAD ที่อธิบายไม่ได้ตัวเก่งสุด (VadCLIP) ไป **+3.17 AP** บน XD-Violence และ **+0.94 AUC** บน UCF-Crime พร้อมกับ *อธิบายได้ด้วย* ซึ่งวิธีที่ให้แค่คะแนนไม่มีตัวไหนทำได้ และนำหน้า LAVAD ที่อธิบายได้อยู่ไกลมาก

**ผลลัพธ์หลักฝั่ง reasoning (ตารางที่ 2 แสดงระดับ video):** Holmes-VAU (2B) เทียบ MLLM ทั่วไปตัวเก่งสุด (InternVL2-8B) — BLEU 0.566 vs 0.145, CIDEr 1.437 vs 0.035, ROUGE 0.355 vs 0.122 ช่องว่างกว้างมาก (มักจะ 4–40 เท่า) ทั้งที่ Holmes-VAU เล็กกว่า ¼ ผู้เขียนยกให้เป็นผลของ instruction tuning เฉพาะความผิดปกติ; MLLM ทั่วไปไม่เคยเรียนการให้เหตุผลเรื่องความผิดปกติ

**Ablation:**
- *ข้อมูล instruction แบบลำดับชั้น (ตารางที่ 3):* ฝึกครบทั้งสามระดับ (C+E+V) ให้ผลดีที่สุดหรือเกือบดีที่สุดในทุกระดับ (video CIDEr 1.437) ระดับเดียวจะอ่อนกับระดับอื่น แต่ละระดับยกของตัวเองเป็นหลัก (clip → perception, event → judgment, video → การวิเคราะห์ช่วงยาว) นี่คือ ablation สำคัญที่สุด เพราะมันให้เหตุผลกับลำดับชั้นทั้งหมด
- *sampler (ตารางที่ 4):* ที่ทุกงบเฟรม (8/16/32) **ATS > Uniform > Top-K** ทั้ง BLEU และ CIDEr ที่ N=16, ATS 0.566 BLEU / 1.437 CIDEr เทียบ Uniform 0.511 / 1.345 Top-K (เอาแค่เฟรมคะแนนสูงสุด) แย่กว่าเพราะโฟกัสเฉพาะจุดมากเกินไปจนเสีย context latency แปรตาม N (244ms@8 → 566ms@16 → 1402ms@32) เขาเลือก N=16 เป็นจุดคุ้มระหว่างประสิทธิภาพกับคุณภาพ
- *LoRA rank (รูปที่ 6):* r สูงขึ้นปรับเข้ากับ VAU ได้ดีขึ้น แต่ทำร้ายผลบน Video-MME ทั่วไป; r=64 คือจุดประนีประนอม

**Trade-off:** ทั้งดีไซน์แลก *งบเฟรม* กับ *ตำแหน่งเฟรม* — ATS ใช้เฟรม N เท่าเดิมแต่ไปที่เฟรมที่ถูก จึงได้ความแม่นโดยไม่เพิ่ม latency เทียบ uniform การใช้ backbone 2B (แทน 7–8B) แลกความจุดิบกับข้อมูลที่จูนเฉพาะโดเมนและชนะในงานนี้ แม้น่าจะแลกกับ generality โดเมนเปิดบ้าง (จึงต้องระวังเรื่อง LoRA rank)

## ข้อจำกัดและการวิจารณ์
**สิ่งที่ผู้เขียนยอมรับเอง:** แทบไม่มี — ไม่มีหัวข้อ limitations เฉพาะ และบทสรุปเป็นบวกล้วน สิ่งเดียวที่เขาเผยคือ trade-off ของ LoRA rank (ปรับมากเกินไปทำลายความสามารถวิดีโอทั่วไป) ซึ่งเป็นการยอมรับโดยนัยว่าโมเดลกำลัง specialize จนห่างจากความสามารถทั่วไป

**ข้อสังเกตเชิงผู้ตรวจ (reviewer):**
- **data engine พึ่งโมเดลอื่น คุณภาพจึงถูกจำกัดด้วยโมเดลเหล่านั้น** clip caption มาจาก LLaVA-Next-Video และสรุปมาจาก Llama-3 ทั้งคู่ hallucinate ได้ และ "การสรุปแบบเรียกซ้ำ" อาจสะสมความผิดพลาดจาก clip → event → video การตรวจโดยคนช่วยลดได้แต่เปเปอร์ไม่ได้ระบุอัตราความผิดพลาดที่เหลือ ดังนั้น HIVAU-70k จึงเป็นการ distill prior ของ LLaVA-Next-Video + Llama-3 อยู่บางส่วน (เทียบข้อวิจารณ์เดียวกันที่มีต่อ ShareGPT4V ใน [[Molmo and PixMo Open Weights and Open Data for State-of-the-Art Vision-Language Models]])
- **reasoning ถูกวัดด้วย metric แบบ n-gram overlap เท่านั้น** (BLEU/CIDEr/METEOR/ROUGE) เทียบกับ reference *เดียว* ที่ LLM สร้างแล้วคนตรวจ metric พวกนี้ให้รางวัลความคล้ายผิวข้อความ ไม่ใช่ความถูกต้องเชิงข้อเท็จจริงของการวิเคราะห์ — คำอธิบายผิดที่ลื่นไหลกับ paraphrase ที่ถูกต้องอาจได้คะแนนพอกัน ไม่มี human preference eval ไม่มีอัตรา hallucination ไม่มี error bar/seed
- **การเทียบ detection อาจเอนเข้าข้างตัวเองเล็กน้อย** scorer ของ Holmes-VAU ฝึกด้วย supervision *ระดับเฟรม* จาก HIVAU-70k ขณะที่ baseline หลายตัวเป็น weakly-supervised (label ระดับวิดีโอเท่านั้น) +3 AP อาจสะท้อนระบอบ label ที่แรงกว่ามากกว่าวิธีที่ดีกว่า — เปเปอร์วางกรอบเรื่องนี้เป็นข้อได้เปรียบ ("supervision แม่นกว่า") แต่มันทำให้อ่านแบบ like-for-like ยากขึ้น
- **test set ทับกับชุดข้อมูลต้นทางที่ใช้ฝึก** (split ของ UCF-Crime/XD-Violence) ตัวเลข in-distribution แข็ง แต่ไม่ได้ทดสอบ generalization ข้ามชุดข้อมูล/open-world จริง
- **reproducibility ดี:** เปิด code + benchmark (github.com/pipixin321/HolmesVAU) ให้ hyperparameter และฮาร์ดแวร์ (2×A100) รับเข้า CVPR 2025

## ความเกี่ยวข้องและสิ่งที่ควรทำต่อ
**ความเชื่อมโยง** งานนี้อยู่ในพื้นที่ video anomaly โดยตรง และต่อยอด/แข่งกับ [[Harnessing Large Language Models for Training-free Video Anomaly Detection]] (LAVAD) — ซึ่งเป็นวิธี *training-free* แบบ caption-แล้ว-ให้-LLM-อ่าน และปรากฏเป็น baseline ที่ Holmes-VAU ชนะขาดด้าน detection (62.01 → 87.68 AP) ถ้างานคุณเกี่ยวกับ VAD ที่อิง VLM/LLM สองเปเปอร์นี้คือคู่ที่เป็นธรรมชาติ: LAVAD = ไม่ต้องฝึก อธิบายได้แต่อ่อนกว่า; Holmes-VAU = instruction-tuned แรงกว่าแต่ต้องมีข้อมูล ไอเดีย **ATS** (ใช้ anomaly scorer ราคาถูกตัดสินว่าเฟรมไหนที่ LLM ราคาแพงจะได้เห็น) เป็นชิ้นส่วนที่นำไปประกอบกับ pipeline แบบ LAVAD เพื่อลด dense sampling ที่ซ้ำซ้อนได้ นอกจากนี้ [[Molmo and PixMo Open Weights and Open Data for State-of-the-Art Vision-Language Models]] ยังเสนอ captioner ที่เปิดและ grounded ซึ่งอาจแทน LLaVA-Next-Video ใน data engine ของ Holmes-VAU ได้ (และ pointing ของ Molmo อาจเติมการระบุตำแหน่งเชิงพื้นที่ที่ pipeline ปัจจุบันยังขาด)

**สิ่งที่ควรทำต่อ (Action items):**
- [ ] clone github.com/pipixin321/HolmesVAU แล้ว reproduce ตัวเลข detection ในตารางที่ 1 บน UCF-Crime เพื่อเช็คคำกล่าวอ้างเรื่อง frame-supervision
- [ ] ลองใช้ ATS เป็น frame selector แบบ drop-in หน้า captioner แนว LAVAD แล้ววัด latency/accuracy เทียบ dense sampling ของ LAVAD
- [ ] ตรวจคุณภาพ annotation ของ HIVAU-70k บนตัวอย่าง — ประเมินอัตรา hallucination ที่เปเปอร์ไม่ได้รายงาน
- [ ] พิจารณา eval reasoning ที่แข็งกว่า (LLM-as-judge หรือ human preference) เพราะ BLEU/CIDEr วัดความถูกต้องเชิงข้อเท็จจริงได้น้อยไป

## คำถามที่ยังค้างคา
- ไม่ชัดในเปเปอร์: การสรุปแบบเรียกซ้ำ clip→event→video ทำให้เกิดความผิดพลาดมากแค่ไหน และการตรวจ ~20 ชม./5 คน จับได้จริงอย่างไร — ไม่มีการวัดความผิดพลาดที่เหลือ
- ไม่ชัดในเปเปอร์: prompt ที่แน่นอนของ LLM data engine และการฉีด anomaly-class label (ผลักไป appendix) — เป็นหัวใจของการ reproduce HIVAU-70k
- ไม่ชัดสำหรับผม: supervision ระดับเฟรมของ anomaly scorer ให้ Holmes-VAU ได้เปรียบ baseline แบบ weakly-supervised ในตารางที่ 1 อย่างไม่เป็นธรรมหรือเปล่า และถ้า supervision เท่ากันจะเทียบกันอย่างไร
- ATS+Holmes-VAU transfer ไปยังชนิดความผิดปกติ/โดเมนที่ไม่มีใน UCF-Crime/XD-Violence (อุตสาหกรรม, การแพทย์, ที่ไม่ใช่วงจรปิด) ได้ดีแค่ไหน

## อ่านต่อ (Read Next)
- [[Harnessing Large Language Models for Training-free Video Anomaly Detection]] — LAVAD (Zanella et al., CVPR 2024, arXiv:2404.01014); baseline VAD แบบอธิบายได้ที่ Holmes-VAU ชนะ และเป็นขั้วตรงข้ามแบบ training-free ของวิธี instruction-tuned ในเปเปอร์นี้
- [[UR-DMU Dual Memory Units with Uncertainty Regulation for Weakly Supervised Video Anomaly Detection]] — UR-DMU (Zhou et al., AAAI 2023, arXiv:2302.05160); สถาปัตยกรรม VAD ที่ Holmes-VAU ยืมมาทำ anomaly scorer และเป็น baseline แบบให้คะแนนตัวเก่ง
- [[InternVL2 / How Far Are We to GPT-4V]] — InternVL (Chen et al., 2023–24, arXiv:2312.14238); backbone visual encoder + LLM (แช่แข็ง) ที่ Holmes-VAU จูน ดังนั้นความสามารถของมันเป็นเพดานของ Holmes-VAU
