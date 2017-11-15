# A Survey on Behvaiour Analysis in Video Surveillance for Homeland Security Applications
### Teddy Ko, Raytheon Company

## Abstract
- Cameras are inexpensive and everywhere these days but the manpower required to monitor them is expensive
- Cameras often used simply for archive purposes to refer back to once an incident has occured
- Video surveillence systems usually include the following stages: 
    - Modelling of environments 
    - Detection of motion
    - Classification of moving objects 
    - Object tracking 
    - Behaviour understanding and description 
    - Fusion of information from multiple cameras

## Introduction 
- CCD cameras, thermal cameras and night vision cameras are the three most widely used devices in the visual surveillence market 
- Human face and gait are regarded are the main biometric features that can be used for personal identification in visual survellience systems 

## Object Classification
- There are two main categories of approaches in object tracking:
    - Shape based classification
    - Motion based classification 

## Objects Tracking 
- Can roughly be categorised into four main categories: 
    - Region based tracking: Track objects according to variation of the image regions corresponding to the moving objects. Motion regions are usually detected by subtracting the background from the current images
    - Contour based tracking: Algorithms only track the contour of the object not the whole object 
    - Feature based tracking: Extract elements of the object to track, clustering them into higher level features and then matching the features between images 
    - Model based tracking: Track objects by matching projected object model. To track a human you would need: construction of human body models; representation of a prior knowledge of motion models and motion constraints; prediction and search strategies
    - Hybrid tracking: Hybrid between region based and feature based techniques. Consider the object first as an entity then track its parts

## Extraction of Motion Information
- Layers of a system to extract motion information: 
    - Lowest level is a series of input images 
    - Second level is a blob hypothesis 
    - Thirs level temporal sequences of blobs are grouped into models 
    - Fourth level each dynamic object corresponds to the emission probability of the state of a Hidden Markov Model (HMM)
- To extract motion information from a series of images we have different techniques: 
    - Optical flow features: Assess motion from a set of images. Is an approximation of the two dimensional fow field from image intensities. Is the veocity field that warps one image to the next
    - Trajectory based features: location of particular points on an object in time. Popular because are simple to extract and interpretation is obvious. Detect tokens in each frame such as edges, corners, interest points, regions and limbs. Tmeporal trajectories are formed which describe the motion paths of these objects 
    - Region or image based features: Instead of extracting individual motion information it may be enough to simply get a general idea of the frame

## Behvaiour Analysis and Understanding 
- Artifical intelligence used to get semantic behaviour learning and understanding from observing activites in video
- A good surveillence system usually requires a reliable combination of image processing and artifical intelligence techniques
- This is a difficult problem due to the randomness and complex nature of human movement
- Partitioning of the observed movements is very application specific and overall hard to predict what will constitute suspicious or endangering behaviour 
- Examples of systems using AI can have: dynamic time warping for gesture recognition or self organising networks for trajectory classifications 
- Two step approach to video understanding:
    - Lower level image processing used to extract visual cues and primitive events 
    - Higher level Artificial Intelligence for detection of complex behvaiours 
- Interesting research area using unsupervised learning and detect the frequent scenarios of a scene without requiring prior knowledge of behvaiour by the user 
- Major existing methods for behaviour understanding include:
    - Hidden Markov Models (HMM): statistical tool for modelling generative sequences characterised by a set of observable sequences 
    - Dynamic Time Warping: computes the non linear warping function that optionally aligns two variable length sequences. Can be used to compute the similarity between two time series or find corresponding regions between two time series 
    - Finitie State Machine (Deterministic and Non Deterministic): model behviour as a series of states within a state machine 
    - Time Delay Neural Network: approach of analysing time varying data. Preceding values are used to predict the next values in a time series. 
    - Self Organising Neural Network: behvaiour understanding when object notions are unrestricted. Unsupervied learning
    - Agent Based Techniques: decompose the learning into interactions of smaller agents with much simpler behaviours and rules rather than trying to use one method to learn the entire problem
