# Chess-Playing Robotic Arm Prototype

**Magnus Autonomous Prime — A-level Computer Science NEA (OCR H446)**  
**Author:** Sanjeev Giritharan · **NEA result:** 58/70 (83%)  
**Development:** 2023–2024 · **Status:** Prototype; development paused

I developed this project to explore how computer vision, mathematics and embedded hardware could be combined to play chess on a physical board using an Arduino-controlled robotic arm. It began as my A-level Computer Science project and continued beyond the original submission as I explored camera calibration and inverse kinematics further.

The project produced a physically tested robotic-arm communication subsystem and a computer-vision pipeline for detecting the 81 intersections of a chessboard and mapping its 64 squares to image coordinates. The complete autonomous chess-playing system was not achieved.

<p align="center">
  <img src="assets/robotic_arm_demo.gif" width="350" alt="Physical Braccio robotic arm moving between joint configurations during hardware testing">
</p>
<p align="center"><em>Original hardware testing footage: movement between commanded joint configurations.</em></p>

## Engineering highlights

- **Embedded hardware control:** Developed Python-to-Arduino serial communication and Arduino C++ firmware to control the six servos of a Braccio robotic arm. The original test log contains 24 distinct joint-angle configurations recorded as successful.
- **Computer vision and geometry:** Implemented chessboard localisation, perspective correction, Shi–Tomasi corner detection, sub-pixel refinement and inverse perspective mapping to associate 81 detected intersections with 64 labelled chess squares.
- **Iterative algorithm development:** Investigated Canny edge detection, Hough line transforms, DBSCAN and K-means clustering before adopting a corner-based approach. Later experiments included YOLOv5, CSRT tracking and frame differencing.
- **Calibration and inverse kinematics:** Investigated intrinsic and extrinsic camera parameters, reprojection error, analytical inverse kinematics and numerical inverse kinematics using PyBullet and a Braccio URDF model.
- **Supporting software:** Developed a Stockfish integration, SQLite database classes and a Kivy interface for game setup, calibration and digital chessboard rendering.

The original NEA was accompanied by a 197-page report documenting requirements, design decisions, implementation, iterative testing and evaluation. The photographs, screenshots and GIF in this README are drawn from that report and my original development recordings.

## System architecture

The software was designed as separate modules so that individual subsystems could be developed and tested independently. The diagram below represents the intended end-to-end workflow, not a fully integrated implementation.

```mermaid
flowchart TD
    A[Arm-mounted webcam] --> B[Chessboard recognition]
    B --> C[81 intersections and 64-square mapping]
    C --> D[Physical move detection]
    D --> E[Digital chess state and Stockfish]
    E --> F[Target board position]
    B --> G[Camera calibration]
    G --> H[Physical coordinate conversion]
    F --> H
    H --> I[Inverse kinematics]
    I --> J[Python serial communication]
    J --> K[Arduino firmware]
    K --> L[Braccio servo movement]
    M[Kivy interface] --- E
    N[SQLite storage] --- M
```

The main integration challenge was converting a physical move observed by the camera into a digital chess move, then translating the engine's response into accurate physical arm movement.

## Embedded hardware and serial communication

### Hardware setup

The physical platform consisted of an Arduino Uno Rev3, a TinkerKit Braccio robotic arm and a USB webcam. I mounted the webcam directly onto the arm using double-sided tape and added a USB extension cable to allow the camera to move with the arm. I then repeated hardware movement tests to check that the camera installation did not obstruct movement.

<p align="center">
  <img src="assets/camera_mount.jpg" width="250" alt="USB webcam physically mounted on the orange Braccio robotic arm">
</p>
<p align="center"><em>Original webcam installation on the Braccio arm.</em></p>

### Python-to-Arduino communication

The original implementation used PySerial to locate an Arduino Uno by its serial-port device description, establish a connection at 9,600 baud and transmit comma-separated joint-angle commands.

