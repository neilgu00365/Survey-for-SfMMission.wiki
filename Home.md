 gu@gU-Pana:~/SfM/build$ ./ExploringSfMExec img RICH
=========================== Load Images ===========================
...
-------------------- extract feature points for all images -------------------
------------------------------------- done -----------------------------------
------------ Match 7777777777.JPG,5555555555.JPG ------------
imgpts1 has 21583 points (descriptors 21583)
imgpts2 has 22572 points (descriptors 22572)
F keeping 9129 / 13124
13124 matches before, 9129 new matches after Fundamental Matrix
------------ Match 7777777777.JPG,1111111111.JPG ------------
imgpts1 has 21583 points (descriptors 21583)
imgpts2 has 23843 points (descriptors 23843)
F keeping 5377 / 11895
11895 matches before, 5377 new matches after Fundamental Matrix
------------ Match 5555555555.JPG,1111111111.JPG ------------
imgpts1 has 22572 points (descriptors 22572)
imgpts2 has 23843 points (descriptors 23843)
F keeping 7302 / 12831
12831 matches before, 7302 new matches after Fundamental Matrix
======================================================================
======================== Depth Recovery Start ========================
======================================================================
F keeping 9129 / 13124
13124 matches before, 9129 new matches after Fundamental Matrix
F keeping 5377 / 11895
11895 matches before, 5377 new matches after Fundamental Matrix
F keeping 7302 / 12831
12831 matches before, 7302 new matches after Fundamental Matrix
=========================== Baseline triangulation ===========================
Find highest match...[0,1 = 53] [0,2 = 31] [1,0 = 54] [1,2 = 43] [2,0 = 31] [2,1 = 44] 
 -------- 7777777777.JPG and 1111111111.JPG -------- 
Find camera matrices...F keeping 5202 / 5377
5377 matches before, 5202 new matches after Fundamental Matrix
det(E) != 0 : 2.55668e-07
 -------- 1111111111.JPG and 7777777777.JPG -------- 
Find camera matrices...F keeping 5202 / 5377
5377 matches before, 5202 new matches after Fundamental Matrix
----------------------- SVD ------------------------
U:
[0.4336761905986478, 0.0360037776954041, -0.9003492043088088;
  0.2681815054606475, -0.9590774941910511, 0.09082422730238442;
  0.860234643476247, 0.2808453099623962, 0.4255846214742957]
W:
[12.72238422403278;
  12.00451951132137;
  4.73571138583256e-11]
Vt:
[0.004333573130971712, 0.9570876061546644, -0.2897663443001145;
  0.194837092774058, 0.2834075912402136, 0.938998745742918;
  0.9808260434058999, -0.06052645184176872, -0.1852479991907454]
----------------------------------------------------
det(R) == -1 [-1]: flip E's sign
----------------------- SVD ------------------------
U:
[-0.4336761905986478, -0.0360037776954041, 0.9003492043088088;
  -0.2681815054606475, 0.9590774941910511, -0.09082422730238442;
  -0.860234643476247, -0.2808453099623962, -0.4255846214742957]
W:
[12.72238422403278;
  12.00451951132137;
  4.73571138583256e-11]
Vt:
[0.004333573130971712, 0.9570876061546644, -0.2897663443001145;
  0.194837092774058, 0.2834075912402136, 0.938998745742918;
  0.9808260434058999, -0.06052645184176872, -0.1852479991907454]
----------------------------------------------------
Testing P1 
[0.9674261309237937, 0.03395341239340364, 0.2508661934033016, 0.9003492043088088;
  -0.03267483019132707, 0.9994231257297871, -0.00926127574744751, -0.09082422730238442;
  -0.2510359270658031, 0.0007625898935739728, 0.9679774696649022, -0.4255846214742957]
Triangulating...Done. (5202points, 0.0838742s, mean reproj err = 8.4532)
Triangulating...Done. (5202points, 0.0844615s, mean reproj err = 7.73618)
0/5202 = 0% are in front of camera
Testing P1 
[0.9674261309237937, 0.03395341239340364, 0.2508661934033016, -0.9003492043088088;
  -0.03267483019132707, 0.9994231257297871, -0.00926127574744751, 0.09082422730238442;
  -0.2510359270658031, 0.0007625898935739728, 0.9679774696649022, 0.4255846214742957]
