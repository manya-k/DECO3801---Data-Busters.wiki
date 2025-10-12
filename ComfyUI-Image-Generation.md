# ComfyUI Image Generation

## Overview

This system generates AI images for game options using ComfyUI with the DreamShaper v7 model. Images are generated in the background and served when users make choices, with fallback strategies for timeouts.

## Prerequisites

### 1. Install ComfyUI
Download from [ComfyUI official website](https://www.comfy.org/download)

### 2. Download DreamShaper Model
Get DreamShaper v7 from [Civitai](https://civitai.com/models/4384?modelVersionId=109123)

### 3. Setup Model
Place `dreamshaper_7.safetensors` in:
```
ComfyUI/models/checkpoints/dreamshaper_7.safetensors
```

### 4. Start ComfyUI Server
ComfyUI must run on **port 8000** :

```bash
cd /path/to/ComfyUI
python main.py --port 8000
```

## Architecture

### Flow Diagram
<img width="1098" height="844" alt="new_image_flow drawio" src="https://github.com/user-attachments/assets/ddb9c2d4-767c-444a-ac24-2a2f1d0bb1ff" />

### Pipeline Overview
```
LLM Description → Clean Text → ComfyUI Workflow → PNG Bytes → Media Storage → URL
```

## ComfyUI Endpoints

### 1. Submit Render Job
**POST** `http://127.0.0.1:8080/prompt`

Submits a workflow for image generation.

**Request Body:**
```json
{
  "prompt": {
    "3": { "inputs": {...}, "class_type": "KSampler" },
    "4": { "inputs": {...}, "class_type": "CheckpointLoaderSimple" },
    "5": { "inputs": {...}, "class_type": "EmptyLatentImage" },
    "6": { "inputs": {...}, "class_type": "CLIPTextEncode" },
    "7": { "inputs": {...}, "class_type": "CLIPTextEncode" },
    "8": { "inputs": {...}, "class_type": "VAEDecode" },
    "9": { "inputs": {...}, "class_type": "SaveImage" }
  },
  "client_id": "uuid-string"
}
```

**Response:**
```json
{
  "prompt_id": "980ebb00-073e-4393-901d-14701f2ad6f3"
}
```

### 2. Check Image Status
**GET** `http://127.0.0.1:8080/history/{prompt_id}`

Polls for completion status.

**Response (In Progress):**
```json
{}
```

**Response (Complete):**
```json
{
  "980ebb00-073e-4393-901d-14701f2ad6f3": {
    "outputs": {
      "9": {
        "images": [
          {
            "filename": "ComfyUI_00001_.png",
            "subfolder": "",
            "type": "output"
          }
        ]
      }
    },
    "status": {
      "status_str": "success",
      "completed": true
    }
  }
}
```

### 3. Fetch Generated Image
**GET** `http://127.0.0.1:8080/view`

Retrieves the PNG file.

**Query Parameters:**
- `filename`: e.g., `ComfyUI_00001_.png`
- `subfolder`: e.g., `` (empty string)
- `type`: e.g., `output`

**Example:**
```
http://127.0.0.1:8080/view?filename=ComfyUI_00001_.png&subfolder=&type=output
```

**Response:** Binary PNG data

## Workflow Configuration

The system uses a custom workflow based on Stable Diffusion 1.5:

### Node Structure

| Node | Type | Purpose |
|------|------|---------|
| Node 3 | KSampler | Controls sampling steps and parameters |
| Node 4 | CheckpointLoaderSimple | Loads DreamShaper v7 model |
| Node 5 | EmptyLatentImage | Defines image dimensions |
| Node 6 | CLIPTextEncode | Positive prompt (world description) |
| Node 7 | CLIPTextEncode | Negative prompt (unwanted elements) |
| Node 8 | VAEDecode | Decodes latent to image |
| Node 9 | SaveImage | Saves final output |

### Current Settings

```python
# Node 3 - KSampler
"seed": 49289279412421,
"steps": 20,
"cfg": 8,
"sampler_name": "euler_ancestral",
"scheduler": "normal",
"denoise": 1

# Node 5 - Image Dimensions
"width": 512,
"height": 512,

# Node 6 - Positive Prompt
"text": "[Generated world description]"

# Node 7 - Negative Prompt
"text": "text, watermark"
```

### Prompt Processing

World descriptions are processed before submission:
1. **Whitespace normalization**: Multiple spaces reduced to single space
2. **Truncation**: Limited to 60 words (77 token limit for CLIP encoder)
3. **Injection**: Clean prompt inserted into Node 6

**Example Prompt:**
```
A glowing futuristic plaza with holographic stalls and flowing light, silhouettes trading radiant memory orbs, mood vibrant and optimistic, speculative art, cinematic, neon reflections, painterly surreal textures.
```

## Strategy & Timing

### Background Generation
When a question and 2 options are generated:
1. Image generation starts **immediately** in background
2. Generation takes ~2 minutes for 2 images
3. If user makes choice before generation completes:
   - **Ready**: Serve generated image
   - **Not ready**: Wait up to 25 seconds
   - **Timeout**: Display fallback (previous turn's image)

### Fallback Strategy
If image generation fails or times out:
- **First turn**: Use `static/fallback_first_turn.png`
- **Subsequent turns**: Use previous turn's displayed image
- User experience remains uninterrupted

## File Storage

### Image Path Pattern
```
backend/media/comfyui/output/session{sid}_turn{tid}_option_{label}_world.png
```

**Example:**
```
backend/media/comfyui/output/session1_turn3_option_B_world.png
```

### Public URL Pattern
```
http://127.0.0.1:9000/media/comfyui/output/session1_turn3_option_B_world.png
```

## Database Models

### ImageRender
Tracks generation status for each option:

```python
{
  'option_id': 3,
  'status': 'pending' | 'ready' | 'failed',
  'image_rel': 'comfyui/output/...',
  'created_at': timestamp
}
```

## Code Architecture

### Module Overview

| Module | Purpose |
|--------|---------|
| `comfyui_client.py` | ComfyUI API communication |
| `render_pipeline.py` | Orchestrates full render flow |
| `save.py` | File path and storage utilities |
| `status.py` | Status polling logic |
| `display.py` | User choice handling and fallbacks |

### Key Functions

**comfyui_client.py:**
- `clean_llm_description()`: Sanitize and truncate prompts
- `build_prompt_payload()`: Create workflow JSON
- `enqueue_render()`: Submit to ComfyUI
- `get_image_location()`: Poll for completion
- `fetch_png_bytes()`: Download PNG

**render_pipeline.py:**
- `generate_two_images_blocking()`: Render images for a turn

**display.py:**
- `display_by_option()`: Handle user choice with timeout/fallback