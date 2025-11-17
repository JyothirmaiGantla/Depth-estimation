This project implements depth estimation using stereo image pairs with Python and OpenCV. It generates disparity maps and depth maps by comparing left and right 
camera images, making it useful for applications like robotics, 3D reconstruction, and autonomous navigation.
To help users run the project easily, two ZIP files are included:
1️⃣ stereo_images.zip
This ZIP file contains the input stereo image pairs used for depth estimation.
Each pair includes:
left.png – Left camera view
right.png – Right camera view
These images are already rectified (or in correct format) and ready to use in the OpenCV depth estimation pipeline.
Purpose:
To provide users with sample stereo inputs so they can run the code without needing external datasets.
2️⃣ depth_output.zip
This ZIP file contains the generated outputs after running the depth estimation code.
It includes:
disparity map images
depth map visualizations
colorized depth outputs
any intermediate results
Purpose:
To help users understand what the expected output should look like after running the project.
Workflow:
Load stereo left/right images
Convert to grayscale
Use StereoSGBM to calculate disparity
Apply formula:
depth = (focal_length * baseline) / disparity
Normalize & visualize depth map
Save results