Triangulating...Done. (5202points, 0.084239s, mean reproj err = 8.4532)
Triangulating...Done. (5202points, 0.0837587s, mean reproj err = 7.73618)
5202/5202 = 100% are in front of camera
5202/5202 = 100% are in front of camera
Done. (0.346112s)
 Triangulate 7777777777.JPG and 1111111111.JPG
Triangulating...Done. (5202points, 0.0849752s, mean reproj err = 8.4532)
triangulation reproj error 8.4532
5202/5202 = 100% are in front of camera
5202/5202 = 100% are in front of camera
filtered out 5 high-error points
0/5197 points were found in other views, adding 5197 new
before triangulation: 0 after 5197
Taking baseline from 1111111111.JPG and 7777777777.JPG
======================== Bundle Adjustment ==========================
N (cams) = 2 M (points) = 5197 K (measurements) = 10394
intrinsic before bundle = [ 1024 0 512 
0 1024 384 
0 0 1 ]
Read the 3D points.
Read the cameras.
Read 5197 valid 2D measurements.
mean reprojection error (in pixels): 8.44543
K0 = [ 1 0 0.5 
0 1 0.375 
0 0 1 ]
optimizer status = 1
refined K = [ 0.999793 0 0.498941 
0 0.999793 0.373864 
0 0 1 ]
Knew = [ 1023.79 0 510.915 
0 1023.79 382.837 
0 0 1 ]
mean reprojection error (in pixels): 5.67458e-08
use new K 
[1023.787998437298, 0, 510.9152998212542;
  0, 1023.787998437298, 382.8368971219713;
  0, 0, 1]
Creating point cloud...Done. (0.000683912s)
Creating point cloud...Done. (0.000688822s)
5555555555.JPG: Show cloud: show cloud A
showing 3 cameras
showing 3 lines
found 4511 3d-2d point correspondences
-------------------------- 5555555555.JPG --------------------------
found t = [-0.6336849772344564;
  0.01318261256366163;
  0.178952381737314]
R = 
[0.9876302625950812, 0.002429143511541093, 0.1567818984072178;
  0.0001628447584898962, 0.999863563794362, -0.01651748401005341;
  -0.1568006310189964, 0.01633869818064081, 0.9874951184961911]
 -> 7777777777.JPG
 Triangulate 5555555555.JPG and 7777777777.JPG
Triangulating...Done. (9129points, 0.124163s, mean reproj err = 0.444815)
triangulation reproj error 0.444815
9034/9129 = 98.9594% are in front of camera
9034/9129 = 98.9594% are in front of camera
filtered out 127 high-error points
3327/9002 points were found in other views, adding 5675 new
before triangulation: 5197 after 10872
 -> 1111111111.JPG
 Triangulate 5555555555.JPG and 1111111111.JPG
Triangulating...Done. (7302points, 0.103022s, mean reproj err = 4.69329)
triangulation reproj error 4.69329
7254/7302 = 99.3426% are in front of camera
7254/7302 = 99.3426% are in front of camera
filtered out 79 high-error points
4907/7223 points were found in other views, adding 2316 new
before triangulation: 10872 after 13188
======================== Bundle Adjustment ==========================
N (cams) = 3 M (points) = 13188 K (measurements) = 31881
intrinsic before bundle = [ 1023.79 0 510.915 
0 1023.79 382.837 
0 0 1 ]
Read the 3D points.
Read the cameras.
Read 31881 valid 2D measurements.
mean reprojection error (in pixels): 3.03454
K0 = [ 1 0 0.499044 
0 1 0.373942 
0 0 1 ]
optimizer status = 0
refined K = [ 0.991044 0 0.460827 
0 0.991044 0.376928 
0 0 1 ]
Knew = [ 1014.62 0 471.789 
0 1014.62 385.894 
0 0 1 ]
mean reprojection error (in pixels): 0.465178
use new K 
[1014.618642427468, 0, 471.7888065015832;
  0, 1014.618642427468, 385.8943264565827;
  0, 0, 1]
Creating point cloud...Done. (0.00165914s)
Creating point cloud...Done. (0.00174372s)
======================================================================
========================= Depth Recovery DONE ========================
======================================================================
Creating point cloud...Done. (0.00168606s)
Creating point cloud...Done. (0.00172414s)
Show cloud: show cloud A
showing 6 cameras
showing 6 lines

