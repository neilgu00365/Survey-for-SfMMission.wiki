#code-master -> Chapter4_StructureFromMotion  

##Libraries needed:

##1.OpenCV-2.4.10  
  ■Appendix3 - opencvのビルド  
  ● 必要ソフトウェアのインストール  
* Build Tools  
   ` $ sudo apt-get -y install build-essential checkinstall cmake pkg-config yasm ` 

* GUI  
   ` $ sudo apt-get -y install libqt4-dev libgtk2.0-dev ` 

* Media & Video  
   ` $ sudo apt-get -y install libjpeg-dev libpng-dev libtiff5-dev libjasper-dev  `  
   ` $ sudo apt-get -y install libavcodec-dev libavformat-dev libswscale-dev libgstreamer0.10-dev libgstreamer-plugins-base0.10-dev libv4l-dev libxine-dev  `  
   ` $ sudo apt-get -y install libfaac-dev libmp3lame-dev libopencore-amrnb-dev libopencore-amrwb-dev libtheora-dev libvorbis-dev libxvidcore-dev  `  
    `$ sudo apt-get -y install x264 v4l-utils  `

* Parallelism and linear algebra libraries  
    `$ sudo apt-get -y install libtbb-dev libeigen3-dev  `

* Python  
    `$ sudo apt-get -y install python-dev python-numpy  `

###  ● Opencv 2.4.11 のソースファイルの入手  
  http://opencv.org/downloads.html  
   VAERSION 2.4.11,  OpenCV for Linux/Mac を選択。  
   (opencv-2.4.11.zip/opencv-2.4.10.zip)  

###  ● Opencv のbuild  
  * ~/opencv 以下に、opencvのソースを解凍したとします。  
  * release版をビルドし、/usr/localにインストールする場合です。  
  * 演算量算出のときは、ローカルなフォルダにインストールします。  
  その場合は、 -DCMAKE_INSTALL_PREFIXの設定値を変更します。  

`    $ cd ~/opencv2/opencv-2.4.11  `  
`    $ mkdir release  `  
`    $ cd release  `  
    `$ cmake \   
      -DCMAKE_BUILD_TYPE=RELEASE \  
      -DCMAKE_INSTALL_PREFIX=/usr/local \  
      -DBUILD_EXAMPLES=ON \  
      -DINSTALL_C_EXAMPLES=ON \  
      -DINSTALL_PYTHON_EXAMPLES=ON \  
      -DWITH_1394=OFF \  
      -DWITH_OPENGL=ON \  
      -DWITH_QT=ON \  
      -DWITH_TBB=ON \  
      -DWITH_V4L=ON \  
      -DWITH_XINE=ON \  
      ..  `  
`    $ make  `  
`    $ sudo make install  `  
`    $ sudo sh -c 'echo "/usr/local/lib" > /etc/ld.so.conf.d/opencv.conf'  `  
`    $ sudo ldconfig  `  

----------------------------------------------------------------------------------------------------------
■ opencv2評価  
  以下では、opencvの評価に必要な、opencvソースコードのビルド方法を、ツールの使用の仕方を説明します。

● opencv2ソースファイル格納ディレクトリの準備  
gccとclang用に、２つのソースディレクトリを用意します。  
例えば、/home/hoge/work/opencv2　以下に構築する場合を説明します。  
（後で、mk_func_ct.pyを使用するので、mk_func_ct.pyの[注意]で説明しているように、  
ビルドのディレクトリ作成には、注意が必要です。）  

    $ mkdir /home/hoge/work/opencv2  
    $ cp ~/download/opencv-2.4.11.zip /home/hoge/work/opencv2  
    $ cd /home/hoge/work/opencv2  
    $ unzip opencv-2.4.11.zip  
    $ mv opencv-2.4.11 opencv-2.4.11-gcc  
    $ unzip opencv-2.4.11.zip  
    $ mv opencv-2.4.11 opencv-2.4.11-clang  
    $ ls  
    opencv-2.4.11-gcc opencv-2.4.11-clang opencv-2.4.11.zip  

● opencv2ローカル実行環境の構築  

(1) opencv2ローカル実行環境ディレクトリの準備  
    $ mkdir /home/hoge/work/opencv2/opencv2-lib-gcc  

(2) opencv2のCMakeLists.txtの変更  
/home/hoge/work/opencv2/opencv-2.4.11-gccの直下にあるCMakeLists.txtを変更  
行番号: 221-223  

    OCV_OPTION(ENABLE_SSE                 "Enable SSE instructions"                                  ON   IF ((MSVC OR CMAKE_COMPILER_IS_GNUCXX) AND (X86 OR X86_64)) )  
    OCV_OPTION(ENABLE_SSE2                "Enable SSE2 instructions"                                 ON   IF ((MSVC OR CMAKE_COMPILER_IS_GNUCXX) AND (X86 OR X86_64)) )  
    OCV_OPTION(ENABLE_SSE3                "Enable SSE3 instructions"                                 ON   IF ((CV_ICC OR CMAKE_COMPILER_IS_GNUCXX) AND (X86 OR X86_64)) )  