On the Arduino, the [firmware](Hardware_module/move_robotic_arm/move_robotic_arm.ino) reads serial input, separates the angle values using `strtok()` and converts them using `atoi()`. These values are passed to the Braccio library's `ServoMovement()` function to control the base, shoulder, elbow, vertical wrist, rotating wrist and gripper.

I tested automatic port detection by changing the Arduino's assigned COM port. During development I also introduced a delay after opening the serial connection to address problems with the Arduino receiving the initial command.

### Physical testing

I wrote a test script that generated joint-angle combinations within selected servo ranges, transmitted them to the Arduino and recorded whether the arm moved correctly based on manual observation.

The [original test script](https://github.com/Vertical-JEEV/Chess-Playing-Robotic-Arm-Prototype/blob/9c40de234a4a/Hardware_Subsystem/testing/test_module.py) and [successful joint-angle records](https://github.com/Vertical-JEEV/Chess-Playing-Robotic-Arm-Prototype/blob/9c40de234a4a/Hardware_Subsystem/testing/successful_joint_angles.txt) are preserved in the initial November 2023 commit. The success log contains 24 distinct configurations; these were manual movement tests, not measurements of positioning accuracy or evidence of autonomous chess gameplay.

The original serial communication subsystem was physically tested. In the later continuation code, serial transmission is commented out while inverse-kinematics calculations are being explored.

## Computer vision and chessboard mapping

### Early approach: Canny, Hough and clustering

My initial design attempted to detect the chessboard's horizontal and vertical grid lines using Canny edge detection and the Hough line transform. The intention was to identify nine lines in each direction and calculate their intersections using the polar line equation and linear algebra.

In practice, edge detection produced many unwanted lines from the chess pieces, board markings and background. I experimented with threshold parameters and clustering using scikit-learn:

- **DBSCAN** removed some lines that were needed for the grid.
- **K-means** grouped the lines more consistently but did not align them accurately enough with the square boundaries.

![Early Hough line detection alongside thresholded input](assets/canny_hough_experiment.png)

*Early line-detection experiment. The detected lines did not consistently correspond to the chessboard grid.*

I therefore moved away from detecting the internal grid through lines and instead focused on locating the board's outer boundary, correcting its perspective and detecting individual corners.

### Chessboard localisation and perspective correction

The resulting pipeline, implemented in [`corner_detection.py`](Image_processing_module/corner_detection.py), uses OpenCV and NumPy to:

1. Convert the camera image to greyscale and apply Gaussian blur.
2. Apply Otsu thresholding to produce a binary image.
3. Find external contours and select the largest contour as the candidate chessboard.
4. Approximate the contour to obtain four outer corners and order them consistently.
5. Compute a perspective transformation matrix using `cv2.getPerspectiveTransform()` and warp the board using `cv2.warpPerspective()`.
6. Calculate the reverse transformation for mapping detected points back into the original camera image.

![Otsu thresholding, contour localisation and perspective correction](assets/chessboard_processing.png)

*Original development outputs showing the progression from a binary image to a localised and rectified chessboard.*

### Detecting 81 intersections

After obtaining a top-down representation of the board, I used the Shi–Tomasi algorithm (`cv2.goodFeaturesToTrack()`) to detect the 81 intersections of the 8×8 grid. I applied `cv2.cornerSubPix()` to refine corner locations and sorted the points into nine rows of nine intersections.

Using the inverse perspective transformation and homogeneous coordinates, I mapped the detected points back onto the original angled camera image.

![Detected corners on the rectified board and mapped back into the original camera image](assets/inverse_perspective_transform.png)

*Detected intersections before and after the inverse perspective transformation.*

Chess pieces could obstruct intersections or be incorrectly detected as corners. To address this in the prototype, I decided to establish the square mapping using an empty board and retain it while the board and camera remained in the same relative position.

### Mapping 64 chess squares

The `map_corners_to_uci_positions()` method uses the ordered 9×9 grid to associate each square with its four neighbouring corner coordinates. Each entry is stored under a chess-square identifier, such as `a1`, `e4` or `h8`, in a dictionary.

This provided a connection between the physical board and the digital chess representation, as well as a means of locating each square's image region for subsequent processing.

<p align="center">
  <img src="assets/chess_square_mapping.png" width="560" alt="All 64 chess squares labelled a1 through h8 in red on the original camera image">
</p>
<p align="center"><em>Original output from the square-mapping algorithm, showing all 64 labelled squares.</em></p>

### Testing under different lighting conditions

The post-development NEA tests recorded successful detection of the 81 intersections under normal and bright lighting. These were tests of board-corner detection, rather than evidence that all subsequent chess-piece detection worked under those conditions.

![Detected and numbered chessboard intersections under normal and bright lighting](assets/lighting_tests.png)

*Examples from the post-development corner-detection tests.*

## Chess-piece recognition and movement experiments

Identifying physical moves proved more challenging than locating the board itself. I investigated three approaches during development:

| Approach | Implementation and findings |
| --- | --- |
| YOLOv5 object detection | Fine-tuned a pretrained model using PyTorch and labelled chess-piece images from Roboflow. Dataset class-label incompatibilities required me to select a single dataset. Testing on my physical board produced unreliable detections. |
| CSRT object tracking | Used manually selected bounding boxes and OpenCV's CSRT tracker. Tracking worked initially but was unreliable when pieces moved or became partially or fully occluded. |
| Frame differencing | Compared earlier and later frames within mapped chess-square regions, avoiding the need to classify each piece directly. This was partially successful but sensitive to lighting changes and shadows. |

The frame-differencing prototype is preserved in [`image_difff_track.py`](Image_processing_module/image_difff_track.py). It converts consecutive frames to greyscale, applies histogram equalisation and Gaussian blur, calculates their absolute difference and thresholds the result. It then examines the rectangular image region of each mapped square and returns the first detected changed square per call.

![YOLOv5 missing most chess pieces and frame differencing returning an incorrect square](assets/piece_detection_experiments.png)

*Examples of the unsuccessful and partially successful experiments. The YOLOv5 output shows only one visible detection; the frame-differencing test returned `e3` when the correct result was `e4`.*

These results led me to consider a fixed overhead camera and more controlled lighting for future development. Reliable recognition of both the source and destination squares, including complete chess moves, remained unfinished.

## Camera calibration and inverse kinematics

### Camera calibration

The purpose of [`camera_calibration.py`](Image_processing_module/camera_calibration.py) was to establish a relationship between image coordinates and the physical chessboard geometry.

I generated planar 3D object points using the measured board dimensions, collected corresponding image points and explored:

- Intrinsic parameter and lens distortion estimation using `cv2.calibrateCamera()`.
- Optimal camera matrix calculation using `cv2.getOptimalNewCameraMatrix()` in the continuation repository.
- Rotation and translation estimation using `cv2.solvePnP()`.
- Conversion of a rotation vector into a rotation matrix with `cv2.Rodrigues()` and construction of an extrinsic matrix.
- An experimental reprojection-error calculation using `cv2.projectPoints()`.

During the NEA, increasing the number of calibration images from 10 to 50 reduced the reported error metric from 17.33 to 6.12. This remained above my target of 1, and the calculation was not independently validated as a measure of calibration accuracy. Reliable conversion of image points into physical coordinates was not completed.

### Inverse kinematics

I initially explored analytical inverse kinematics using Cartesian geometry, trigonometry and joint-angle constraints, drawing on research into existing chess-playing robots. The [original hardware module](https://github.com/Vertical-JEEV/MAGNUS-AUTONOMOUS-PRIME/blob/master/Hardware_module/comunicate_to_robotic_arm.py) preserves that approach.

After submission, I investigated a numerical approach using PyBullet and an existing URDF description of the Braccio arm. The [continuation hardware module](Hardware_module/comunicate_to_robotic_arm.py) loads the robot model, identifies the gripper link, calls `calculateInverseKinematics()` for a target position and converts the returned angles from radians to degrees.

This stage was an inverse-kinematics experiment rather than a validated physical positioning system. The calculated angles were printed for inspection; serial transmission was disabled in this version. Accurate pick-and-place movement, camera-to-robot coordinate alignment and trajectory planning remained to be completed.

## Supporting software

| Component | Implementation |
| --- | --- |
| [Chess engine](Chess_engine_module/chess_engine.py) | Integrated Stockfish via `python-chess`, with FEN-based game state, move generation and legality checks, end-of-game checks and a mapping from requested Elo to engine skill level. |
| [Database](Database_module/database.py) | Implemented SQLite record-management classes for saved games and user parameters, including physical measurements and camera parameters. CRUD operations were tested during the NEA. |
| [Interface](interface.py) | Developed a Kivy screen-based interface with calibration input validation, game setup, example saved-game selection and FEN-based digital board rendering. Some screens use placeholder data or are not connected to the backend. |

These components were developed to support the intended chess-playing system, but they were not fully integrated with the physical robot and vision pipeline.

## Technologies

| Area | Technologies |
| --- | --- |
| Programming | Python, Arduino C++ |
| Hardware | Arduino Uno Rev3, TinkerKit Braccio, USB webcam |
| Computer vision | OpenCV, NumPy |
| Experimental machine learning | scikit-learn, PyTorch, YOLOv5, Roboflow datasets |
| Hardware communication | PySerial, Arduino Braccio and Servo libraries |
| Robotics modelling | PyBullet, URDF |
| Application software | python-chess, Stockfish, Kivy, SQLite3 |
| Development | Git, GitHub |

## Repository structure

```text
Chess-Playing-Robotic-Arm-Prototype/
├── assets/                         # Original demonstration media
├── Chess_engine_module/            # Stockfish integration
├── Database_module/                # SQLite database classes
├── Hardware_module/
│   ├── braccio_description/        # Third-party Braccio URDF and meshes
│   ├── move_robotic_arm/           # Arduino firmware
│   └── comunicate_to_robotic_arm.py
├── Image_processing_module/
│   ├── camera_calibration.py
│   ├── corner_detection.py
│   └── image_difff_track.py
├── interface.py
├── testing.py
└── requirements.txt
```

## Development history and project status

| Period | Development |
| --- | --- |
| November 2023 | Serial communication and servo testing, early board detection, perspective correction and calibration experiments. |
| December 2023 | Corner sorting, square mapping, analytical inverse kinematics, Stockfish integration and movement-detection experiments. |
| February 2024 | Further camera matrix calculations, Braccio URDF exploration and PyBullet inverse-kinematics development. |
| November–December 2026 | Portfolio documentation and preservation of original development and testing media. |

The [original A-level submission, Magnus Autonomous Prime](https://github.com/Vertical-JEEV/MAGNUS-AUTONOMOUS-PRIME), is archived separately as a historical record. This continuation repository shares the earlier development history and contains the subsequent experiments.

I demonstrated the robotic arm at my sixth-form open evening. The experience helped develop my interest in robotics and in using software and mathematics to interact with physical systems.

I had access to the Braccio arm for only a limited period after my NEA submission. Once I returned it, I no longer had the hardware required to continue physical testing. Development of the complete system therefore paused. If I revisit the project, my priorities would be reliable move detection, camera-to-robot calibration and repeatable physical pick-and-place movement before attempting full gameplay integration.

The code is preserved in its historical prototype state. Some dependencies and paths reflect the original Windows development environment, and the repository is not presented as a ready-to-run autonomous chess-playing application.

## Acknowledgements

The project uses existing open-source tools including OpenCV, Stockfish, python-chess and PyBullet. The Braccio model in `Hardware_module/braccio_description/` is a third-party model; its original attribution and licence are retained in that directory. Research into existing chess robots informed the early inverse-kinematics design, and the YOLOv5 experiments used existing labelled datasets rather than a model or dataset developed from scratch.
