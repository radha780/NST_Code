# ai-nst-project
# StyleShift: Neural Style Transfer

A Flask web app that applies the style of one image to another using AdaIN-based Neural Style Transfer (PyTorch).

## How it works

A pretrained VGG encoder extracts features from the content and style images. AdaIN (Adaptive Instance Normalization) matches the content features' mean and variance to the style's, and a trained decoder turns the result back into an image.