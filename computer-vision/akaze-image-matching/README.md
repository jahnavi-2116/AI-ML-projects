# Image Similarity with AKAZE Features

**Goal:** tell whether two images show the same object, even with changes in angle or lighting.

**Steps:** converted both images to grayscale, detected AKAZE keypoints and binary descriptors, matched them with a brute-force Hamming matcher, and drew the best matches. A Gradio app takes two uploaded images and shows the matches.
