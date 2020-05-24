### CMake Installation

* Download & installation cmake   
  https://cmake.org/download/

* Paramètrage du path

* Test version   
  ```cmake --version```

### openCV Installation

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

### Opencv installation - brew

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


