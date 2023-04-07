# Docker Container Option
Because FleXR is dependent on several libraries, we provide [containers](https://hub.docker.com/r/jheo4/flexr/tags) via Dockerhub to address the setup complexity and compatibility issues of the libraries.

If you don't have GPU or the current container for nvidia GPU is incompatible, you should follow the below instructions to setup FleXR locally or create your own container.



# FleXR Dependencies
## 1. OpenCV4
### 1.1. From Package Manager
If you don't need GPU acceleration, it is fine to install it from package manager.
```bash
sudo apt update && sudo apt install libopencv-dev python3-opencv
```

### 1.2. From Source (tested with OpenCV 4.4.0)
#### Get OpenCV4 4.4.0 with dependencies
```bash
sudo apt install build-essential cmake pkg-config unzip yasm checkinstall libjpeg-dev libpng-dev libtiff-dev libavcodec-dev libavformat-dev libswscale-dev libavresample-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libxvidcore-dev x264 libx264-dev libfaac-dev libmp3lame-dev libtheora-dev libdc1394-22 libdc1394-22-dev libxine2-dev libv4l-dev v4l-utils libfaac-dev libmp3lame-dev libvorbis-dev libgtk-3-dev libatlas-base-dev gfortran ocl-icd-opencl-dev

wget -O opencv.zip https://github.com/opencv/opencv/archive/4.4.0.zip
wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/4.4.0.zip
unzip opencv.zip
unzip opencv_contrib.zip
cd opencv-4.4.0 && mkdir build && cd build
```
#### Without CUDA
If you don't have Nidia GPU with CUDA, use these commands. You have to modify YOUR_VERSION and YOUR_PATH/opencv_contrib/modules with your versions and path.
```bash
cmake \
    -D CMAKE_BUILD_TYPE=RELEASE \
    -D BUILD_opencv_python3=ON \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D CMAKE_CXX_COMPILER=/usr/bin/g++-YOUR_VERSION \
    -D CMAKE_C_COMPILER=/usr/bin/gcc-YOUR_VERSION \
    -D PYTHON3_EXECUTABLE=/usr/bin/python3 \
    -D PYTHON_INCLUDE_DIR=/usr/include/python3.6 \
    -D PYTHON_INCLUDE_DIR2=/usr/include/x86_64-linux-gnu/python3.6m \
    -D PYTHON_LIBRARY=/usr/lib/x86_64-linux-gnu/libpython3.6m.so \
    -D WITH_OPENCL=ON \
    -D ENABLE_FAST_MATH=1 \
    -D WITH_V4L=ON \
    -D WITH_VTK=ON \
    -D WITH_QT=OFF \
    -D WITH_OPENGL=ON \
    -D WITH_GSTREAMER=ON \
    -D CUDA_NVCC_FLAGS=--expt-relaxed-constexpr \
    -D INSTALL_PYTHON_EXAMPLES=ON \
    -D OPENCV_GENERATE_PKGCONFIG=YES \
    -D OPENCV_PC_FILE_NAME=opencv.pc \
    -D OPENCV_ENABLE_NONFREE=ON \
    -D OPENCV_EXTRA_MODULES_PATH=YOUR_PATH/opencv_contrib/modules \
    -D BUILD_EXAMPLES=ON ..
make -j$(nproc)
sudo make install
```

#### With CUDA
If you have Nidia GPU with CUDA, use these commands.
From OpenCV4, your CUDA arch version must be >=5.3 by [this reference](https://en.wikipedia.org/wiki/CUDA#GPUs_supported).
You have to modify YOUR_VERSION, YOUR_GPU_ARCH_BIN, and YOUR_PATH/opencv_contrib/modules with your versions and path.
```bash
cmake \
    -D CMAKE_BUILD_TYPE=RELEASE \
    -D BUILD_opencv_python3=ON \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D CMAKE_CXX_COMPILER=/usr/bin/g++-YOUR_VERSION \
    -D CMAKE_C_COMPILER=/usr/bin/gcc-YOUR_VERSION \
    -D PYTHON3_EXECUTABLE=/usr/bin/python3 \
    -D PYTHON_INCLUDE_DIR=/usr/include/python3.6 \
    -D PYTHON_INCLUDE_DIR2=/usr/include/x86_64-linux-gnu/python3.6m \
    -D PYTHON_LIBRARY=/usr/lib/x86_64-linux-gnu/libpython3.6m.so \
    -D WITH_OPENCL=ON \
    -D WITH_CUDA=ON \
    -D WITH_CUBLAS=1 \
    -D ENABLE_FAST_MATH=1 \
    -D CUDA_FAST_MATH=1 \
    -D CUDA_ARCH_BIN=YOUR_GPU_ARCH_BIN \
    -D BUILD_opencv_cudacodec=OFF \
    -D WITH_V4L=ON \
    -D WITH_QT=OFF \
    -D WITH_VTK=ON \
    -D WITH_OPENGL=ON \
    -D WITH_GSTREAMER=ON \
    -D CUDA_NVCC_FLAGS=--expt-relaxed-constexpr \
    -D INSTALL_PYTHON_EXAMPLES=ON \
    -D OPENCV_GENERATE_PKGCONFIG=YES \
    -D OPENCV_PC_FILE_NAME=opencv.pc \
    -D OPENCV_ENABLE_NONFREE=ON \
    -D OPENCV_EXTRA_MODULES_PATH=YOUR_PATH/opencv_contrib/modules \
    -D BUILD_EXAMPLES=ON ..
make -j$(nproc)
sudo make install
```

---

## 2. OpenGL & Vulkan
```bash
# OpenGL
sudo apt install libglfw3-dev libgles2-mesa-dev mesa-utils freeglut3-dev libglu1-mesa libglu1-mesa-dev mesa-common-dev mesa-utils-extra libglew2.1 libglew-dev libgl1-mesa-glx libgl1-mesa-dev glmark2 glmark2-es2 libglm-dev

# Vulkan
sudo apt install libvulkan1 mesa-vulkan-drivers vulkan-utils

# Assimp (optional)
wget -O assimp.zip https://github.com/assimp/assimp/archive/v4.1.0.zip && unzip assimp.zip
cd assimp-4.1.0 && mkdir build && cd build
cmake .. && make -j$(nproc) && sudo make install
```

---

## 3. RaftLib
```
git clone https://github.com/jheo4/RaftLib.git && cd RaftLib
mkdir build && cd build && cmake ..
make -j$(nproc) && make test
sudo make install
```

---

## 4. ZeroMQ
```
# libzmq
sudo apt install libsodium-dev
git clone https://github.com/zeromq/libzmq.git && cd libzmq
git checkout v4.3.4
mkdir build && cd build && cmake ..
make -j$(nproc)
sudo make install

# cppzmq
git clone https://github.com/zeromq/cppzmq.git && cd cppzmq
mkdir build && cd build && cmake ..
make -j$(nproc)
sudo make install
```

---

## 5. FFmpeg
### 5.1. From Package Manager
If you don't need hardware accelerated codecs such as NVCODEC, it is fine to install it from package manager.
```
sudo apt-get update -qq && sudo apt-get -y install autoconf automake \
  build-essential libass-dev libfreetype6-dev libsdl2-dev \
  libtool libva-dev libvdpau-dev libvorbis-dev libxcb1-dev libxcb-shm0-dev \
  libxcb-xfixes0-dev pkg-config texinfo wget zlib1g-dev nasm yasm libx264-dev \
  libx265-dev libnuma-dev libvpx-dev libfdk-aac-dev libmp3lame-dev \
  libopus-dev libjpeg-dev libpng-dev libtiff-dev libavcodec-dev libavformat-dev \
  libswscale-dev libavresample-dev libxvidcore-dev x264 libx264-dev libfaac-dev \
  libmp3lame-dev libtheora-dev libdc1394-22 libdc1394-22-dev libxine2-dev libv4l-dev \
  v4l-utils libfaac-dev libmp3lame-dev libvorbis-dev
```

### 5.2. From Source with NVCODEC
NVCODEC is Nvidia CUDA accelerated encoder/decoder. If you have Nvidia GPU with CUDA & Nvidia-driver, follow these scripts.
You need to checkout to the proper version of nv-codec-headers w.r.t. your Nvidia-driver version.
You have to modify NVCODEC_VER_FOR_YOUR_NVIDIA_DRIVER, YOUR_CUDA_LIB_PATH, YOUR_CUDA_INCLUDE_PATH, YOUR_CUDA_LIB_PATH, and YOUR_PKG_CONFIG_PATH.

```
sudo apt-get update -qq && sudo apt-get -y install autoconf automake \
  build-essential libass-dev libfreetype6-dev libsdl2-dev \
  libtool libva-dev libvdpau-dev libvorbis-dev libxcb1-dev libxcb-shm0-dev \
  libxcb-xfixes0-dev pkg-config texinfo wget zlib1g-dev nasm yasm libx264-dev \
  libx265-dev libnuma-dev libvpx-dev libfdk-aac-dev libmp3lame-dev \
  libopus-dev

# NVCODEC
git clone https://github.com/FFmpeg/nv-codec-headers.git && cd nv-codec-headers
git checkout NVCODEC_VER_FOR_YOUR_NVIDIA_DRIVER # refer README of each branch in https://github.com/FFmpeg/nv-codec-headers
make -j$(nproc) && sudo make install

# ffmpeg
git clone https://github.com/FFmpeg/FFmpeg.git && cd FFmpeg
git checkout release/4.3
export LD_LIBRARY_PATH=YOUR_CUDA_LIB_PATH # ex) /usr/local/cuda/lib64 
PKG_CONFIG_PATH="$(pwd)/build/lib/pkgconfig" &&
./configure \
  --prefix="$(pwd)/build" \
  --enable-shared \
  --enable-pic \
  --extra-libs="-lpthread -lm" \
  --bindir="$(pwd)/build/bin" \
  --enable-gpl \
  --enable-libass \
  --enable-libfdk-aac \
  --enable-libfreetype \
  --enable-libmp3lame \
  --enable-libopus \
  --enable-libvorbis \
  --enable-libvpx \
  --enable-libx264 \
  --enable-libx265 \
  --enable-cuda  \
  --enable-cuvid \
  --enable-nvenc \
  --enable-libnpp \
  --extra-cflags="YOUR_CUDA_INCLUDE_PATH" \ # ex) -I/usr/local/cuda/include
  --extra-ldflags="YOUR_CUDA_LIB_PATH" \ # ex) -L/usr/local/cuda/lib64
  --enable-nonfree && \
  make -j$(nproc) && \
  make install
sudo cp $(pwd)/build/lib/pkgconfig/*.pc YOUR_PKG_CONFIG_PATH
```

---

## 6. yaml-cpp
```
git clone https://github.com/jbeder/yaml-cpp.git && cd yaml-cpp
git checkout yaml-cpp-0.6.3
mkdir build && cd build
cmake .. -DYAML_BUILD_SHARED_LIBS=ON && make -j$(nproc) && ./test/yaml-cpp-tests
sudo make install
```

---

## 7. spdlog
```
git clone https://github.com/gabime/spdlog.git && cd spdlog
git checkout v1.8.2
mkdir build && cd build
cmake .. && make -j$(nproc)
sudo make install
```

---

## 8. uvgRTP
```
sudo apt install libcrypto++-dev
git clone https://github.com/jheo4/uvgRTP.git
cd uvgRTP && mkdir build && cd build
cmake -DDISABLE_CRYPTO=1 .. && make -j$(nproc)
sudo make install
```
---

## 9. rosbag
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

# 18.04 ROS melodic
curl -sSL 'http://keyserver.ubuntu.com/pks/lookup?op=get&search=0xC1CF6E31E6BADE8868B172B4F42ED6FBAB17C654' | sudo apt-key add -
sudo apt update
sudo apt install ros-melodic-ros-base ros-melodic-rosbag
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc && source ~/.bashrc

# 20.04 ROS noetic
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo apt update
sudo apt install ros-noetic-ros-base ros-noetic-rosbag
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc && source ~/.bashrc
```
---

## 10. Catch2
```
git clone https://github.com/jheo4/Catch2.git
cd Catch2
cmake -Bbuild -H. -DBUILD_TESTING=OFF
sudo cmake --build build/ --target install
```
---

## 10. Boost
```
sudo apt-get install libboost-all-dev
```
---

## 11. Shared memory queue
```
git clone https://github.com/gt-flexr/FleXR_ShmQ.git
cd FleXR_ShmQ && mkdir build && cd build && cmake ..
make -j$(nproc)
sudo make install
```
---
## Get FleXR
### Get codes and compile
```
git clone https://github.com/jheo4/FleXR.git && cd FleXR
mkdir build && cd build && cmake ..
make -j$(nproc)
```

### Increase UDP buffer size
```
sudo sysctl -w net.core.rmem_max=26214400
sudo sysctl -w net.core.rmem_default=26214400
```