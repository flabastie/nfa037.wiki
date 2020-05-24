### CMake Installation

* Download & installation cmake   
  https://cmake.org/download/

* Paramètrage du path

* Test version   
  ```cmake --version```

### openCV installation

* Tutoriel installation   
  [Doc OpenCV installation](https://docs.opencv.org/master/d0/db2/tutorial_macos_install.html)

* Getting the Cutting-edge OpenCV from the Git Repository    
```git clone https://github.com/opencv/opencv.git```

* Création dossier build_opencv   
  mkdir build_opencv   
  cd build_opencv   

* ```cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_EXAMPLES=ON ../opencv```  
* ```make -j7```   

* To use OpenCV in your CMake-based projects through find_package(OpenCV)   
  specify OpenCV_DIR=<path_to_build_or_install_directory> variable. 

### openCV installation with brew

* Tutoriel installation - XCode   
  [Doc openCV Installation](https://blog.axopen.com/2019/11/installation-et-utilisation-de-opencv-avec-xcode/)   
* brew install opencv   
  openCV est installée dans /usr/local/Cellar/   
* pkg-config --cflags --libs opencv4
* Dans _Build Settings / Header Search Paths_  
  ```/usr/local/Cellar/opencv/4.3.0_3/include/opencv4```
* Idem dans _Build Settings / Library Search Paths_  
  ```/usr/local/Cellar/opencv/4.3.0_3/include/opencv4```
* Dans _Build Settings / Other Linker Flags_   
  ajouter résultat de la commande :   
  ```pkg-config --cflags --libs opencv4```

```
-I/usr/local/Cellar/opencv/4.3.0_3/include/opencv4/opencv -I/usr/local/Cellar/opencv/4.3.0_3/include/opencv4 -L/usr/local/Cellar/opencv/4.3.0_3/lib -lopencv_gapi -lopencv_stitching -lopencv_alphamat -lopencv_aruco -lopencv_bgsegm -lopencv_bioinspired -lopencv_ccalib -lopencv_dnn_objdetect -lopencv_dnn_superres -lopencv_dpm -lopencv_highgui -lopencv_face -lopencv_freetype -lopencv_fuzzy -lopencv_hfs -lopencv_img_hash -lopencv_intensity_transform -lopencv_line_descriptor -lopencv_quality -lopencv_rapid -lopencv_reg -lopencv_rgbd -lopencv_saliency -lopencv_sfm -lopencv_stereo -lopencv_structured_light -lopencv_phase_unwrapping -lopencv_superres -lopencv_optflow -lopencv_surface_matching -lopencv_tracking -lopencv_datasets -lopencv_text -lopencv_dnn -lopencv_plot -lopencv_videostab -lopencv_videoio -lopencv_xfeatures2d -lopencv_shape -lopencv_ml -lopencv_ximgproc -lopencv_video -lopencv_xobjdetect -lopencv_objdetect -lopencv_calib3d -lopencv_imgcodecs -lopencv_features2d -lopencv_flann -lopencv_xphoto -lopencv_photo -lopencv_imgproc -lopencv_core
```
