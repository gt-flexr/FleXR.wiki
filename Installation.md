# MXRE Installation
## Ubuntu
### MXRE Dependencies
#### 1. OpenCV: compile and install OpenCV from the source
```bash
# Install libraries
sudo apt install build-essential cmake pkg-config unzip yasm checkinstall libjpeg-dev libpng-dev libtiff-dev libavcodec-dev libavformat-dev libswscale-dev libavresample-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libxvidcore-dev x264 libx264-dev libfaac-dev libmp3lame-dev libtheora-dev libdc1394-22 libdc1394-22-dev libxine2-dev libv4l-dev v4l-utils libfaac-dev libmp3lame-dev libvorbis-dev libgtk-3-dev libatlas-base-dev gfortran ocl-icd-opencl-dev

# Get OpenCV >=3.4.10
wget -O opencv.zip https://github.com/opencv/opencv/archive/3.4.10.zip
wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/3.4.10.zip
unzip opencv.zip
unzip opencv_contrib.zip
cd opencv-3.4.10 && mkdir build && cd build
```

##### 1.1. Without CUDA
If you don't have Nidia GPU with CUDA, use these commands.

You have to modify YOUR_VERSION and YOUR_PATH/opencv_contrib/modules with your versions and path.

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
make -j4
sudo make install
```

##### 1.2. With CUDA
If you have Nidia GPU with CUDA, use these commands.
From OpenCV4, your CUDA arch version must be >=5.3 by [this reference](https://en.wikipedia.org/wiki/CUDA#GPUs_supported). If your GPU has the lower arch version, use 3.4.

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
make -j4
sudo make install
```

---

#### 2. OpenGL
```bash
# OpenGL
sudo apt install libglfw3-dev libgles2-mesa-dev mesa-utils freeglut3-dev libglu1-mesa libglu1-mesa-dev mesa-common-dev mesa-utils-extra libglew1.5 libglew1.5-dev libgl1-mesa-glx libgl1-mesa-dev glmark2 glmark2-es2

# GLM
sudo apt install libglm-dev

# Assimp
wget -O assimp.zip https://github.com/assimp/assimp/archive/v4.1.0.zip && unzip assimp.zip
cd assimp-4.1.0 && mkdir build && cd build
cmake .. && make -j4 && sudo make install
```

---

#### 3. RaftLib: compile and install RaftLib from the source
```
git clone https://github.com/RaftLib/RaftLib.git && cd RaftLib
git checkout v2020.07.01
mkdir build && cd build && cmake ..
make -j4 && make test
sudo make install
```

---

#### 4. ZeroMQ: compile and install ZeroMQ from the source
```
# libzmq
sudo apt install libsodium-dev
git clone https://github.com/zeromq/libzmq.git && cd libzmq
git checkout v4.3.4
mkdir build && cd build && cmake ..
make -j4
sudo make install

# cppzmq
git clone https://github.com/zeromq/cppzmq.git && cd cppzmq
git checkout v4.7.0
mkdir build && cd build && cmake ..
make -j4
sudo make install
```

---

#### 5. FFmpeg: compile and install FFmpeg from the source
##### 5.1. Install FFmpeg dependencies
```
sudo apt-get update -qq && sudo apt-get -y install autoconf automake \
  build-essential libass-dev libfreetype6-dev libsdl2-dev \
  libtool libva-dev libvdpau-dev libvorbis-dev libxcb1-dev libxcb-shm0-dev \
  libxcb-xfixes0-dev pkg-config texinfo wget zlib1g-dev nasm yasm libx264-dev \
  libx265-dev libnuma-dev libvpx-dev libfdk-aac-dev libmp3lame-dev \
  libopus-dev
```

##### 5.2. Without NVCODEC
NVCODEC is Nvidia CUDA accelerated GPU encoder/decoder. If you don't have Nvidia GPU with CUDA, follow these scripts.
You have to modify YOUR_PKG_CONFIG_PATH.

