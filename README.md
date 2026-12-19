
# FlashVSR+ Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Supankan/FlashVSR-Plus-Colab/blob/main/FlashVSR_Plus_Colab.ipynb)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-Enabled-76B900?logo=nvidia&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

An easy-to-use Google Colab implementation of **FlashVSR+** for AI-powered video super-resolution and enhancement, featuring automated environment setup, configurable inference parameters, segmented video processing, and direct video uploads and downloads.

Upload a video, configure the enhancement settings, and download the enhanced result directly from your browser.

No local GPU or manual dependency installation required.

---

## Features

- **Automated environment setup** — Installs dependencies and downloads model weights.
- **Dual-model support** — Choose between Base and Turbo models.
- **Configurable output resolution** — Supports output long-edge resolutions up to 3840 pixels.
- **Segmented processing** — Processes videos incrementally to manage GPU memory.
- **Preview mode** — Test enhancement settings on a selected portion of a video.
- **Full video processing** — Enhance complete videos using the same workflow.
- **Aspect ratio preservation** — Supports landscape and portrait videos.
- **Color correction** — Optional color correction during enhancement.
- **Audio preservation** — Re-encodes the first available audio track to AAC.
- **Configurable encoding** — Adjustable encoding presets and CRF values.
- **Direct upload and download** — Google Drive is not required.
- **Runtime reuse** — Reuse downloaded models and uploaded videos within the same session.

---

## Quick Start

### 1. Open the notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Supankan/FlashVSR-Plus-Colab/blob/main/FlashVSR_Plus_Colab.ipynb)

### 2. Configure the runtime

Navigate to:

**Runtime → Change runtime type → A100 GPU**

A GPU supporting BF16 computation is required. An NVIDIA A100 is recommended.

### 3. Run the environment setup

Execute the **One-Time Environment Setup** cell.

This will:

- Install the required dependencies.
- Retrieve the FlashVSR+ implementation.
- Download the selected model weights.
- Verify GPU compatibility.
- Prepare the inference environment.

This step only needs to be completed once per runtime.

### 4. Configure and enhance

Navigate to the **Upload → Enhance → Download** cell.

1. Select your preferred model.
2. Configure the output resolution.
3. Adjust processing and encoding parameters.
4. Select Preview or Full processing mode.
5. Run the cell.
6. Upload your video when prompted.

The enhanced video will be exported and downloaded automatically if enabled.

> [!TIP]
> Start with a five-second preview before processing an entire video. This helps evaluate enhancement quality, GPU memory requirements, and processing speed.

---

## Processing Pipeline

```mermaid
flowchart TD
    A[Video Upload] --> B[Video Analysis]
    B --> C[Resolution and Frame Rate Preparation]
    C --> D[FlashVSR+ Inference]
    D --> E[Optional Color Correction]
    E --> F[Video Encoding]
    F --> G[Audio Integration]
    G --> H[Final MP4 Export]
    H --> I[Download]
```

---

## Model Selection

| Model | Priority | Recommended Use |
|---|---|---|
| **Base** | Enhancement quality | Final exports and quality-focused processing |
| **Turbo** | Inference speed | Rapid previews, experimentation and longer videos |

Both models can be downloaded during the initial environment setup, allowing users to switch between them within the same runtime.

---

## Configuration Reference

### Enhancement Settings

| Parameter | Available Values | Description |
|---|---|---|
| `model` | `base`, `turbo` | FlashVSR+ model variant |
| `long_edge` | 960–3840 | Target resolution of the longest output dimension |
| `segment_frames` | 4, 8, 12, 16, 20, 24, 28 | Number of frames processed per segment |
| `temporal_compression` | 1, 2, 4 | Temporal compression factor |
| `color_correction` | True / False | Enables optional color correction |

### Encoding Settings

| Parameter | Description |
|---|---|
| `intermediate_preset` | Encoding speed for intermediate video processing |
| `final_preset` | Encoding speed for the final output |
| `crf` | Constant Rate Factor controlling final encoding quality and file size |

### Video Settings

| Parameter | Description |
|---|---|
| `processing_mode` | Select between Preview and Full processing |
| `preview_start` | Preview starting position in seconds |
| `preview_seconds` | Duration of the preview in seconds |
| `upload_new_video` | Upload a new video or reuse the previous input |

### Output Settings

| Parameter | Description |
|---|---|
| `auto_download` | Automatically download the completed video |
| `show_preview` | Display the enhanced video inside Colab |
| `delete_input_after_success` | Remove the uploaded source after successful processing |

---

## Output Resolution

The `long_edge` parameter determines the longest dimension of the output video while preserving its aspect ratio.

### Available Resolutions

| Long Edge | Example Landscape Output (16:9) | Example Portrait Output (9:16) |
|---:|---:|---:|
| 960 | 960 × 540 | 540 × 960 |
| 1280 | 1280 × 720 | 720 × 1280 |
| 1536 | 1536 × 864 | 864 × 1536 |
| 1664 | 1664 × 936 | 936 × 1664 |
| 1920 | 1920 × 1080 | 1080 × 1920 |
| 2048 | 2048 × 1152 | 1152 × 2048 |
| 2560 | 2560 × 1440 | 1440 × 2560 |
| 3840 | 3840 × 2160 | 2160 × 3840 |

