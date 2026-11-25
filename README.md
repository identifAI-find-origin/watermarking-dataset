# Watermarking, Provenance and AI Image Detection

This repository provides the image samples used in identifAI’s comparative study of watermarking, signed provenance and content-based AI image detection.

The study evaluates Google SynthID, an open-source MetaSeal implementation from Meta’s VideoSeal repository, C2PA credentials, and identifAI Revelio across eight related datasets of Gemini-generated images.

Its purpose is to examine how identification changes after watermark application, watermark-removal treatments and provenance signing.

**All images in the eight datasets are AI-generated, regardless of whether a watermark or provenance credential is detected.**

## Download the samples

[Download the dataset archive (1.6 GB)](https://github.com/identifAI-find-origin/watermarking-dataset/releases/download/v1.0.0/watermarking-dataset.zip)

The ZIP archive containing the script is password-protected and encrypted using AES-256. You may need a modern archive manager that supports AES-encrypted ZIP files to extract its contents. To request a password, please complete the [download form on the identifAI website](https://identifai.net/identifai-white-papers-deepfake-detection).

The archive contains the samples from datasets `001` through `008`, described below.

Preserve the original files when evaluating watermark or provenance detection. Re-encoding, resizing, taking screenshots or stripping metadata can change the evidence being assessed.

## Technologies evaluated

### Google SynthID

SynthID embeds an invisible watermark in supported AI-generated content. The study evaluates its detection through the SynthID Detector portal at synthid.com.

Results retain three distinct outcomes: `detected`, `not_detected` and `Unsure`.

### MetaSeal / VideoSeal

“MetaSeal” refers to the open-source implementation used in this experiment, based on Meta’s VideoSeal repository.

The study evaluates watermark detection before and after treatments intended to remove that watermark.

**Meta’s proprietary Content Seal deployment was not tested. These results apply only to the tested open-source implementation.**

### C2PA

C2PA provides signed provenance information associated with a file. Unlike an image classifier, it does not determine artificial origin by analysing pixels.

In this study, C2PA-based identification refers to recognition through the synthetic-origin information associated with the applied credentials. A C2PA signature alone does not imply that an arbitrary image is AI-generated.

### identifAI Revelio

Revelio performs content-based AI image classification. It was evaluated across all eight datasets to assess whether synthetic images remained identifiable after changes to their watermark and provenance signals.

## Dataset structure

The datasets share a common source collection. Each derived set follows the processing path shown below.

| Dataset | Parent | Description |
| --- | --- | --- |
| `001` | — | Original Gemini-generated images carrying SynthID |
| `002` | `001` | Images subjected to a SynthID-removal treatment |
| `003` | `001` | Original images with an additional MetaSeal watermark |
| `004` | `003` | Images subjected to a MetaSeal-removal treatment |
| `005` | `002` | SynthID-treated images with an additional MetaSeal watermark |
| `006` | `005` | Images subjected to a MetaSeal-removal treatment |
| `007` | `001` | Original images with applied C2PA credentials |
| `008` | `002` | SynthID-treated images with applied C2PA credentials |

“Removal treatment” describes the intended operation. It does not imply that removal succeeded for every image or that every physical trace of the watermark was eliminated.

The study also includes a separate C2PA metadata-removal control. Its results are reported separately from the eight datasets; sets `007` and `008` represent signed files before metadata removal.

## Using the dataset

When conducting your own evaluation:

1. Keep an unchanged copy of the extracted samples.
2. Use the dataset lineage to compare corresponding processing conditions.
3. Record the detector version, configuration, thresholds and evaluation date.
4. Keep uncertain outcomes and processing errors separate from negative results.
5. Report results by dataset rather than relying only on an overall rate.
6. Keep variants of the same source image together when creating training and evaluation splits, to avoid leakage.

The ground-truth label for every image in sets `001`–`008` is **AI-generated**. Watermark presence is a separate property, not the ground-truth origin label.

## Scope and limitations

The study covers Gemini-generated still images and the processing paths described above.

It does not establish performance across all generators, transformations or adversarial attacks. Since the datasets contain synthetic images, the reported classification rates do not measure false positives on non-AI images or precision in mixed real-world traffic.

Observed 100% detection within this collection is not a universal guarantee. Re-evaluation with different detector versions or settings may produce different results.

This study was conducted by identifAI and includes its own detector, Revelio.

## References

- [Google SynthID](https://deepmind.google/models/synthid/)
- [Meta VideoSeal repository](https://github.com/facebookresearch/videoseal)
- [C2PA specifications](https://spec.c2pa.org/)
