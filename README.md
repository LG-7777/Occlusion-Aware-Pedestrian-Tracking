# Occlusion-Aware Pedestrian Tracking with Predictive State Estimation and Target Reacquisition

Author: Luis Gomez

I wanted to investigate whether a tracker could maintain the identity of a pedestrian when they are temporarily hidden from a camera, predict where they might be, and recognize them when they reappear. The project compares motion-only tracking with motion and appearance matching using YOLO11n, a Kalman filter and HSV color histograms.

[View the notebook and results](occlusion_tracking.ipynb)

## Tracking demonstration

![Side-by-side tracking comparison](demo/tracking_comparison.gif)

[Open or download the MP4](demo/tracking_comparison.mp4)

In this example, both trackers initially follow pedestrian 89 but accept the wrong pedestrian during the visibility gap. Green boxes indicate accepted detections, not necessarily correct ones. Blue boxes indicate other detections, and the orange cross and ellipse show the estimated center and uncertainty during missing observations.

## What I found

Appearance matching improved correct returns from 43.3% to 61.1% across 90 controlled dropout trials per method on MOT17-04. The improvement was much smaller on MOT20-02, and neither method reliably preserved identity during natural visibility gaps. The notebook explains these results, the experimental conditions and the limitations in more detail.

## Running the notebook

The notebook includes the saved results and can be viewed without running anything. To reproduce the experiments locally, use Python 3.11 or a compatible version and run the following from the repository directory:

```bash
python -m pip install -r requirements.txt jupyter
python -m notebook occlusion_tracking.ipynb
```

Run all cells in order from a fresh kernel. The notebook downloads MOT17 (about 5.5 GB) and the pretrained YOLO11n weights as needed. It caches detections for subsequent runs. For the supplementary experiment, download [MOT20](https://motchallenge.net/data/MOT20/) (about 5 GB) and place `MOT20.zip` in `data/raw/`. Without it, the MOT20 section skips. Allow enough disk space for the archives and extracted frames. FFmpeg on your PATH enables browser-compatible video and GIF export.

You can also upload the notebook to [Google Colab](https://colab.research.google.com/). A GPU is recommended for inference. For MOT20 in Colab, supply the archive in `/content/data/raw/` when using its default working directory.

## Dataset attribution

[MOT17](https://motchallenge.net/data/MOT17/) and [MOT20](https://motchallenge.net/data/MOT20/), MOTChallenge, Technical University of Munich. The annotated images and videos are adapted from MOTChallenge datasets and shared under the [CC BY-NC-SA 3.0 license](https://creativecommons.org/licenses/by-nc-sa/3.0/).
