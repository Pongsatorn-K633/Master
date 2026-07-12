---
paper id: 2309.13925v2
title: "Towards Surveillance Video-and-Language Understanding: New Dataset, Baselines, and Challenges"
authors: [Tongtong Yuan, Xuange Zhang, Kun Liu, Bo Liu, Chen Chen, Jian Jin, Zhenzhen Jiao]
publication date: 2023-09-25T07:46
abstract: "Surveillance videos are an essential component of daily life with various critical applications, particularly in public security. However, current surveillance video tasks mainly focus on classifying and localizing anomalous events. Existing methods are limited to detecting and classifying the predefined events with unsatisfactory semantic understanding, although they have obtained considerable performance. To address this issue, we propose a new research direction of surveillance video-and-language understanding, and construct the first multimodal surveillance video dataset. We manually annotate the real-world surveillance dataset UCF-Crime with fine-grained event content and timing. Our newly annotated dataset, UCA (UCF-Crime Annotation), contains 23,542 sentences, with an average length of 20 words, and its annotated videos are as long as 110.7 hours. Furthermore, we benchmark SOTA models for four multimodal tasks on this newly created dataset, which serve as new baselines for surveillance video-and-language understanding. Through our experiments, we find that mainstream models used in previously publicly available datasets perform poorly on surveillance video, which demonstrates the new challenges in surveillance video-and-language understanding. To validate the effectiveness of our UCA, we conducted experiments on multimodal anomaly detection. The results demonstrate that our multimodal surveillance learning can improve the performance of conventional anomaly detection tasks. All the experiments highlight the necessity of constructing this dataset to advance surveillance AI. The link to our dataset is provided at: https://xuange923.github.io/Surveillance-Video-Understanding."
comments: ""
pdf: "[[Assets/Towards Surveillance Video-and-Language Understanding New Dataset, Baselines, and Challenges (2309.13925v2).pdf]]"
url: https://arxiv.org/abs/2309.13925v2
tags: []
---

---

## TL;DR
This paper opens up "surveillance video-and-language understanding" by re-annotating UCF-Crime with fine-grained sentence + timing labels (the **UCA** dataset) and benchmarking existing multimodal models on four language tasks — finding they all perform poorly, which is the point.

- **Problem:** surveillance-video research is stuck on anomaly *detection/classification* of predefined categories; there was no dataset with sentence-level language annotations, so richer tasks (retrieval, captioning) couldn't even be studied on surveillance footage.
- **What they did:** manually annotate 1,854 UCF-Crime videos with 23,542 fine-grained event sentences (avg 20 words) + start/end times → **UCA**, then benchmark 17 SOTA models across TSGV, video captioning, dense video captioning, and multimodal anomaly detection.
- **Result:** conventional models do badly (TSGV R@1 IoU=0.3 mostly <10%), exposing surveillance as a distinct, hard domain; and a UCA-trained captioner used as a plug-in lifts anomaly-detection AUC on UCF-Crime from 84.9% (TEVAD) to 85.3%.

## Problem & Motivation
The gap is a **missing dataset**, and everything follows from it. Surveillance video is one of the most consequential video domains (public security), yet the entire research line treats it as a closed-set anomaly problem: given a clip, output an anomaly score and/or one of 13 predefined categories (UCF-Crime, ShanghaiTech, etc.). That gives you "something is wrong at t=42s" but never a *description* of what happened — which is exactly what an investigator needs. Meanwhile the broader video-language field has rich sentence-level datasets (MSR-VTT, ActivityNet Captions, VATEX, DiDeMo…) driving tasks like moment retrieval and captioning — but **none are surveillance**. The reason nobody had studied surveillance video-language is circular: there was no dataset with the sentence-level annotations those tasks require.

**Why prior work is insufficient, concretely:**
- **Anomaly-only surveillance datasets** (UCF-Crime, ShanghaiTech, UCSD Ped, Avenue, NWPU): only category labels + timing, no language — can only support detection/classification.
- **SAVCHOI** (the one prior attempt at UCF-Crime captions): only summarized 300 videos and lacked detailed activity timing — too small/coarse, and explicitly excluded from UCA.
- **Conventional video-language datasets**: high-quality, well-lit, curated video — nothing like the blurry, low-res, long, cluttered reality of surveillance footage, so models trained/evaluated there don't transfer.
- **MAD/TEVAD** (multimodal anomaly detection): already fuses captions into detection, but its captions come from SwinBERT trained on *open-domain* VATEX — the wrong domain.

**Why it matters now:** if you want AI that can *explain* surveillance content (retrieve "the moment someone breaks the window," summarize an incident), you need in-domain language supervision — and this is the first dataset to provide it, making the whole task family studiable.

## Method
This is a **dataset + benchmark** paper, so "method" = how UCA was built and what benchmark scaffold was erected around it (there is no new model, except a small plug-in in the last experiment).