を、以下のようにOFFに設定してください。  

    OCV_OPTION(ENABLE_SSE                 "Enable SSE instructions"                                  OFF   IF ((MSVC OR CMAKE_COMPILER_IS_GNUCXX) AND (X86 OR X86_64)) )  
    OCV_OPTION(ENABLE_SSE2                "Enable SSE2 instructions"                                 OFF   IF ((MSVC OR CMAKE_COMPILER_IS_GNUCXX) AND (X86 OR X86_64)) )  
    OCV_OPTION(ENABLE_SSE3                "Enable SSE3 instructions"                                 OFF   IF ((CV_ICC OR CMAKE_COMPILER_IS_GNUCXX) AND (X86 OR X86_64)) )  

(3) opencv2ビルドディレクトリの作成および.gcnoの生成opencvの構築時の、cmake実行時に次を実施。  

    $ cd /home/hoge/work/opencv2/opencv-2.4.11-gcc  
    $ mkdir build  
    $ cd build  
    $ cmake -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DCMAKE_C_COMPILER_ARG1="-coverage -fno-inline -U__MMX__ -U__SSE_MATH__ -U__SSE__ -U__SSE2_MATH__ -U__SSE2__ -U__SSE3_MATH__ -U__SSE3__" -DCMAKE_CXX_COMPILER_ARG1="-coverage -fno-inline -U__MMX__ -U__SSE_MATH__ -U__SSE__ -U__SSE2_MATH__ -U__SSE2__ -U__SSE3_MATH__ -U__SSE3__" -DCMAKE_BUILD_TYPE=DEBUG -DCMAKE_INSTALL_PREFIX=~/work/opencv2/opencv2-lib-gcc -DBUILD_EXAMPLES=ON -DINSTALL_C_EXAMPLES=ON  -DINSTALL_PYTHON_EXAMPLES=ON -DWITH_1394=OFF -DWITH_CUDA=OFF -DWITH_GSTREAMER=OFF -DWITH_OPENGL=OFF -DWITH_QT=ON -DWITH_TBB=OFF -DWITH_V4L=ON -DWITH_XINE=ON ..  

　*-coverageの指定で、.gcnoの生成の指定をします。  

    $ make -j2  
  このとき、buildディレクトリ以下に、*.gcnoファイルが生成されます。  

    $ find /home/hoge/work/opencv2/opencv-2.4.11-gcc/build -name '  
  *.gcno'で確認してみてください。後述の、.gcdaファイルの同じディレクトリに生成されます。  

  注意!!:  このとき、/home/hoge/work/opencv2/opencv-2.4.11-gcc/build以下の生成される,build.makeファイルの一部が  
         -coverage\ -fno-inline\ -U__MMX__\ ... (以下同様)  
     と"\"文字が追加されてしまい、ビルドできないときは、ocv2_build_make_modify.pyをbuildディレクトリにコピーし次を実行してみて下さい。(田中の環境で発生）  

    $ python3 ocv2_build_make_modify.py    
      ocv2_build_make_modify.pyは、カレントディレクトリ以下のbuild.makeファイル中の上記文字列から"\"文字を削除します。  

    $ make install  

● llvm中間表現ファイルの生成  

(1) opencv2のCMakeLists.txtの変更  
/home/hoge/work/opencv2/opencv-2.4.11-clangの直下にあるCMakeLists.txtを変更  
行番号: 221-223  

    OCV_OPTION(ENABLE_SSE                 "Enable SSE instructions"                                  ON   IF ((MSVC OR CMAKE_COMPILER_IS_GNUCXX) AND (X86 OR X86_64)) )  
    OCV_OPTION(ENABLE_SSE2                "Enable SSE2 instructions"                                 ON   IF ((MSVC OR CMAKE_COMPILER_IS_GNUCXX) AND (X86 OR X86_64)) )  
    OCV_OPTION(ENABLE_SSE3                "Enable SSE3 instructions"                                 ON   IF ((CV_ICC OR CMAKE_COMPILER_IS_GNUCXX) AND (X86 OR X86_64)) )  

を、以下のようにOFFに設定してください。  

    OCV_OPTION(ENABLE_SSE                 "Enable SSE instructions"                                  OFF   IF ((MSVC OR CMAKE_COMPILER_IS_GNUCXX) AND (X86 OR X86_64)) )  
    OCV_OPTION(ENABLE_SSE2                "Enable SSE2 instructions"                                 OFF   IF ((MSVC OR CMAKE_COMPILER_IS_GNUCXX) AND (X86 OR X86_64)) )  
    OCV_OPTION(ENABLE_SSE3                "Enable SSE3 instructions"                                 OFF   IF ((CV_ICC OR CMAKE_COMPILER_IS_GNUCXX) AND (X86 OR X86_64)) )  

