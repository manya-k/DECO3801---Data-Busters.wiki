# Prerequsites
- should be able to get image_text for each generated option from database.

# Strategy
Once the question and four options are generated, starting the generation of 4 images right away in the background, if user makes a choice, serve that if the image is already ready, otherwise wait for maximum 25 seconds for image fetching, if failed, show a fallback image (image displayed for the last question).

# Workflow
<img width="1098" height="844" alt="new_image_flow drawio" src="https://github.com/user-attachments/assets/ddb9c2d4-767c-444a-ac24-2a2f1d0bb1ff" />

# Performance Verification
Takes around 2 mins to generate 4 images. If user is given enough time to consider questions, should be able to display image once a choice is made.