Actual output dimensions depend on the source aspect ratio and rounding requirements.

> [!IMPORTANT]
> The long edge specifies the target output resolution rather than an upscale multiplier. Select a value greater than the original video's longest dimension when upscaling.

---

## Recommended Starting Configurations

The following configurations are suggested starting points. Actual performance and memory consumption depend on the selected GPU, input video, and model.

| Setting | Quick Preview | Balanced | High Quality |
|---|---|---|---|
| Model | Turbo | Base | Base |
| Long Edge | 960 | 1920 | 2560 |
| Segment Frames | 8 | 12 | 8 |
| Temporal Compression | 2 | 2 | 2 |
| Color Correction | False | False | Optional |
| Intermediate Preset | Ultrafast | Veryfast | Veryfast |
| Final Preset | Veryfast | Fast | Medium |
| CRF | 20 | 16 | 14 |
| Processing Mode | Preview | Full | Full |

These configurations have not been independently benchmarked. Reduce the resolution or segment size if GPU memory becomes insufficient.

---

## Encoding Quality

The Constant Rate Factor (`crf`) controls the final H.264 encoding quality.

| CRF | Relative Quality | Relative File Size |
|---|---|---|
| 12–14 | Very high | Very large |
| 15–17 | High | Large |
| 18–20 | Balanced | Moderate |
| 21–23 | Moderate | Smaller |
| 24–28 | Lower | Small |

Lower CRF values generally produce higher-quality outputs at the expense of larger file sizes.

CRF affects the final encoding quality. It does not increase the underlying model's ability to reconstruct detail.

---

## Hardware Requirements

| Component | Requirement |
|---|---|
| Platform | Google Colab |
| GPU | NVIDIA GPU with BF16 support |
| Recommended GPU | NVIDIA A100 |
| Framework | PyTorch |
| Video Processing | FFmpeg |
| Storage | Sufficient space for model weights and intermediate files |
| Google Drive | Not required |

GPU availability depends on your Google Colab subscription and available resources.

---

## Output Format

| Property | Specification |
|---|---|
| Container | MP4 |
| Video Codec | H.264 (libx264) |
| Audio Codec | AAC, when audio is available |
| Aspect Ratio | Preserved |
| Resolution | User-configurable |
| Output Directory | `/content/FlashVSR_results/` |

Completed videos can also be downloaded manually from the Colab file browser.

---

## Troubleshooting

### CUDA Out of Memory

- Reduce `segment_frames`.
- Reduce `long_edge`.
- Close unnecessary GPU workloads.
- Restart the runtime if necessary.
- Select a GPU with more VRAM.

### Processing Is Too Slow

- Switch to the Turbo model.
- Reduce the target resolution.
- Use faster encoding presets.
- Test settings using Preview mode.

### Insufficient Disk Space

- Remove unnecessary files from the runtime.
- Download completed outputs and remove local copies.
- Reduce the processing duration or resolution.

Intermediate lossless video files can be significantly larger than the original input.

### Automatic Download Does Not Start

Open the Colab file browser and navigate to:

```text
/content/FlashVSR_results/
```

Download the completed MP4 file manually.

### Reprocessing the Same Video

Disable `upload_new_video` to reuse the previously uploaded source, provided it still exists in the current runtime.

---

## Limitations

- Designed primarily for standard SDR video.
- HDR preservation is not supported.
- Variable frame rates are normalized during processing.
- Only the first available audio track is retained.
- Subtitles and additional media tracks are omitted.
- Processing speed depends on GPU availability and configuration.
- Interrupted processing jobs must be restarted.
- Uploaded files and cached models are lost when the Colab runtime is deleted.
- AI-generated details may differ from the original footage.

Video super-resolution can reconstruct plausible visual details that were absent from the source. Enhanced footage should not be treated as a guaranteed factual reconstruction.

---

## Technologies Used

- [FlashVSR+](https://github.com/OpenImagingLab/FlashVSR_Plus)
- [PyTorch](https://pytorch.org/)
- [CUDA](https://developer.nvidia.com/cuda-zone)
- [FFmpeg](https://ffmpeg.org/)
- [Hugging Face](https://huggingface.co/)
- [Google Colab](https://colab.research.google.com/)

---

## Acknowledgements

This repository provides a Google Colab interface and processing workflow built around the original FlashVSR+ implementation.

All credit for the underlying model architecture, research, and pretrained weights belongs to the original authors.

### Original Research

**FlashVSR+: Efficient Video Super-Resolution via Hybrid Attention and Reward-Yield Distribution Matching**

- [Official FlashVSR+ Repository](https://github.com/OpenImagingLab/FlashVSR_Plus)
- [Official Pretrained Model Weights](https://huggingface.co/ruchangyao/FlashVSR_plus)
- [OpenImagingLab](https://github.com/OpenImagingLab)

Please refer to the original repositories for applicable licensing terms and model usage restrictions.

---

## Contributing

Issues, suggestions, performance reports, and pull requests are welcome.

When reporting an issue, please include:

- GPU model and available VRAM
- Input video resolution and duration
- Selected model variant
- Enhancement and encoding settings
- Relevant error messages

---

## Maintainer

**[Supankan](https://github.com/Supankan)**

If you find this notebook useful, consider giving the repository a ⭐.
