# Cardiac-Calcium-Imaging-Analysis
A MATLAB-based toolkit for spatiotemporal calcium imaging analysis of 3D cardiac models, including spheroids and organoids.

This repository provides two independent MATLAB scripts for analyzing fluorescence recordings:

**1. Calcium Heatmap Analysis (Calcium_Heatmap_3D.m)** — Generates time-resolved, pixel-wise △F/F0 heatmaps within a user-defined tissue boundary.

**2. Multi-ROI Calcium Transient Analysis (Calcium_MultiROI_Analysis.m)** — Extracts fluorescence intensity traces from equally sized circular regions of interest (ROIs) and quantifies calcium cycling parameters.

Both scripts can be run independently analyze the same input video.

## Example Data and Outputs

A sample calcium imaging video and corresponding example analysis outputs are provided to help users familiarize themselves with the analysis workflow.

- [Sample_1.mp4](./Sample_1.mp4): Example calcium imaging video of a 3D cardiac organoid.
- [Example_Output_Calcium_Heatmap_3D.zip](./Example_Output_Calcium_Heatmap_3D.zip): Example outputs from the calcium heatmap analysis.
- [Example_Output_Calcium_MultiROI_Analysis.zip](./Example_Output_Calcium_MultiROI_Analysis.zip): Example outputs from the multi-ROI calcium transient analysis.

Users can run either MATLAB script independently using the provided sample video.

## Setup
### 1. Installation - MATLAB
Install [MATLAB](https://www.mathworks.com/products/matlab.html) with the **Image Processing Toolbox** and **Signal Processing Toolbox**. The scripts were tested using MATLAB R2024b.
### 2. Preparation
Download the MATLAB scripts and prepare a calcium imaging video in **.mp4** format. Open MATLAB and set the current folder to the directory containing the scripts. The frame rate is automatically detected, and analysis results are saved in the same directory as the input video.

## Running Tutorial
### 1. Calcium Heatmap Analysis (Calcium_Heatmap_3D.m)
Run Calcium_Heatmap_3D.m in MATLAB.
1. Select an input video and specify the analysis time range.
   
   <img width="400" alt="time range" src="https://github.com/user-attachments/assets/c5aed79f-5cb7-4903-a09d-4131180f52d3" />
2. Draw a freehand ROI around the sample to generate a tissue mask.
   
   <img width="1097" height="385" alt="masking" src="https://github.com/user-attachments/assets/d02bb4b2-56a0-4646-b128-f4f146fb585e" />
3. Select a sample-free region for background correction.
   
   <img width="400" alt="background selection" src="https://github.com/user-attachments/assets/ef140ac7-d302-4a60-bc51-f6ed2ebfc42a" />
4. Set the heatmap color scale (or use automatic scaling) to generate the △F/F0 heatmap.
   
   <img width="400" alt="color scale" src="https://github.com/user-attachments/assets/54a040b8-b108-4793-bd56-0beddc00811a" />

**Output:** Sample mask image, △F/F0 heatmap video, calcium transient plots, and Excel analysis results.

<img width="954" height="181" alt="result1" src="https://github.com/user-attachments/assets/bab58620-ff34-49d6-a15d-2ee1e0f4a94c" />


### 2. Multi-ROI Calcium Transient Analysis (Calcium_MultiROI_Analysis.m)
Run Calcium_MultiROI_Analysis.m in MATLAB.
1. Select an input video and specify the analysis time range.
2. Draw the first circular ROI, then select the centers of five additional ROIs with the same radius.
   
   <img width="400" alt="ROI selection" src="https://github.com/user-attachments/assets/4d414988-9532-4111-bc75-611e85708a55" />
3. Select a sample-free region for background correction.
4. The script automatically generates △F/F0  traces and quantifies calcium transient parameters.

**Output:** ROI selection images, individual and overlaid △F/F0 traces, and Excel files containing calcium cycling frequency, cycle duration, peak amplitude, and temporal parameters.

<img width="1071" height="627" alt="result2" src="https://github.com/user-attachments/assets/d206fb0f-dc2f-4f34-9dfe-75e1b07c5090" />

## Citation

If you use this software in your research, please cite the associated publication and acknowledge the use of this repository.

Publication details will be updated upon publication.

## License

This software is licensed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).

The software is freely available for academic research, education, and other noncommercial purposes under the terms of the license.

For commercial use or commercial licensing inquiries, please contact the Soah Lee Lab at Sungkyunkwan University (SKKU).

## Contact and Support

This software was developed by the Soah Lee Lab at the School of Pharmacy, Sungkyunkwan University (SKKU), South Korea.

For questions, bug reports, or suggestions, please open an issue in this GitHub repository.
