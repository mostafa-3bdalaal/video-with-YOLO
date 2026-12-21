# YOLOv8 object tracking on video

Runs YOLOv8 detection and tracking frame by frame over a video file and writes a new video with boxes, class labels and track IDs burned in.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-ultralytics-00FFFF)
![OpenCV](https://img.shields.io/badge/OpenCV-video%20IO-5C3EE8?logo=opencv&logoColor=white)

## What it does

1. Loads `yolov8n.pt`, the smallest YOLOv8 model, which is already in the repo so nothing downloads on first run.
2. Opens a video with `cv2.VideoCapture`.
3. Sets up a `VideoWriter` at the source's own width, height and FPS, so the output plays at the right speed.
4. For each frame, `model.track(source=frame, persist=True, conf=0.3)` returns boxes with a **persistent track ID**, which is what keeps the same car or person labelled with the same number across frames instead of a fresh detection each time.
5. Draws with `results[0].plot()`, the Ultralytics built-in annotator.
6. Resizes the annotated frame back to the source dimensions if the model returned a different size, which happens when the input is resized internally.
7. Shows the frame in a resizable 1280x720 window, writes it to the output file, and stops on `q`.

## Run it

```bash
git clone https://github.com/mostafa-3bdelaal/video-with-YOLO.git
cd "video-with-YOLO/video with YOLO"
pip install ultralytics opencv-python
python video_with_YOLO.py path/to/your_video.mp4
```

With no argument it looks for `input.mp4` in the working directory and says so if the file is missing. Output goes to `track_output.avi` (XVID).

To turn off saving, set `save_output = False`.

## Files

| File | Purpose |
|---|---|
| `video_with_YOLO.py` | The tracking script |
| `yolov8n.pt` | YOLOv8 nano weights, committed so it runs offline |
| `track_output.avi` | Sample output from the demo clip |

The script also carries a commented-out second version at the bottom, kept from the learning process, that shows the same loop written without the resize guard.

## Notes and limits

- `conf=0.3` is a low threshold on purpose: a traffic video has small, partly occluded objects and a higher cut drops them. It also means some false positives at the edges of the frame.
- Tracking is per frame with `persist=True`, so an object that leaves the frame and comes back gets a new ID.
- No speed measurement or counting here; that is the separate Vehicle-Speed-Estimation-System repo, which adds a perspective transform and a polygon zone.
- `yolov8n` trades accuracy for frame rate. `yolov8s` or `yolov8m` give cleaner boxes at a lower FPS.

## Author

Mostafa Ahmed, AI engineer.
