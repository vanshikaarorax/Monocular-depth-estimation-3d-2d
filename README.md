# Monocular Depth Estimation
The goal of this project is to develop a Deep Learning model for Monocular Depth Estimation based on the papers: 

> This project implements the UNet Convolutional Neural Network with a ResNet encoder (pre-trained on imagenet weights) on the NYU-Depth v2 dataset and achieved a soft accuracy of 83% on the test set.

The output is demonstrated below where the left image represents the predicted depth map, the middle image represents the ground truth depth map and the right image is the ground truth scene. The color map shown in the output is "Plasma" from Matplotlib color maps. Brighter the color, the nearer the object and darker the color, the farther away is the object.

<img src="./images/output.png"/>

## Tech used:
- TensorFlow 2.0.0
- Python 3.5.6

## Instructions to run:
- Using `pip`:
  - Run `pip install -r requirements.txt`
- `cd` to `src`
- Run `python main.py`