**In plain language.** The authors took UCF-Crime (the largest real-world surveillance anomaly dataset: 1,900 videos, 13 anomaly types), filtered 46 low-quality videos (repetition, heavy occlusion, sped-up playback), and had **10 trained annotators + a 3-person AI review team** watch each remaining video repeatedly and write a fine-grained natural-language description of *every* event (normal or abnormal), each with start/end timestamps at 0.1-second resolution. Quality control reviewed every 100 annotations; the whole effort took ~2 months. The result is **UCA (UCF-Crime Annotation)**: 1,854 videos, 110.7 annotated hours, 23,542 sentences averaging 20.15 words — notably the *longest* average sentence length of any comparable video-language dataset (Table 1), reflecting how detailed the descriptions are. They then define four tasks on UCA and run existing SOTA models as baselines.

**Key contributions (numbered):**
1. **UCA — the first real-world multimodal surveillance video-language dataset** with both sentence descriptions *and* event timing. Fine-grained (every event, not just anomalies), temporally localized (0.1s), and large (23.5k sentences / 110.7h). This is the core deliverable.
2. **A four-task benchmark on surveillance video** — the first to establish baselines for Temporal Sentence Grounding in Videos (TSGV), Video Captioning (VC), Dense Video Captioning (DVC), plus Multimodal Anomaly Detection (MAD), with 17 SOTA models evaluated. The finding *that conventional models fail here* is itself a contribution (it defines the challenge).
3. **A plug-and-play demonstration that in-domain captions help detection** — an "enhanced TEVAD" that adds a UCA-trained SwinBERT caption branch to the existing TEVAD anomaly detector, showing UCA's practical value beyond being a benchmark.

**Key figure — Figure 5** (enhanced TEVAD). Shows the MAD framework: a common visual branch (C3D features → temporal network) runs in parallel with two text branches — the original TEVAD branch (General SwinBERT trained on VATEX) and the new "Surveillance SwinBERT" branch trained on UCA — whose caption/text embeddings are concatenated and fed to an anomaly predictor. The takeaway: UCA contributes a *domain-specific caption feature* that, fused with visual features, improves anomaly scoring — i.e. the dataset is directly useful to the classic task, not just to new language tasks. (Figure 1 is the other key one: it simply shows UCA annotation examples — fine-grained sentence queries with their timings.)

