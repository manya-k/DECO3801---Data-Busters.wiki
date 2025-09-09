# Prerequsites
- should be able to get image_text for each generated option from database.
- download ComfyUI from [ComfyUI official](https://www.comfy.org/download)
- download dreamshaper v7 model from [civitai](https://civitai.com/models/4384?modelVersionId=109123)
- put the downloaded dreamshaper_7.safetensors under ComfyUI/models/checkpoints
- have ComfyUI running on port 8000, use the default text to image workflow, load the checkpoint in node 1 

# Strategy
Once the question and four options are generated, starting the generation of 4 images right away in the background, if user makes a choice, serve that if the image is already ready, otherwise wait for maximum 25 seconds for image fetching, if failed, show a fallback image (image displayed for the last question).

# Endpoints
- post payload: http://127.0.0.1:8000/prompt
`body = {'prompt': prompt_payload['prompt'], 'client_id': CLIENT_ID}
    response = requests.post(f'{COMFYUI_BASE_URL}/prompt', json = body)`
- retrieve image location: http://127.0.0.1:8000/history
- fetch PNG bytes: http://127.0.0.1:8000/view

# Workflow
<img width="1098" height="844" alt="new_image_flow drawio" src="https://github.com/user-attachments/assets/ddb9c2d4-767c-444a-ac24-2a2f1d0bb1ff" />

# Performance Verification
Takes around 2 mins to generate 4 images. If user is given enough time to consider questions, should be able to display image once a choice is made.