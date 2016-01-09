Welcome to the Mandelbrot-Zoomer-using-OpenCV-and-CUDA wiki!

Installation:

`$ git clone https://github.com/ViktorSimko/Mandelbrot-Zoomer-using-OpenCV-and-CUDA.git`  
`$ cd Mandelbrot-Zoomer-using-OpenCV-and-CUDA`  
`$ mkdir build`  
`$ cd build`  
If you have a CUDA capable device just type:  
`$ cmake ..`  
or to use CPU:  
`$ cmake -Duse_cuda=OFF ..`  
`$ make`  