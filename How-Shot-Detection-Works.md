The webcam feed is provided and analyzed by [OpenCV](http://opencv.org/). The default shot detection algorithm proceeds in two phases.

## Phase 1

1. The most recent frame is read from the webcam.
1. The frame from the webcam is converted to gray scale, where each pixel is represented as a single byte. The byte value represents the intensity of the pixel, where lower numbers are closer to black, higher numbers are closer to white, and numbers in the middle are some shade of gray. High intensity pixels are those pixels which are bright, like pixels sensed around reflected light such as that from a lit light bulb or laser dot.
1. A non-adaptive binary thresholding operation is performed on the gray scale image, which converts every pixel below an intensity threshold to black and those above the threshold to white. The intensity threshold is one dimension that can be adjusted to improve detection accuracy based on lighting conditions and the laser used. A brighter laser can use a higher threshold, which will filter out more noise from light sources in the room.

## Phase 2:

1. The results of thresholding are split into regions, where the remaining steps are performed on each region separately. This ensures shot detection will still work in other regions even if one is particularly noisy.
1. A matrix operation is performed to find maximums and minimums in the current region. This operation returns the location of the brighest pixel in the region. Assuming lighting conditions are acceptable and the intesity threshold is a reasonable value, this will be a laser dot.
1. The color of the shot is detected by determining which RGB component in the original webcam frame at the shot location is the biggest. The biggest component must be at least 2% bigger than the other components, otherwise the detected shot is assumed to be noise. 

It may be possible to improve this algorithm by applying a Hough Circle Transform to detect bright circles. This could be useful because most laser dots are circular and because there are laser trainers that project multiple dots per shot (e.g. trainers simulating shot projected from a shotgun). This should help filter out additional noise from light sources, which is rarely circular, while also supporting less common laser trainers.