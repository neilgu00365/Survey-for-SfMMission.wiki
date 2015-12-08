　# ExploringSfMWithOpenCV 
### Structure of Source-code From 
### Mastering OpenCV with Practical Computer Vision Projects
=============================================================
-------------------------------------------------------------
## Files
-------------------------------------------------------------
### SfM Library
    Common.*                - Common data structures and utility functions
    Triangulation.*         - Triangulation functions
    FeatureMatching.*       - Feature matching functions
    FindCameraMatrices.*    - Finding camera matrices functions
    IDistance.h             - Abstract class for SfM methods
    Distance.*              - SfM class for 2-view reconstruction
    MultiCameraDistace.*    - SfM abstract class for n-view reconstruction
    MultiCameraPnP.*        - SfM class for n-view using camera resection (PnP)
    
### SfM Application
    main.cpp                - Main program
    Visualization.*         - Visualization of result point cloud using PCL
=============================================================
##Structure from Motion concepts
-------------------------------------------------------------
##Estimating the camera motion from a pair of images
　　-Camera motion estimated by using Fundamental matrix(F) and the Essential matrix(E)
　　--Matrix F --> findFundamentalMat function







-------------------------------------------------------------
##Reconstructing the scene
-------------------------------------------------------------
##Reconstruction from many views
-------------------------------------------------------------
##Refinement of the reconstruction
-------------------------------------------------------------
##Visualizing 3D point clouds
-------------------------------------------------------------

    
-------------------------------------------------------------