```
git clone https://github.com/FFmpeg/FFmpeg.git && cd FFmpeg
git checkout release/4.3
PKG_CONFIG_PATH="$(pwd)/build/lib/pkgconfig" &&
./configure \
  --prefix="$(pwd)/build" \
  --pkg-config-flags="--static" \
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
  --enable-nonfree && \
  make -j4 && \
  make install
sudo cp $(pwd)/build/lib/pkgconfig/*.pc YOUR_PKG_CONFIG_PATH
```

##### 5.3. With NVCODEC
NVCODEC is Nvidia CUDA accelerated encoder/decoder. If you have Nvidia GPU with CUDA & Nvidia-driver, follow these scripts.

You need to checkout to the proper version of nv-codec-headers w.r.t. your Nvidia-driver version.
You have to modify NVCODEC_VER_FOR_YOUR_NVIDIA_DRIVER, YOUR_CUDA_LIB_PATH, YOUR_CUDA_INCLUDE_PATH, YOUR_CUDA_LIB_PATH, and YOUR_PKG_CONFIG_PATH.

```
# nvcodecs
git clone https://github.com/FFmpeg/nv-codec-headers.git && cd nv-codec-headers
git checkout NVCODEC_VER_FOR_YOUR_NVIDIA_DRIVER # refer README of each branch in https://github.com/FFmpeg/nv-codec-headers
make -j4 && sudo make install

# ffmpeg
git clone https://github.com/FFmpeg/FFmpeg.git && cd FFmpeg
git checkout release/4.3
export LD_LIBRARY_PATH=YOUR_CUDA_LIB_PATH # ex) /usr/local/cuda/lib64 
PKG_CONFIG_PATH="$(pwd)/build/lib/pkgconfig" &&
./configure \
  --prefix="$(pwd)/build" \
  --pkg-config-flags="--static" \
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
  --extra-cflags=YOUR_CUDA_INCLUDE_PATH \ # ex) -I/usr/local/cuda/include
  --extra-ldflags=YOUR_CUDA_LIB_PATH \ # ex) -L/usr/local/cuda/lib64
  --enable-nonfree && \
  make -j4 && \
  make install
sudo cp $(pwd)/build/lib/pkgconfig/*.pc YOUR_PKG_CONFIG_PATH
```

---

#### 6. yaml-cpp
```
git clone https://github.com/jbeder/yaml-cpp.git && cd yaml-cpp
git checkout yaml-cpp-0.6.3
mkdir build && cd build
cmake .. -DYAML_BUILD_SHARED_LIBS=OFF && make -j4 && ./test/yaml-cpp-tests
sudo make install
```

---

#### 7. spdlog
```
git clone https://github.com/gabime/spdlog.git && cd spdlog
git checkout v1.8.2
mkdir build && cd build
cmake .. && make -j4
sudo make install
```

---

#### 8. uvgRTP (Temporary)
```
git clone https://github.com/jheo4/uvgRTP.git
cd uvgRTP && git checkout install_test && mkdir build && cd build
cmake .. && make -j4
sudo make install
```
---

#### 9. rosbag
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
curl -sSL 'http://keyserver.ubuntu.com/pks/lookup?op=get&search=0xC1CF6E31E6BADE8868B172B4F42ED6FBAB17C654' | sudo apt-key add -
sudo apt update
sudo apt install ros-melodic-ros-base ros-melodic-rosbag
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc && source ~/.bashrc
```
---

### MXRE Install
#### Get codes and compile
```
git clone https://github.com/jheo4/mxre.git && cd mxre
mkdir builds && cd builds && cmake ..
make -j4
```

#### Resources
All graphics resources for examples can be found [here](https://drive.google.com/drive/folders/15-M4U2OQS29UK85EzUB_a-TwBy_j5TCH). Download graphic models and video into mixre_project_home/resources.
```
# Generate input frames from video files
mkdir 1080p && mkdir 720p && mkdir 480p
ffmpeg  -i 1080p.mkv -vf fps=15 1080p/video_%06d.png
ffmpeg  -i 720p.mkv -vf fps=15 720p/video_%06d.png
ffmpeg  -i 480p.mkv -vf fps=15 480p/video_%06d.png
```