**Glossary:**
- *UCA* = UCF-Crime Annotation (this dataset).
- *TSGV* (Temporal Sentence Grounding in Videos) = given a video + a text query, localize the start/end time of the described moment. Metric: R@K for IoU=θ (fraction of queries where ≥1 of top-K predicted moments overlaps ground truth above threshold θ).
- *VC* (Video Captioning) = generate one sentence describing a clip. Metrics: BLEU (B1–4), METEOR (M), ROUGE-L (R), CIDEr (C).
- *DVC* (Dense Video Captioning) = jointly localize *and* caption all events in an untrimmed video. Adds SODA_c (story-level coherence) and precision/recall at IoU thresholds.
- *MAD* (Multimodal Anomaly Detection) = anomaly detection that fuses caption/text features with visual features (TEVAD's task).
- *TEVAD* = the baseline MAD model that fuses SwinBERT captions into anomaly detection.
- *C3D / I3D / VidSwin* = video feature extractors used to feed the baselines.

## Experiments & Results
**Datasets:** UCA itself (train/val/test = 1,165 / 379 / 310 videos; 73.7 / 16.4 / 20.6 annotated hours). Compared against 7 conventional video-language datasets (Table 1) where UCA stands out on avg words/sentence (20.15, the highest).

**Metrics:** task-specific (see glossary). Note most are n-gram-overlap text metrics (BLEU/METEOR/ROUGE/CIDEr) plus localization IoU/recall.

**Baselines:** deliberately broad — TSGV: CTRL, SCDM, A2C, 2D-TAN, LGI, MMN, MomentDiff (7 methods, 2017–2023). VC: S2VT, RecNet, MARN, SGN, SwinBERT, CoCap (6). DVC: TDA-CG, PDVC, UEDVC (3). MAD: TEVAD + their enhanced version. No large VLM/LLM baselines (the paper predates the Molmo/Holmes-VAU wave) — an obvious gap in hindsight.

**Headline results — the story is "everything is hard":**

| Task | Best baseline | Key number | Read |
|---|---|---|---|
| TSGV | MMN | R@1 @IoU=0.3 = **8.68%** | grounding on long surveillance video is very hard (all <10%) |
| VC | CoCap / SGN | B4 ≈ 6.5, CIDEr ≈ 21–25 | captioning works but far below open-domain levels |
| DVC (GT proposals) | UEDVC (C3D) | B4 = 5.49 | dense captioning weak, low CIDEr → low diversity |
| MAD | **Enhanced TEVAD (ours)** | AUC **85.3%** vs TEVAD 84.9% vs visual-only 83.1% | UCA captions add +0.4 AUC over TEVAD, +2.2 over visual-only |

The TSGV result is the headline of the "challenge" narrative: 2D-map methods (2D-TAN, MMN) do best because they capture richer temporal context, but even they sit under 9% R@1 at the loosest IoU — surveillance videos' length and low quality break models tuned on curated video.

**Ablations:** not a model-ablation paper. The closest thing is the MAD comparison (Table 9), which is effectively an ablation of the caption source: visual-only (83.1) → +General SwinBERT/VATEX captions (84.9) → +Surveillance SwinBERT/UCA captions (85.3). It isolates that the *domain* of the caption model matters, which is the intended message. Feature-extractor comparisons (C3D vs I3D) appear in DVC tables but aren't framed as ablations.

**Trade-offs:** the paper's "cost" is annotation effort (10 annotators, ~2 months) rather than compute. The MAD gain (+0.4 AUC) is small, and adds a whole extra caption branch — a modest return for the added pipeline complexity, though the authors frame it as proof-of-concept.

## Limitations & Critique
**Admitted by the authors:** UCA "suffers from insufficient data volumes" because surveillance video is hard to collect; they plan to annotate newer datasets (e.g. NWPU) in future. They also concede that basic model architectures must be redesigned for surveillance (i.e. off-the-shelf models genuinely don't fit).

**Reviewer-style observations:**
- **The MAD improvement is thin and possibly within noise.** 84.9% → 85.3% AUC is +0.4 point, single run, no error bars/seeds. As evidence that "UCA improves anomaly detection," it's suggestive, not conclusive — the visual-only → +captions jump (83.1 → 84.9) is larger and comes from TEVAD's *existing* general captions, so UCA's marginal contribution is small.
- **No modern VLM/LLM baselines.** All baselines are pre-2023-era specialist models (C3D/I3D features, skip-thought/GloVe text). The paper's central claim — "mainstream models fail on surveillance" — is true for *those* models, but a reader in 2025 can't tell how a strong video-LLM (InternVL2, Qwen-VL, or the follow-up Holmes-VAU) would fare. The "challenge" may be partly an artifact of dated baselines. (This is exactly the gap Holmes-VAU later fills — and it *reuses UCA's captions*.)
- **Metrics are surface-level.** BLEU/CIDEr/ROUGE reward n-gram overlap, not factual correctness of event descriptions — a real risk for surveillance where getting *what happened* right matters more than phrasing.
- **Annotation subjectivity / reproducibility of the labels.** Fine-grained free-text descriptions by 10 annotators inevitably vary; the paper reports POS ratios (noun:verb:adj ≈ 2:2:1) as a consistency proxy but no inter-annotator agreement score. Reproducibility of *models* is fine (code promised, standard settings), but the dataset's annotation consistency isn't quantified.
- **Ethics handled reasonably:** sourced from public UCF-Crime, gender-neutral annotation option provided, academic-use license — a plus for a surveillance dataset.

## Relevance & Action Items
**Connection.** This is a foundational node in the surveillance-VAD-with-language space you're building up in this vault. Crucially, **UCA is the manual caption source that [[Holmes-VAU Towards Long-term Video Anomaly Understanding at Any Granularity]] reuses** to seed its UCF-Crime clip captions in the HIVAU-70k data engine — so this paper is upstream infrastructure for Holmes-VAU. It's also the dataset-level complement to [[Harnessing Large Language Models for Training-free Video Anomaly Detection]] (LAVAD): LAVAD generates captions with a general VLM at test time; UCA argues in-domain captions matter, which LAVAD's open-domain captioner ignores. And it motivates why an open, grounded surveillance captioner like [[Molmo and PixMo Open Weights and Open Data for State-of-the-Art Vision-Language Models]] would be valuable here. If your work involves surveillance video captioning or grounding, UCA is likely your training/eval data, and its four-task benchmark is your comparison scaffold.

**Action items:**
- [ ] Get UCA from https://xuange923.github.io/Surveillance-Video-Understanding and check the annotation format (sentence + 0.1s timing) for compatibility with your pipeline.
- [ ] Re-run one TSGV or VC baseline to establish that <10%/low-CIDEr floor for yourself, then benchmark a modern video-LLM against it to see how much of the "challenge" is just dated baselines.
- [ ] Trace exactly how Holmes-VAU consumed UCA captions (it only uses the UCF-Crime subset) to understand data lineage before building on either.
- [ ] Consider whether a stronger eval (LLM-as-judge) is worth adding, since BLEU/CIDEr under-measure surveillance-description correctness.

## Open Questions
- Unclear in paper: inter-annotator agreement / consistency of the free-text descriptions — POS ratios are a weak proxy; how noisy is UCA really?
- Unclear in paper: exactly which UCF-Crime videos map to train/val/test and how anomaly categories are balanced across splits (deferred to appendix) — matters for fair reuse.
- Unclear to me: how much of the "conventional models fail" finding is intrinsic surveillance difficulty vs. weak feature extractors (C3D/skip-thought) — would modern backbones close the gap?
- Would a modern video-LLM (or Holmes-VAU) benchmarked on UCA's TSGV/VC/DVC tasks actually beat these dated baselines by a large margin, or does surveillance remain hard even for them?

## Read Next
- [[Real-world Anomaly Detection in Surveillance Videos]] — Sultani et al. (CVPR 2018, arXiv:1801.04264); the UCF-Crime paper that UCA re-annotates — the source of all the videos and the 13 anomaly categories.
- [[TEVAD Improved Video Anomaly Detection with Captions]] — Chen et al. (CVPR 2023 workshop); the MAD baseline whose caption-fusion framework this paper extends with a surveillance-domain captioner.
- [[SwinBERT End-to-End Transformers with Sparse Attention for Video Captioning]] — Lin et al. (CVPR 2022, arXiv:2111.13196); the captioning backbone used both as a VC baseline and as the plug-in caption model in the MAD experiment.

---

# 🇹🇭 บันทึกฉบับภาษาไทย (Thai Memo)

> เนื้อหาเดียวกับ memo ภาษาอังกฤษด้านบน แต่เรียบเรียงเป็นภาษาไทย โดยคงศัพท์เทคนิคและชื่อเฉพาะไว้เป็นภาษาอังกฤษเพื่อความแม่นยำ

## สรุปสั้น (TL;DR)
เปเปอร์นี้เปิดสาขา "surveillance video-and-language understanding" ด้วยการ re-annotate UCF-Crime ด้วย label ประโยคละเอียด + timing (ได้เป็นชุดข้อมูล **UCA**) แล้ว benchmark โมเดล multimodal ที่มีอยู่บนงานภาษาสี่งาน — พบว่าทุกตัวทำได้แย่ ซึ่งนั่นแหละคือประเด็น

- **ปัญหา:** งานวิจัยวิดีโอวงจรปิดติดอยู่แค่การ *ตรวจจับ/จำแนก* ความผิดปกติของหมวดที่กำหนดไว้ล่วงหน้า; ไม่มีชุดข้อมูลที่มี annotation ระดับประโยค งานที่ซับซ้อนกว่า (retrieval, captioning) จึงศึกษาบนภาพวงจรปิดไม่ได้เลย
- **สิ่งที่เขาทำ:** กำกับด้วยมือ 1,854 วิดีโอของ UCF-Crime ด้วย 23,542 ประโยคเหตุการณ์แบบละเอียด (เฉลี่ย 20 คำ) + เวลาเริ่ม/จบ → **UCA** แล้ว benchmark โมเดล SOTA 17 ตัวข้าม TSGV, video captioning, dense video captioning, และ multimodal anomaly detection
- **ผลลัพธ์:** โมเดลทั่วไปทำได้แย่ (TSGV R@1 IoU=0.3 ส่วนใหญ่ <10%) เผยว่า surveillance เป็นโดเมนที่ต่างและยาก; และ captioner ที่ฝึกบน UCA ใช้เป็น plug-in ช่วยดัน AUC ของ anomaly detection บน UCF-Crime จาก 84.9% (TEVAD) เป็น 85.3%

## ปัญหาและแรงจูงใจ
ช่องว่างคือ **ชุดข้อมูลที่ขาดหายไป** และทุกอย่างตามมาจากนั้น วิดีโอวงจรปิดเป็นหนึ่งในโดเมนวิดีโอที่มีผลกระทบสูงสุด (ความมั่นคงสาธารณะ) แต่ทั้งสายงานกลับมองมันเป็นปัญหา anomaly แบบ closed-set: ให้คลิปมา แล้วออกคะแนนความผิดปกติและ/หรือหนึ่งใน 13 หมวดที่กำหนดไว้ (UCF-Crime, ShanghaiTech ฯลฯ) นั่นให้แค่ "มีบางอย่างผิดปกติที่ t=42 วินาที" แต่ไม่เคยให้ *คำอธิบาย* ว่าเกิดอะไรขึ้น — ซึ่งเป็นสิ่งที่ผู้สืบสวนต้องการพอดี ขณะเดียวกันวงการ video-language กว้าง ๆ มีชุดข้อมูลระดับประโยคที่รวย (MSR-VTT, ActivityNet Captions, VATEX, DiDeMo…) ขับเคลื่อนงานอย่าง moment retrieval และ captioning — แต่ **ไม่มีตัวไหนเป็น surveillance** เหตุผลที่ไม่มีใครศึกษา surveillance video-language เป็นวงจร: ไม่มีชุดข้อมูลที่มี annotation ระดับประโยคที่งานพวกนี้ต้องการ

**ทำไมงานก่อนหน้าถึงไม่พอ (แบบเจาะจง):**
- **ชุดข้อมูล surveillance ที่มีแต่ anomaly** (UCF-Crime, ShanghaiTech, UCSD Ped, Avenue, NWPU): มีแค่ category label + timing ไม่มีภาษา — รองรับได้แค่ detection/classification
- **SAVCHOI** (ความพยายามทำ caption บน UCF-Crime อันเดียวก่อนหน้า): สรุปแค่ 300 วิดีโอและไม่มี timing ของกิจกรรมละเอียด — เล็ก/หยาบเกินไป และถูกกันออกจาก UCA อย่างชัดเจน
- **ชุดข้อมูล video-language ทั่วไป**: วิดีโอคุณภาพสูง แสงดี ผ่านการคัดสรร — ไม่เหมือนความจริงของภาพวงจรปิดที่เบลอ ความละเอียดต่ำ ยาว และรก โมเดลที่ฝึก/วัดบนนั้นจึง transfer ไม่ได้
- **MAD/TEVAD** (multimodal anomaly detection): fuse caption เข้ากับ detection อยู่แล้ว แต่ caption มาจาก SwinBERT ที่ฝึกบน VATEX ซึ่งเป็น *open-domain* — ผิดโดเมน

**ทำไมสำคัญตอนนี้:** ถ้าอยากได้ AI ที่ *อธิบาย* เนื้อหาวงจรปิดได้ (ค้น "ตอนที่มีคนทุบกระจก" สรุปเหตุการณ์) ต้องมี language supervision ในโดเมน — และนี่คือชุดข้อมูลแรกที่ให้สิ่งนั้น ทำให้ตระกูลงานทั้งชุดศึกษาได้

## วิธีการ (Method)
นี่เป็นเปเปอร์ประเภท **dataset + benchmark** ดังนั้น "วิธีการ" = UCA สร้างอย่างไร และมีโครง benchmark อะไรล้อมรอบ (ไม่มีโมเดลใหม่ ยกเว้น plug-in เล็ก ๆ ในการทดลองสุดท้าย)

**อธิบายแบบเข้าใจง่าย** ผู้เขียนเอา UCF-Crime (ชุดข้อมูล anomaly วงจรปิดจริงที่ใหญ่ที่สุด: 1,900 วิดีโอ, 13 ชนิดความผิดปกติ) กรองวิดีโอคุณภาพต่ำออก 46 คลิป (ซ้ำ, บังหนัก, เล่นเร็วผิดปกติ) แล้วให้ **annotator ที่ผ่านการฝึก 10 คน + ทีมตรวจ AI 3 คน** ดูแต่ละวิดีโอซ้ำ ๆ และเขียนคำอธิบายภาษาธรรมชาติแบบละเอียดของ *ทุก* เหตุการณ์ (ปกติหรือผิดปกติ) พร้อม timestamp เริ่ม/จบที่ความละเอียด 0.1 วินาที ควบคุมคุณภาพด้วยการตรวจทุก 100 annotation; ทั้งหมดใช้เวลา ~2 เดือน ผลคือ **UCA (UCF-Crime Annotation)**: 1,854 วิดีโอ, 110.7 ชั่วโมงที่กำกับ, 23,542 ประโยค เฉลี่ย 20.15 คำ — ซึ่งเป็นความยาวประโยคเฉลี่ย *มากที่สุด* ในบรรดาชุดข้อมูล video-language ที่เทียบได้ (ตารางที่ 1) สะท้อนความละเอียดของคำอธิบาย จากนั้นนิยามงานสี่งานบน UCA แล้วรันโมเดล SOTA ที่มีอยู่เป็น baseline

**contribution หลัก (เรียงหมายเลข):**
1. **UCA — ชุดข้อมูล surveillance video-language จากโลกจริงตัวแรก** ที่มีทั้งคำอธิบายประโยค *และ* timing ของเหตุการณ์ ละเอียด (ทุกเหตุการณ์ ไม่ใช่แค่ความผิดปกติ), ระบุตำแหน่งเวลา (0.1 วินาที), และใหญ่ (23.5k ประโยค / 110.7 ชม.) นี่คือชิ้นงานหลัก
2. **benchmark สี่งานบนวิดีโอวงจรปิด** — ตัวแรกที่ตั้ง baseline ให้ Temporal Sentence Grounding in Videos (TSGV), Video Captioning (VC), Dense Video Captioning (DVC), บวก Multimodal Anomaly Detection (MAD) โดยประเมินโมเดล SOTA 17 ตัว การพบว่าโมเดลทั่วไปล้มเหลวที่นี่ ก็เป็น contribution ในตัว (มันนิยามความท้าทาย)
3. **การสาธิตแบบ plug-and-play ว่า caption ในโดเมนช่วย detection** — "enhanced TEVAD" ที่เพิ่ม caption branch ของ SwinBERT ที่ฝึกบน UCA เข้าไปในตัวตรวจ anomaly ของ TEVAD แสดงคุณค่าเชิงปฏิบัติของ UCA นอกเหนือจากการเป็น benchmark

**รูปสำคัญ — รูปที่ 5** (enhanced TEVAD) แสดง framework ของ MAD: visual branch ร่วม (C3D feature → temporal network) ทำงานขนานกับ text branch สองอัน — branch เดิมของ TEVAD (General SwinBERT ที่ฝึกบน VATEX) และ branch ใหม่ "Surveillance SwinBERT" ที่ฝึกบน UCA — โดย caption/text embedding ถูก concat แล้วป้อนเข้า anomaly predictor ใจความ: UCA เติม *caption feature เฉพาะโดเมน* ที่เมื่อ fuse กับ visual feature แล้วปรับปรุงการให้คะแนน anomaly — คือชุดข้อมูลมีประโยชน์ต่องานคลาสสิกโดยตรง ไม่ใช่แค่งานภาษาใหม่ (รูปที่ 1 เป็นอีกรูปสำคัญ: แสดงตัวอย่าง annotation ของ UCA — query ประโยคละเอียดพร้อม timing)

**อภิธานศัพท์ (Glossary):**
- *UCA* = UCF-Crime Annotation (ชุดข้อมูลนี้)
- *TSGV* (Temporal Sentence Grounding in Videos) = ให้วิดีโอ + query ข้อความ แล้วระบุเวลาเริ่ม/จบของช่วงที่บรรยาย metric: R@K สำหรับ IoU=θ (สัดส่วน query ที่ ≥1 ในช่วง top-K ที่ทำนายทับ ground truth เกิน threshold θ)
- *VC* (Video Captioning) = สร้างหนึ่งประโยคบรรยายคลิป metric: BLEU (B1–4), METEOR (M), ROUGE-L (R), CIDEr (C)
- *DVC* (Dense Video Captioning) = ระบุตำแหน่ง *และ* caption ทุกเหตุการณ์ในวิดีโอที่ไม่ตัด เพิ่ม SODA_c (ความต่อเนื่องระดับเรื่อง) และ precision/recall ที่ IoU threshold
- *MAD* (Multimodal Anomaly Detection) = anomaly detection ที่ fuse feature caption/ข้อความกับ visual feature (งานของ TEVAD)
- *TEVAD* = โมเดล MAD baseline ที่ fuse caption ของ SwinBERT เข้ากับ anomaly detection
- *C3D / I3D / VidSwin* = ตัวสกัด feature วิดีโอที่ป้อนให้ baseline

## การทดลองและผลลัพธ์
**ชุดข้อมูล:** UCA เอง (train/val/test = 1,165 / 379 / 310 วิดีโอ; 73.7 / 16.4 / 20.6 ชม. ที่กำกับ) เทียบกับชุดข้อมูล video-language ทั่วไป 7 ชุด (ตารางที่ 1) ที่ UCA โดดเด่นเรื่องคำเฉลี่ยต่อประโยค (20.15 สูงสุด)

**Metric:** เฉพาะแต่ละงาน (ดู glossary) ข้อสังเกต: ส่วนใหญ่เป็น metric ข้อความแบบ n-gram overlap (BLEU/METEOR/ROUGE/CIDEr) บวก localization IoU/recall

**Baseline:** จงใจเลือกกว้าง — TSGV: CTRL, SCDM, A2C, 2D-TAN, LGI, MMN, MomentDiff (7 ตัว, 2017–2023) VC: S2VT, RecNet, MARN, SGN, SwinBERT, CoCap (6) DVC: TDA-CG, PDVC, UEDVC (3) MAD: TEVAD + เวอร์ชัน enhanced ของเขา ไม่มี baseline ที่เป็น VLM/LLM ขนาดใหญ่ (เปเปอร์นี้มาก่อนคลื่น Molmo/Holmes-VAU) — เป็นช่องว่างที่เห็นชัดเมื่อมองย้อนกลับ

**ผลลัพธ์หลัก — เรื่องราวคือ "ทุกอย่างยาก":**

| งาน | baseline ดีสุด | ตัวเลขสำคัญ | อ่านอย่างไร |
|---|---|---|---|
| TSGV | MMN | R@1 @IoU=0.3 = **8.68%** | grounding บนวิดีโอวงจรปิดยาว ๆ ยากมาก (ทุกตัว <10%) |
| VC | CoCap / SGN | B4 ≈ 6.5, CIDEr ≈ 21–25 | captioning ทำได้แต่ต่ำกว่าระดับ open-domain มาก |
| DVC (GT proposals) | UEDVC (C3D) | B4 = 5.49 | dense captioning อ่อน CIDEr ต่ำ → ความหลากหลายน้อย |
| MAD | **Enhanced TEVAD (ของเขา)** | AUC **85.3%** vs TEVAD 84.9% vs visual อย่างเดียว 83.1% | caption ของ UCA เพิ่ม +0.4 AUC เหนือ TEVAD, +2.2 เหนือ visual อย่างเดียว |

ผล TSGV คือพาดหัวของเรื่อง "ความท้าทาย": วิธี 2D-map (2D-TAN, MMN) ทำดีสุดเพราะจับ context เชิงเวลาได้รวยกว่า แต่แม้แต่ตัวนั้นก็อยู่ใต้ 9% R@1 ที่ IoU หลวมสุด — ความยาวและคุณภาพต่ำของวิดีโอวงจรปิดทำให้โมเดลที่จูนบนวิดีโอคัดสรรพังลง

**Ablation:** ไม่ใช่เปเปอร์ที่ ablate โมเดล สิ่งที่ใกล้ที่สุดคือการเทียบ MAD (ตารางที่ 9) ซึ่งเป็น ablation ของแหล่ง caption โดยพฤตินัย: visual อย่างเดียว (83.1) → +General SwinBERT/VATEX caption (84.9) → +Surveillance SwinBERT/UCA caption (85.3) มันแยกให้เห็นว่า *โดเมน* ของโมเดล caption สำคัญ ซึ่งเป็นสารที่ตั้งใจสื่อ การเทียบตัวสกัด feature (C3D vs I3D) โผล่ในตาราง DVC แต่ไม่ได้วางกรอบเป็น ablation

**Trade-off:** "ต้นทุน" ของเปเปอร์คือแรงงาน annotation (10 คน, ~2 เดือน) มากกว่า compute ส่วนกำไร MAD (+0.4 AUC) เล็ก และเพิ่ม caption branch ทั้งอัน — ผลตอบแทนพอประมาณเทียบกับความซับซ้อน pipeline ที่เพิ่ม แม้ผู้เขียนวางกรอบเป็น proof-of-concept

## ข้อจำกัดและการวิจารณ์
**สิ่งที่ผู้เขียนยอมรับเอง:** UCA "มีปริมาณข้อมูลไม่พอ" เพราะวิดีโอวงจรปิดเก็บยาก เขาวางแผน annotate ชุดข้อมูลใหม่ (เช่น NWPU) ในอนาคต และยอมรับว่าสถาปัตยกรรมโมเดลพื้นฐานต้องออกแบบใหม่สำหรับ surveillance (คือโมเดลสำเร็จรูปไม่เข้ากันจริง ๆ)

**ข้อสังเกตเชิงผู้ตรวจ (reviewer):**
- **การปรับปรุง MAD บางและอาจอยู่ใน noise** 84.9% → 85.3% AUC คือ +0.4 จุด รันเดียว ไม่มี error bar/seed ในฐานะหลักฐานว่า "UCA ช่วย anomaly detection" มันชวนคิดแต่ไม่สรุปได้ — การกระโดดจาก visual → +captions (83.1 → 84.9) ใหญ่กว่าและมาจาก caption ทั่วไป *ที่มีอยู่แล้ว* ของ TEVAD ดังนั้นส่วนที่ UCA ให้เพิ่มจึงเล็ก
- **ไม่มี baseline VLM/LLM สมัยใหม่** baseline ทั้งหมดเป็นโมเดลเฉพาะทางยุคก่อน 2023 (feature C3D/I3D, ข้อความ skip-thought/GloVe) คำกล่าวอ้างแกนกลาง — "โมเดลทั่วไปล้มเหลวบน surveillance" — จริงสำหรับโมเดล *เหล่านั้น* แต่คนอ่านในปี 2025 บอกไม่ได้ว่า video-LLM ที่แข็ง (InternVL2, Qwen-VL, หรือ Holmes-VAU ที่มาทีหลัง) จะทำได้แค่ไหน "ความท้าทาย" อาจเป็นผลของ baseline ที่ล้าสมัยบางส่วน (นี่คือช่องว่างที่ Holmes-VAU มาเติมทีหลังพอดี — และมัน *ใช้ caption ของ UCA ซ้ำ*)
- **metric อยู่ระดับผิว** BLEU/CIDEr/ROUGE ให้รางวัลความทับซ้อน n-gram ไม่ใช่ความถูกต้องเชิงข้อเท็จจริงของคำอธิบายเหตุการณ์ — เสี่ยงจริงสำหรับ surveillance ที่การได้ *เกิดอะไรขึ้น* ถูกต้องสำคัญกว่าถ้อยคำ
- **ความเป็นอัตวิสัย/reproducibility ของ label** คำอธิบาย free-text ละเอียดโดย annotator 10 คนย่อมแปรผัน เปเปอร์รายงานสัดส่วน POS (noun:verb:adj ≈ 2:2:1) เป็นตัวแทนความสม่ำเสมอ แต่ไม่มีคะแนน inter-annotator agreement reproducibility ของ *โมเดล* โอเค (สัญญาจะเปิด code, ใช้ setting มาตรฐาน) แต่ความสม่ำเสมอของ annotation ไม่ได้วัดเป็นตัวเลข
- **จริยธรรมจัดการสมเหตุสมผล:** มาจาก UCF-Crime สาธารณะ มีตัวเลือก annotation แบบ gender-neutral สัญญาอนุญาตใช้เพื่อการศึกษา — เป็นข้อดีสำหรับชุดข้อมูล surveillance

## ความเกี่ยวข้องและสิ่งที่ควรทำต่อ
**ความเชื่อมโยง** นี่เป็น node พื้นฐานในพื้นที่ surveillance-VAD-with-language ที่คุณกำลังสร้างในคลังนี้ ที่สำคัญคือ **UCA เป็นแหล่ง caption ที่คนทำไว้ ซึ่ง [[Holmes-VAU Towards Long-term Video Anomaly Understanding at Any Granularity]] นำมาใช้ซ้ำ** เพื่อ seed clip caption ของ UCF-Crime ใน data engine ของ HIVAU-70k — ดังนั้นเปเปอร์นี้เป็นโครงสร้างพื้นฐานต้นน้ำของ Holmes-VAU มันยังเป็นส่วนเติมระดับชุดข้อมูลให้ [[Harnessing Large Language Models for Training-free Video Anomaly Detection]] (LAVAD): LAVAD สร้าง caption ด้วย VLM ทั่วไปตอน test; UCA เถียงว่า caption ในโดเมนสำคัญ ซึ่ง captioner open-domain ของ LAVAD มองข้าม และมันสร้างแรงจูงใจว่าทำไม captioner surveillance ที่เปิดและ grounded อย่าง [[Molmo and PixMo Open Weights and Open Data for State-of-the-Art Vision-Language Models]] ถึงมีค่าที่นี่ ถ้างานคุณเกี่ยวกับ surveillance video captioning หรือ grounding UCA น่าจะเป็นข้อมูล train/eval ของคุณ และ benchmark สี่งานของมันเป็นโครงเปรียบเทียบของคุณ

**สิ่งที่ควรทำต่อ (Action items):**
- [ ] เอา UCA จาก https://xuange923.github.io/Surveillance-Video-Understanding แล้วเช็ครูปแบบ annotation (ประโยค + timing 0.1 วินาที) ว่าเข้ากับ pipeline ของคุณไหม
- [ ] รัน baseline TSGV หรือ VC สักตัวเพื่อยืนยันพื้น <10%/CIDEr ต่ำนั้นด้วยตัวเอง แล้ว benchmark video-LLM สมัยใหม่เทียบกับมัน ดูว่า "ความท้าทาย" เป็นแค่ baseline ล้าสมัยแค่ไหน
- [ ] ไล่ดูว่า Holmes-VAU ใช้ caption ของ UCA อย่างไรกันแน่ (มันใช้แค่ subset ของ UCF-Crime) เพื่อเข้าใจ lineage ของข้อมูลก่อนต่อยอดตัวใดตัวหนึ่ง
- [ ] พิจารณาว่า eval ที่แข็งกว่า (LLM-as-judge) คุ้มจะเพิ่มไหม เพราะ BLEU/CIDEr วัดความถูกต้องของคำอธิบาย surveillance ได้น้อยไป

## คำถามที่ยังค้างคา
- ไม่ชัดในเปเปอร์: inter-annotator agreement / ความสม่ำเสมอของคำอธิบาย free-text — สัดส่วน POS เป็นตัวแทนที่อ่อน; จริง ๆ UCA มี noise แค่ไหน
- ไม่ชัดในเปเปอร์: วิดีโอ UCF-Crime ตัวไหน map ไป train/val/test และหมวดความผิดปกติสมดุลข้าม split อย่างไร (ผลักไป appendix) — สำคัญต่อการนำไปใช้ซ้ำอย่างเป็นธรรม
- ไม่ชัดสำหรับผม: ผล "โมเดลทั่วไปล้มเหลว" มาจากความยากแท้จริงของ surveillance เท่าไหร่ vs. ตัวสกัด feature ที่อ่อน (C3D/skip-thought) — backbone สมัยใหม่จะปิดช่องว่างได้ไหม
- video-LLM สมัยใหม่ (หรือ Holmes-VAU) ที่ benchmark บนงาน TSGV/VC/DVC ของ UCA จะเอาชนะ baseline ล้าสมัยเหล่านี้ด้วยระยะห่างมากจริงไหม หรือ surveillance ยังยากแม้กับพวกมัน

## อ่านต่อ (Read Next)
- [[Real-world Anomaly Detection in Surveillance Videos]] — Sultani et al. (CVPR 2018, arXiv:1801.04264); เปเปอร์ UCF-Crime ที่ UCA นำมา re-annotate — เป็นแหล่งของวิดีโอทั้งหมดและหมวดความผิดปกติ 13 ชนิด
- [[TEVAD Improved Video Anomaly Detection with Captions]] — Chen et al. (CVPR 2023 workshop); baseline MAD ที่เปเปอร์นี้ต่อยอด framework fuse-caption ด้วย captioner เฉพาะโดเมน surveillance
- [[SwinBERT End-to-End Transformers with Sparse Attention for Video Captioning]] — Lin et al. (CVPR 2022, arXiv:2111.13196); backbone captioning ที่ใช้ทั้งเป็น VC baseline และเป็นโมเดล caption plug-in ในการทดลอง MAD
