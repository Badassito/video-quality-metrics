# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Video Quality Metrics (VQM) is a Python tool that analyzes video encoding quality by transcoding videos and calculating quality metrics (VMAF, PSNR, SSIM, MS-SSIM). It helps determine optimal encoding settings by comparing different CRF values or encoder presets.

## Development Commands

### Running the Tool

```bash
# Basic usage - compare CRF values
python main.py -ovp <video_path> -crf 20 23 26

# Compare presets with specific CRF
python main.py -ovp <video_path> -e libsvtav1 -crf 26 -p 6 7 8

# Overview mode (sample video at intervals)
python main.py -ovp <video_path> -i 60 -cl 1 -crf 20 23

# No transcoding mode (analyze existing transcoded video)
python main.py -ntm -ovp original.mp4 -tvp transcoded.mp4

# With additional metrics
python main.py -ovp <video_path> -crf 20 23 -psnr -ssim

# Show FFmpeg commands being run
python main.py -ovp <video_path> -crf 20 -sc
```

### Setup

```bash
# Install Python dependencies
pip install -r requirements.txt

# Verify FFmpeg installation with required libraries
ffmpeg -version  # Should include libvmaf 2.1.1+, libx264, libx265, libsvtav1
```

## Architecture

### Main Workflow

1. **main.py** - Entry point that orchestrates the entire process:
   - Parses and validates arguments via `args.py` and `arguments_validator.py`
   - Extracts video info (framerate, bitrate, duration) using `VideoInfoProvider`
   - Handles three modes: CRF comparison, Preset comparison, or No-transcoding mode
   - Creates output folders, encodes videos, calculates metrics, generates tables and graphs

2. **FFmpeg Process Factory Pattern** (`ffmpeg_process_factory.py`):
   - `EncodingArguments` - Builds FFmpeg encoding command arguments
   - `LibVmafArguments` - Builds FFmpeg libvmaf filter arguments
   - `FfmpegProcessFactory` - Creates FFmpeg processes
   - `FfmpegProcess` - Executes FFmpeg commands with progress tracking

3. **Core Modules**:
   - `encode_video.py` - Handles video encoding with timing
   - `libvmaf.py` - Runs libvmaf filter to calculate quality metrics
   - `metrics.py` - Parses JSON output, calculates statistics, creates graphs and comparison tables
   - `overview.py` - Creates sampled overview videos (clips at regular intervals)

4. **Utilities** (`utils.py`):
   - `Logger` - Logging to both file and console
   - `Timer` - Encoding time measurement
   - `VideoInfoProvider` - Extracts video metadata via ffprobe
   - Helper functions for graphing, progress bars, formatting

### Operation Modes

**CRF Comparison Mode** (multiple CRF values):
- Encodes the video at each CRF value using a single preset
- Calculates metrics for each encoding
- Outputs comparison table and CRF vs VMAF bar graph

**Preset Comparison Mode** (multiple presets):
- Encodes the video with each preset using a single CRF
- Calculates metrics for each encoding
- Outputs comparison table and Preset vs VMAF bar graph

**No Transcoding Mode** (`-ntm`):
- Skips encoding, analyzes an already-transcoded video
- Requires both original (`-ovp`) and transcoded (`-tvp`) paths

**Overview Mode** (`-i` and `-cl`):
- Creates a lossless overview video by sampling clips at regular intervals
- Used as the reference for subsequent encoding/analysis
- Incompatible with `-t` (encode-length)

### Key Design Patterns

- **Factory Pattern**: `FfmpegProcessFactory` creates appropriate FFmpeg process configurations
- **Builder Pattern**: `EncodingArguments` and `LibVmafArguments` build complex FFmpeg command arguments
- **Provider Pattern**: `VideoInfoProvider` encapsulates ffprobe metadata extraction

### Encoders

Supported encoders (via `-e`/`--video-encoder`):
- `libx264` - H.264 (default CRF: 23)
- `libx265` - H.265/HEVC (default CRF: 28)
- `libsvtav1` - SVT-AV1 (default CRF: 26, **default encoder**)

Presets:
- x264/x265: ultrafast, superfast, veryfast, faster, fast, medium, slow, slower, veryslow
- SVT-AV1: -1 to 13 (numeric presets for speed/quality tradeoff)

### VMAF Models

VMAF model files are located in `vmaf_models/`:
- `vmaf_v0.6.1.json` - Standard VMAF model (default, set in `libvmaf.py:7`)
- `vmaf_4k_v0.6.1.json` - 4K VMAF model

To use a different model, modify `model_file_path` in `libvmaf.py`.

### Output Structure

Each run creates a folder structure:
```
(<video_filename>)/ or <output_folder>/
├── CRF Comparison/ or Preset Comparison/
│   ├── Table.txt                    # Comparison table
│   ├── CRF vs VMAF.png             # Bar graph
│   ├── CRF <value>/                # Per-encoding folders
│   │   ├── CRF <value>.mp4
│   │   ├── Metrics of each frame.json
│   │   ├── VMAF.png                # Per-frame graph
│   │   ├── PSNR.png                # (if -psnr)
│   │   └── SSIM.png                # (if -ssim/-msssim)
```

## Important Implementation Notes

1. **Video Filters**: When `--video-filters` is specified, filters are applied to both encoding and VMAF calculation
2. **Frame Rate Handling**: FPS is extracted as both fraction and float; fraction used for FFmpeg, float for frame count calculations
3. **Progress Tracking**: `show_progress_bar()` parses FFmpeg progress output to update tqdm progress bar
4. **Escape Characters**: JSON file paths in libvmaf filter require escaping special characters (`'`, `:`, `,`, `[`, `]`)
5. **Container Compatibility**: M4V container doesn't support H.265, automatically changed to MP4 (main.py:62-63)
6. **Subsample**: `-subsample` controls VMAF's n_subsample option (calculate metrics every nth frame)

## Requirements

- Python 3.6+
- FFmpeg built with:
  - libvmaf 2.1.1 or higher
  - Encoder libraries: libx264, libx265, and/or libsvtav1
  - FFprobe (for metadata extraction)
