# StyleShift: Neural Style Transfer

A Flask web app that applies the style of one image to another using AdaIN-based Neural Style Transfer (PyTorch).

## How it works

A pretrained VGG encoder extracts features from the content and style images. AdaIN (Adaptive Instance Normalization) matches the content features' mean and variance to the style's, and a trained decoder turns the result back into an image.

## Run it

Requires Python 3.10 to 3.12.

```bash
git clone https://github.com/radha780/NST_Code.git
cd NST_Code
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cd NST_Code
python app.py
```

Then open http://localhost:5001 in your browser, upload a content image and a style image, and click **Transfer Style**.

The pretrained VGG weights (`vgg_normalised.pth`) and the trained decoder are included in the repo, so no extra downloads are needed.

## Training your own decoder

Run from inside the `NST_Code` folder, pointing to your own image folders:

```bash
python train.py --content_dir path/to/content --style_dir path/to/styles --vgg vgg_normalised.pth
```