(2) ログファイルファイルの作成  
ログファイルファイルは次のcmakeで作成し、buildを実行した際のログファイル取得します。 
 
    $ cd /home/hoge/work/opencv2/opencv-2.4.11-clang  
    $ mkdir build   
    $ cd build  
    $ cd /home/hoge/work/opencv2/opencv-2.4.11-clang/build  
    $ cmake -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_C_COMPILER_ARG1="-fno-inline -U__MMX__ -U__SSE_MATH__ -U__SSE__ -U__SSE2_MATH__ -U__SSE2__ -U__SSE3_MATH__ -U__SSE3__" -DCMAKE_CXX_COMPILER_ARG1="-fno-inline -U__MMX__ -U__SSE_MATH__ -U__SSE__ -U__SSE2_MATH__ -U__SSE2__ -U__SSE3_MATH__ -U__SSE3__" -DCMAKE_BUILD_TYPE=DEBUG -DCMAKE_INSTALL_PREFIX=~/work/opencv2/opencv2-lib-clang -DBUILD_EXAMPLES=ON -DINSTALL_C_EXAMPLES=ON  -DINSTALL_PYTHON_EXAMPLES=ON -DWITH_1394=OFF -DWITH_CUDA=OFF -DWITH_GSTREAMER=OFF -DWITH_OPENGL=OFF -DWITH_QT=ON -DWITH_TBB=OFF -DWITH_V4L=ON -DWITH_XINE=ON ..  
    $ make VERBOSE=ON > CLANG-LOG.txt  

(3) cm_log2out_llvm_ir.pyの実行  

    $ python3 cm_log2out_llvm_ir.py CLANG-LOG.txt  
  out-llvm-ir.shが出力されます。  

(4) llvm中間表現ファイルの生成 (.ll)  

    $ chmod +x ./out-llvm-ir.sh  
    $ ./out-llvm-ir.sh  
  out-llvm-ir.shでは、../opencv-2.4.11-clang/buildで、llファイルを生成した後に、対応する  
   ../opencv-2.4.11-gcc/build以下のディレクトリに、llファイルを移動させます。  

llファイルが生成されているか確認。  

    $ find /home/hoge/work/opencv2/opencv-2.4.11-gcc/build -name '*.ll'  


● opencv2を利用するアプリのコンパイルのための環境変数の設定  
~/.bashrc に次を追加。  

    export PATH=$PATH:/home/asd/work/opencv2/opencv2-lib-gcc/bin  
    export PKG_CONFIG_PATH=/home/asd/work/opencv2/opencv2-lib-gcc/lib/pkgconfig:$PKG_CONFIG_PATH  
    export LD_LIBRARY_PATH=/home/asd/work/opencv2/opencv2-lib-gcc/lib:$LD_LIBRARY_PATH  

    $ source ~/.bashrc  

● opencv2を使用したプログラムのコンパイル方法と.gcdaファイルの生成  
  ここで、test.cpp を、opencvモジュールを使用したプログラムとします。  
このとき、以下を実行することで、../opencv-2.4.11-gcc/buildディレクトリ以下に、*.gcdaファイルが生成されます。  

    $ del-gcda-cnt.sh ~/work/opencv2/opencv-2.4.11-gcc/build  
   /home/hoge/work/opencv2/opencv-2.4.11-gcc/build 以下の、既存のgcdaファイルと、cntファイルを削除。  

    $ g++ -coverage -o sobel sobel.cpp  `pkg-config --cflags opencv` `pkg-config --libs opencv`  
    $ ./sobel  
   ~/work/opencv2/opencv-2.4.11-gcc/build 以下にgcdaファイルが生成されます。  

● 命令実行回数情報の総数を算出 mk_func_ct.pyを実行。    

    $ python3 mk_func_ct.py ~/work/opencv2/opencv-2.4.11-gcc/build  
   every_func.cntが結果として出力されます。  

● 命令実行回数情報の総数をソート  
show_count.pyを実行。   

    $ python3 show_count.py every_func.cnt > opencv2_sort.cnt  
  ソートされた結果が、opencv_sort.cntに出力されます。  

● 注意  
上述では、opencv2ライブラリの演算数カウントのみを行います。opencv2ライブラリを使うプログラム
の演算数もカウントしたい場合は、別途、cntファイルまでを作成し結合した後、show_count.pyにて
集計してください。  

