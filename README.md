## problem 1

- [+] image preprocessing
    - [+] Load input image
    - [+] convert to grayscale
    - [+] apply Gaussian blur
    - [+] apply Canny edge detection

- [+] implement hough_circles_acc
    - [+] define radius range
    - [+] create 3D accumulator
    - [+] implement circle voting

- [+] implement hough_circles_peaks
    - [+] apply accumulator threshold
    - [+] implement Non-Maximum suppression
    - [+] handle concentric circles
    - [+] handle overlapping circles
    - [+] select strongest peaks

- [+] implement draw_circles

- [+] accumulator visualization
    - [+] generate 2D accumulator heatmap
    - [+] visualize circle center peaks

- [+] test input images
    - [+] coins.jpg
    - [+] shapes_synthetic.png
    - [+] billiard_balls.png
    - [+] coins_cluttered.jpg
    - [+] dartboard.png
    - [+] additional images

- [+] compare with OpenCV HoughCircles
    - [+] detection quality
    - [+] execution time

## problem 2

- [+] capture webcam frames
- [+] apply circular Hough transform
- [+] draw detected circles
- [+] calculate and display FPS

- [+] optimize performance
    - [+] frame downscaling
    - [+] restrict radius range
    - [+] NumPy vectorization

- [+] process prerecorded video
    - [+] read video file
    - [+] save annotated video
    - [+] save representative frames

## problem 3

- [+] coin value estimation
    - [+] detect all eight coins
    - [+] extract circle radii
    - [+] classify coin denominations
    - [+] label detected coins
    - [+] calculate total value

- [+] gradient-guided Hough transform
    - [+] compute Sobel gradients
    - [+] calculate gradient orientations
    - [+] implement directional voting
    - [+] detect and visualize circles

- [+] compare standard and gradient-guided Hough
    - [+] detection accuracy
    - [+] execution time (ms/frame)
    - [+] video FPS

## report

- [+] methods
- [+] prepare figures
- [+] discuss results

## submision
- [+]
