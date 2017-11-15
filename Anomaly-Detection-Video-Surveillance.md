# Anomaly Detection for Video Surveillance Applications
### Carmen E. Au, Sandra Skaff and James J. Clark, University Motreal Canada

## Abstract
- In their approach they used a compression based similarity measure to determine similarity between images in a video sequence
- Helps combat the issues around heavy computation and storage demands for video surveillance 

## Introduction 
- Proposed solution removes the security guard from having to detect anomolies and places it on the video system
- Compares the size of compressed images to detect anomolies 

## Similarity Measure 
- A scene is considered anomolous when the maximum similarity between the scene and all previously viewed scenes is below a given threshold 
- Distance from normal is based on the normalised compression distance developed by Li et al
- They required a compression algorithm that can detect and remove the redundency in a concatenation of two images. Block sorting lossless algorithms were the choice picked 
- Similairty was therefore determined as: given 2 images I and I2, both images are compressed individually and the concatenation of the images is compressed. If the resulting similarity measure p(I, I2) is greater than or equal to a given threshold, then the two images are considered similar, otherwise the two images are dissimilar

## Edge Detection
- Illumination was effecting the algorithm so they applied the Canny Edge Detector to obtain edge images from the intensity images. This removed illumination information and other unimportant information but still left the image structure behind
- This also improved compression time as the images were smaller

## Person Detection
- If a camera was moved then the scene would change causing a lot of anomolies to be detected incorrectly
- They adopted Nair and Clark's person detector to create a Bounding Box around a person and then simply applied the algorithm to that person instead of the whole scene, allowing anomoly detection on a by person basis, and test for similarity between people