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
###Estimating the camera motion from a pair of images
 
    Camera motion estimated by using Fundamental matrix(F) and the Essential matrix(E)
    - Matrix F --> findFundamentalMat function
    - Mat_<double> E = K.t() *F *K; //x`Ex = 0
-------------------------------------------------------------
###Point matching using rich feature descriptors
  
    // detectingkeypoints   
    SurfFeatureDetectordetector();  
    vector<KeyPoint> keypoints1, keypoints2;  
    detector.detect(img1, keypoints1);  
    detector.detect(img2, keypoints2);  

    // computing descriptors  
    SurfDescriptorExtractor extractor;  
    Mat descriptors1, descriptors2;  
    extractor.compute(img1, keypoints1, descriptors1);  
    extractor.compute(img2, keypoints2, descriptors2);  
    
    // matching descriptors  
    BruteForceMatcher<L2<float>> matcher;  
    vector<DMatch> matches;  
    matcher.match(descriptors1, descriptors2, matches);  

    - use the SurfFeatureDetector function to get the 2D location of the 
    Speeded-Up Robust Features (SURF) features, and the SurfDescriptorExtractor 
    function to get the SURF descriptors.  
-------------------------------------------------------------  

###Point matching using optical flow    
 
    // calcOpticalFlowPyrLK function  
    // Vector<KeyPoint>left_keypoints, right_keypoints;  
    // Detect keypoints in the left and right images  
    FastFeatureDetectorffd;  
    ffd.detect(img1, left_keypoints);  
    ffd.detect(img2, right_keypoints);  
    vector<Point2f>left_points;  
    KeyPointsToPoints(left_kepoints, left_points);  
    vector<Point2f>right_points(left_points.size());  
    
    // making sure images are grayscale  
    Mat prevgray, gray;  
    if(img1.channels() == 3) {  
    cvtColor(img1,prevgray,CV_RGB2GRAY);  
    cvtColor(img2,gray,CV_RGB2GRAY);  
    } else {  
    prevgray = img1;  
    gray = img2;   
    }  
    
    // Calculate the optical flow field:  
    // how each left_point moved across the 2 images  
    vector<uchar>vstatus; vector<float>verror;  
    calcOpticalFlowPyrLK(prevgray, gray, left_points, right_points,  
    vstatus, verror);  
      
    // First, filter out the points with high error
    BFMatchermatcher(CV_L2);
    vector<vector<DMatch>>nearest_neighbors;
    matcher.radiusMatch(
    right_points_to_find_flat,
    right_features_flat,
    nearest_neighbors,
    2.0f);

    // Check that the found neighbors are unique (throw away neighbors
    // that are too close together, as they may be confusing)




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

***
