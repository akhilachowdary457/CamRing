Cam Ring Thickness Detection using OpenCV

📌 Project Overview
This project detects and measures the radial thickness of a cam ring from an image using Python and OpenCV.
It automatically finds the center of the ring and calculates thickness at every angle (0° to 360°).

🎯 Objective
Detect the outer circular boundary of the cam ring
Measure thickness at multiple angles
Generate a thickness vs angle graph
Export thickness data to a CSV file

🛠️ Technologies Used
Python
OpenCV
NumPy
Matplotlib
Pandas
Google Colab

⚙️ How It Works

1️⃣ Load Image
The cam ring image is loaded from Google Drive or local upload.

2️⃣ Preprocessing
Convert image to grayscale
Apply Gaussian blur
Perform edge detection using Canny

3️⃣ Circle Detection
Hough Circle Transform is used to detect the outer circle
The center point is extracted

4️⃣ Radial Scanning
Scan from center to outer boundary for each angle (0–360°)
Detect inner and outer edges
Calculate thickness = outer radius − inner radius

5️⃣ Output
Draw radial thickness lines on image
Generate thickness vs angle graph
Save thickness data as thickness_data.csv

📊 Output Files
Processed image with radial lines
Thickness vs Angle graph
CSV file containing:
Angle (degrees)
Thickness (pixels)

📂 Folder Structure
Copy code

CamRingProject/
│
├── Cam Ring 2.jpeg
├── thickness_data.csv
├── cam_ring_detection.ipynb
└── README.md

✅ Applications
Mechanical component inspection
Quality control in manufacturing
Non-contact measurement systems
Shape irregularity analysis

🚀 Future Improvements
Convert pixel thickness to real-world units (mm)
Detect defects automatically
Improve circle detection accuracy
Add GUI for easier usage