==========================================================================================================
##2.PCL Library  
[  PCL source code downloa](http://pointclouds.org/downloads/linux.html)  
[  PointCloudLibrary/pcl](https://github.com/PointCloudLibrary/pcl/releases)  
*Needed extra libs: eigen3 / flann / boost / qt4 / openni* 
###  ■Appendix4 - PCL (Point Cloud Library)のビルド  
    $ sudo apt-get -y install libeigen3-dev  
    $ sudo apt-get -y install libflann-dev  
    $ sudo apt-get install libboost-all-dev  
    $ sudo apt-get install libqt4-dev libvtk5-qt4-dev  
    $ sudo apt-get install openni-dev  
    $ sudo apt-get install libusb-1.0-0-dev  
    $ mkdir pcl  
    $ cd pcl  
    $ tar zxvf pcl-pcl-1.7.2.tar.gz  
    $ cd pcl-pcl-1.7.2  
    $ mdkir build  
    $ cd build  
    $ cmake -DCMAKE_BUILD_TYPE=Release ..  
    $ make -j2  
    $ sudo make install   

----------------------------------------------------------
##Building the project using CMake from the command-line:  
Linux:  
    `export OpenCV_DIR="~/OpenCV/build"`  
    `mkdir build`  
    `cd build`  
    `cmake -D OpenCV_DIR=$OpenCV_DIR ..`  
    `make `  

------------------------------------------------------------------------------
###Debug Infomation  

  GPUSURFFeatureMatcher.cpp & GPUSURFFeatureMatcher.h  
    Add   
  `#include <opencv2/nonfree/gpu.hpp> `   
  For Gpu_Surf is *nonfree* in OpenCV-2.4.10  
  
  error C2039: 'toROSMsg' : is not a member of 'pcl'  
  Add this line to solve it  
  `#include < pcl/ros/conversions.h >  `  
  
=====================================================================================================
##3.SSBA-3.0 Library

sfm -> 3rdparty ->SSBA-3.0 -> build --- cmake necessary

*On Linux
    `$ mkdir build`  
    `$ cd build`  
    `$ cmake -SSBA_LIBRARY_DIR=../../SSBA-3.0/build -G "Unix Makefiles" ..`  
    `$ make `  

=======================================================================================================

*https://github.com/royshil/SfM-Toy-Library*  
*https://github.com/MasteringOpenCV/code/tree/master/Chapter4_StructureFromMotion*  

=======================================================================================================
-------------------------------------------------------------------------------------------------------
##batch1.sh
    #!/bin/sh
    cur_dir=$PWD
    wrk_dir=/home/sunrise/work/study/ope-count/opencv3
    ocv_dir=/home/sunrise/work/opencv3/opencv-3.0.0-gcc/build
    img_fir=/home/sunrise/work/study/0-img-data
    #clear work
    rm $wrk_dir/*.log $wrk_dir/*.srt $wrk_dir/every_func.cnt 1>/dev/null 2>/dev/null
    log_fn=$1.log
    srt_fn=$1.srt
    find $ocv_dir -type f -name '*.gcda' -delete
    find $ocv_dir -type f -name '*.cnt' -delete
    find $cur_dir -type f -name '*.gcda' -delete
    find $cur_dir -type f -name '*.cnt' -delete
    ./$1 $2 $3 $4
    cd $wrk_dir
    echo 'start python phase'
    python3 mk_func_ct.py $ocv_dir > $log_fn
    mv every_func.cnt _every_func.cnt
    python3 mk_func_ct.py $cur_dir >> $log_fn  
    cat every_func.cnt _every_func.cnt > __every_func.cnt  
    rm  every_func.cnt _every_func.cnt  
    mv __every_func.cnt every_func.cnt  
    python3 show_count.py every_func.cnt > $srt_fn  
    mv $log_fn $cur_dir  
    mv $srt_fn $cur_dir  
    cd $cur_dir  

------------------------------------------------------------------------------------------------------
##build.sh
    #!/bin/bash
    g++ -coverage -o $1 $1.cpp `pkg-config --cflags opencv` `pkg-config --libs opencv`  
    clang++ -gline-tables-only -fno-inline -S -emit-llvm -o $1.ll -c $1.cpp `pkg-config --cflags opencv`  

------------------------------------------------------------------------------------------------------
##Comand Exec  
    $ source ./.bashrc  
    $ pkg-config --cflags opencv
    asd@asd:~/work/test_$ chmod +x ../build.sh			        **********
    asd@asd:~/work/test_$ chmod +x ../batch1.sh			        **********
    asd@asd:~/work/test_$ ls ..
      batch1.sh  batch1.sh~  build.sh  ope-counter  opencv2  test_
    asd@asd:~/work/test_$ ../build.sh sobel				  **********
    asd@asd:~/work/test_$ ../batch1.sh sobel snp_m1_r.bmp		**********
    start python phase
 
=========================================================================================================