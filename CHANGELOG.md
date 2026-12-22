# Changelog

## Ver.1.0.8B

### Setup
- Fixed an issue where the Setup tab was not displayed correctly.


## Ver.1.0.8

### Setup
- Improved the initial setup process by providing clearer instructions on where to obtain the required files.
- Added automatic detection of missing models and custom nodes, allowing users to select and download supported files directly from the Setup tab.

### Video
- Added support for ComfyUI-MiniMaxH3-Accelerator.

### Voice
- Added support for Irodori-TTS-v5-Small-PDD (4-step and 2-step).
- Added support for the 24kHz Decoder.


## v1.0.7 (Changes from v1.0.6)

### Music: Support for ACE Music Flash
- Added a model capable of generating songs with vocals (switch via ⚙Settings > Music).
- Added a **Lyrics** field (displayed when using ACE-Step / Flash; leave blank for instrumental tracks).
- Prompt expansion now uses an "overwrite prompt field" approach (can be reverted using the ↩ button).
- Requirements: ComfyUI (version from 2026/12/11 or later) + `ace_music_v1_flash_int8_convrot.safetensors`.
- Note: Source audio and negative prompts are not supported.

### Video: Support for GGUF Version (Optional; disabled by default)
- Enable via "GGUF Mode" under ⚙Settings > Video.
- Requirements: ComfyUI-GGUF + Ref2VA GGUF model + ComfyUI launch option `--bf16-unet`.
- Q3 or higher is recommended (Q2_K results in noise).
- Processing time per step is approximately twice as long compared to the standard version (tested on an RTX 3060 12GB). The standard version is recommended for general use.

### Video: Other Updates
- Added selectable attention optimization methods (None / SageAttention / Block Sparse Attention).
- Seed selection feature (generate three previews, then choose one for the final output).
- Added support for residual caching (experimental; requires a separately distributed node).
- Option to save without audio (useful for troubleshooting errors).

## Ver.1.0.6
Added

- Voice: Support for Irodori-tts-v5 has been added; you can switch from v4 in the settings screen.

To use it, you will need the comfy_IrodoriTTS_v5 custom node.
Please download the ZIP file if you wish to use it.
(It is not required if you do not intend to use it.)

You can find the ZIP file and installation instructions on the repository's main page.

## Ver.1.0.5

### Added
- Image: Implemented batchcount allowing for the queuing of up to 800 image generation tasks at once.

- Music: Introduction of music generation capabilities via Acestep v1.5
- Added fields for BPM and key; while intended for Acestep, in Stable Audio, these will be appended to the prompt.

### Fixed
- Image: ClipSkip has been moved to the settings screen.

## v1.0.2

### Added
- Version display added to all tabs
- Added a reference audio panel for Music Generation

## v1.0.1

### Fixed
- Fixed an issue with prompt autocomplete
- Updated README documentation

## v1.0.0

### Initial Release
- Text-to-Image (T2I)
- Image-to-Image (I2I)
- Video Generation (MiniMax H3)
- Voice Generation (Irodori-TTS)
- Music Generation (Stable Audio 3)
- PNG Info Import
- LoRA Management
