# Maintainer: yuwu
#
# ros2-humble-arch: ROS 2 Humble for Arch Linux in one package. It contains
# everything in ROS 2's ros2.repos release manifest (what the AUR ros2-humble
# builds: rclcpp/rclpy, tf2, rviz2, rqt, launch, rosbag2, ...) plus the
# repositories in extra.repos: MoveIt 2, ros2_control, ros2_controllers, xacro,
# joint_state_publisher, teleop (joy, teleop_twist_joy, teleop_twist_keyboard),
# cameras (usb_cam, image_pipeline with camera_calibration, cv_bridge,
# image_transport_plugins, rqt_image_view) and their dependencies. Everything is
# built against Eigen 3.4.0, assimp 5.2.2 and OpenCV 4.5.4, the versions Ubuntu
# 22.04 ships, and installed with them into /opt/ros/humble.
#
# Derived from the AUR ros2-humble recipe at commit 203d02b6e3f2 (2026.02.20).
# Every change from that recipe is listed in PATCHES.md. Its credits:
# Contributor: Mohammad Mostafa Farzan <m2_farzan@yahoo.com>
# Contributor: mjbogusz <mjbogusz+github@gmail.com>
# Contributor: yuanyuyuan <az6980522@gmail.com>
# Contributor: Rémy B. (github.com/KirrimK)
# Contributor: Renato Caldas (github.com/rmsc)
# Contributor: goekce (github.com/goekce)
# Contributor: David Castellon (github.com/bobosito000)
# Contributor: Yannic Wehner <yannic.wehner@gmail.com> (github.com/ElCap1tan)
# Contributor: Kino <github.com/cybaol>
# Contributor: Zijian <github.com/zijian-x>
# Contributor: Jingbei Li <github.com/petronny>
# Contributor: Levi Tempfli <github.com/levtempfli>
# Acknowledgment: the AUR recipe is hugely based on the `ros2-arch-deps` AUR
# package, maintained by T. Borgert.

pkgname=ros2-humble-arch
pkgver=2026.02.20
pkgrel=7
_eigen_ver=3.4.0
_assimp_ver=5.2.2
_opencv_ver=4.5.4
_boost_ver=1.86.0
_boost_dir=boost_${_boost_ver//./_}
pkgdesc="ROS 2 Humble with MoveIt 2, ros2_control, xacro and camera packages, built against Eigen 3.4.0, assimp 5.2.2 and OpenCV 4.5.4 to match Ubuntu 22.04"
url="https://docs.ros.org/en/humble/"
arch=('x86_64')
# Main licenses only; each repository's license text is in /usr/share/licenses/ros2-humble-arch.
license=('Apache-2.0' 'BSD-3-Clause' 'MPL-2.0' 'BSL-1.0')
depends=(
    'ros2-arch-deps'
    'console-bridge'   # AUR. Without it, console_bridge_vendor builds its bundled copy, which fails on CMake 4
    'python-psutil'    # ros2 doctor
    'qt6-base'
    'nvidia-cg-toolkit'
    'zlib'             # for the bundled assimp 5.2.2 (PATCHES.md #18)
    'openssl-3'        # Fast-DDS, Cyclone DDS, warehouse_ros (PATCHES.md #22)
    # for the bundled OpenCV 4.5.4 (PATCHES.md #19): image formats and GTK 3
    # windows as on Ubuntu, and FFmpeg 4.4, which usb_cam also uses (#20)
    'ffmpeg4.4'
    'gtk3'
    'libjpeg-turbo'
    'libpng'
    'libtiff'
    'libwebp'
    'openjpeg2'
    'gmock'
    # for the repositories in extra.repos (MoveIt, ros2_control, ...)
    'boost'            # headers too: packages built against MoveIt need them
    'bullet'
    'elfutils'         # libdw, for backward_ros
    'fmt'
    'libcap'           # realtime_tools
    'libogg'           # theora_image_transport
    'libtheora'        # theora_image_transport
    'python-graphviz'  # ros2 control view_controller_chains
    'python-jinja'     # generate_parameter_library
    'python-lxml'
    'python-rospkg'    # AUR (built in build.sh's deps stage); rqt_joint_trajectory_controller
    'python-semver'    # camera_calibration
    'python-typeguard' # generate_parameter_library
    'python-yaml'
    'qhull'
    'sdl2'             # joy (game controllers); provided by Arch's sdl2-compat
    'tl-expected'
    'v4l-utils'        # usb_cam; also v4l2-ctl, which lists cameras and their formats
)
optdepends=(
    'python-matplotlib: rqt_plot'
    'python-pyqtgraph: rqt_plot'
)
# pyqt-builder: sip-build generates qt_gui_cpp's Python bindings with it (PATCHES.md #21)
makedepends=('cmake' 'git' 'pyqt-builder')
provides=("ros2-humble=${pkgver}" 'ros2-humble-base')
conflicts=('ros2-humble' 'ros2-humble-base' 'ros2-humble-debug'
           'ros2-humble-core' 'ros2-humble-extras' 'ros2-humble-eigen3')  # earlier versions of this repository
source=(
    "ros2::git+https://github.com/ros2/ros2#tag=release-humble-${pkgver//.}"
    "eigen-${_eigen_ver}.tar.gz::https://gitlab.com/libeigen/eigen/-/archive/${_eigen_ver}/eigen-${_eigen_ver}.tar.gz"
    'extra.repos'
    "https://archives.boost.io/release/${_boost_ver}/source/${_boost_dir}.tar.bz2"
    "assimp-${_assimp_ver}.tar.gz::https://github.com/assimp/assimp/archive/v${_assimp_ver}.tar.gz"
    "opencv-${_opencv_ver}.tar.gz::https://github.com/opencv/opencv/archive/${_opencv_ver}.tar.gz"
    "opencv_contrib-${_opencv_ver}.tar.gz::https://github.com/opencv/opencv_contrib/archive/${_opencv_ver}.tar.gz"
    'python_qt_binding-sip6.patch'
)
sha256sums=('69c4e09effda8125d1a4ce3edaafc3a40b00fb7a2245bc0586d30c81aa701d5f'
            '8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72'
            '6e45217afdd35ecddff313c82396be5702f679b4a276b87cbc7cf969ebf09052'
            '1bed88e40401b2cb7a1f76d4bab499e352fa4d0c5f31c0dbae64e24d34d7513b'
            'ad76c5d86c380af65a9d9f64e8fc57af692ffd80a90f613dfc6bd945d0b80bb4'
            'c20bb83dd790fc69df9f105477e24267706715a9d3c705ca1e7f613c7b3bad3d'
            'ad74b440b4539619dc9b587995a16b691246023d45e34097c73e259f72de9f81'
            '4b24c9ec530d9f9ef7273b9acac13871b81278726fa17a88eca8e8df0797996c')
# Only a small part of Boost is used (below), so the archive isn't unpacked whole.
noextract=("${_boost_dir}.tar.bz2")
install=ros2-humble-arch.install
# makepkg's default "debug" option would also produce a -debug package many times
# the size of this one; it is rarely used, so skip it. LTO (also a makepkg
# default) makes MoveIt's link steps use several GB each, and ROS isn't tested
# with it upstream, so it is off too (PATCHES.md #14). "staticlibs" keeps the
# static libraries makepkg would otherwise delete: octomap's CMake files list
# them, and CMake refuses to load a package whose listed files are missing
# (PATCHES.md #16).
options=('!debug' '!lto' 'staticlibs')

_ros_root=/opt/ros/humble
# Eigen 3.4.0 is installed here during the build. It sits inside the Eigen source
# folder, which carries a COLCON_IGNORE so colcon never treats Eigen as a ROS package.
_eigen_stage=eigen-${_eigen_ver}/stage

# assimp 5.2.2 (PATCHES.md #18), the mesh loader RViz and MoveIt use. Arch's
# newer assimp rejects meshes that Ubuntu 22.04's 5.2.2 loads. Like Eigen, it is
# installed into a staging folder during the build (with a COLCON_IGNORE in its
# source folder) and shipped in /opt/ros/humble.
_assimp_stage=assimp-${_assimp_ver}/stage

# OpenCV 4.5.4 (PATCHES.md #19), for cv_bridge, image_geometry and the camera
# packages, which don't build against Arch's OpenCV 5. Unlike Eigen and assimp
# it is configured for /opt/ros/humble and installed into the staging folder
# with DESTDIR, because OpenCV compiles its install folder into its libraries
# (where cv::samples::findFile looks for its data files). The build uses
# $_opencv_stage$_ros_root.
_opencv_stage=opencv-${_opencv_ver}/stage
# The OpenCV modules built: the main ones except gapi (which downloads a library
# while it configures and which nothing here uses), plus ArUco markers from
# opencv_contrib. python3 is cv2.
_opencv_modules=(
    core imgproc imgcodecs videoio highgui calib3d features2d flann dnn objdetect
    photo video ml stitching aruco python3
)

# Boost 1.86 headers for course code written against Boost.Asio APIs that Boost
# 1.87 removed (PATCHES.md #17). Installed outside CMake's search paths, in
# /opt/ros/humble/opt/boost_1_86, and used only by the projects that
# _course_settings_install (below) names. Only the libraries Boost.Asio uses are
# kept: the headers GCC 16 opens for the Mitsubishi driver's Asio code, in C++17
# to C++23 mode, taken a whole library folder at a time. 22 MB instead of 180.
_boost_stage=boost-${_boost_ver}
_boost_root=$_ros_root/opt/boost_1_86
_boost_subset=(
    asio asio.hpp assert assert.hpp cerrno.hpp config config.hpp core cstdint.hpp
    date_time detail exception limits.hpp mpl numeric/conversion operators.hpp
    preprocessor shared_ptr.hpp smart_ptr static_assert.hpp system
    throw_exception.hpp type.hpp type_traits version.hpp
)

# Not built:
#  - rosidl_typesupport_introspection_tests: PATCHES.md #7
#  - the parts of the MoveIt repository the course stack does not use, which are
#    also the ones that do not build on current Arch (PATCHES.md #12)
#  - packages in these repositories that Humble never released (examples and
#    unfinished work), so Ubuntu users never had them either
#  - the parts of joystick_drivers and diagnostics that teleop doesn't use:
#    spacenav and wiimote need libspnav and cwiid; joy_linux needs only
#    diagnostic_updater
_ignore=(
    rosidl_typesupport_introspection_tests
    moveit moveit_ros moveit_runtime moveit_plugins
    moveit_ros_perception moveit_ros_benchmarks moveit_ros_control_interface
    moveit_py moveit_hybrid_planning moveit_chomp_optimizer_adapter
    pilz_industrial_motion_planner_testutils
    moveit_planners_trajopt moveit_setup_simulation joint_limits_interface
    generate_parameter_library_example generate_parameter_library_example_external
    generate_parameter_module_example cmake_generate_parameter_module_example
    spacenav wiimote wiimote_msgs
    diagnostics diagnostic_aggregator diagnostic_common_diagnostics
    diagnostic_remote_logging self_test
)

prepare() {
    # Check locale according to
    # https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html#set-locale
    if ! locale | grep LANG | grep 'UTF-8\|utf8' > /dev/null; then
        echo 'Your locale must support UTF-8. See ' \
             'https://wiki.archlinux.org/index.php/locale and ' \
             'https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html#set-locale'
        exit 1
    fi

    touch "$srcdir/eigen-${_eigen_ver}/COLCON_IGNORE" "$srcdir/assimp-${_assimp_ver}/COLCON_IGNORE" \
          "$srcdir/opencv-${_opencv_ver}/COLCON_IGNORE" "$srcdir/opencv_contrib-${_opencv_ver}/COLCON_IGNORE"

    # Clone the repos
    mkdir -p "$srcdir/ros2/src"
    vcs import "$srcdir/ros2/src" < "$srcdir/ros2/ros2.repos"
    vcs import --shallow "$srcdir/ros2/src" < "$srcdir/extra.repos"

    cd "$srcdir/ros2/src/eProsima/Fast-DDS"
    git submodule update --init thirdparty/asio

    # pybind11_vendor: Use jazzy branch to make compatible with Python 3.11 and later.
    git -C "$srcdir/ros2/src/ros2/pybind11_vendor" checkout 3.1.3

    # (PATCHES.md #21) python_qt_binding builds the Python bindings of qt_gui_cpp,
    # which C++ rqt plugins like rqt_image_view need, with SIP 4, which Arch no
    # longer has. The patch makes it use sip-build (SIP 6), as upstream does now.
    # Applied once, so a resumed build doesn't see a changed file and reconfigure.
    local pqb=$srcdir/ros2/src/ros-visualization/python_qt_binding
    if ! grep -q sipbuild "$pqb/cmake/sip_helper.cmake"; then
        patch -d "$pqb" -Np1 < "$srcdir/python_qt_binding-sip6.patch"
    fi

    # (PATCHES.md #23) camera_calibration's SAVE button calls ndarray.tostring(),
    # which NumPy 2.3 removed; tobytes() returns the same bytes. Edited once, as above.
    local cal=$srcdir/ros2/src/extra/image_pipeline/camera_calibration/src/camera_calibration/calibrator.py
    if grep -q '\.tostring()' "$cal"; then
        sed -i 's/\.tostring()/.tobytes()/g' "$cal"
    fi

    # octomap (PATCHES.md #9): its top-level CMakeLists.txt builds the whole
    # repository as one project, which hides the octomap package from colcon.
    # Only octomap itself is needed; octovis needs QGLViewer, which Arch lacks.
    local octo=$srcdir/ros2/src/extra/octomap
    rm -f "$octo/CMakeLists.txt"
    touch "$octo/octovis/COLCON_IGNORE" "$octo/dynamicEDT3D/COLCON_IGNORE"
    # (PATCHES.md #10) -Werror turns GCC 16's new C++20 warnings into errors.
    # Only edit once, so a resumed build doesn't see a changed file and reconfigure.
    local cs=$octo/octomap/CMakeModules/CompilerSettings.cmake
    if grep -q ' -Werror' "$cs"; then
        sed -i 's/ -Werror//' "$cs"
    fi

    # (PATCHES.md #15) A few packages include Eigen as <eigen3/Eigen/...>. The
    # compiler finds that path in /usr/include, which is Arch's Eigen 5, while
    # their other Eigen includes find Eigen 3.4.0, and the mix doesn't compile.
    # Drop the eigen3/ prefix so every include finds Eigen 3.4.0. Files already
    # changed no longer match, so a resumed build doesn't recompile them.
    local f
    while IFS= read -r -d '' f; do
        sed -i -E 's@(#[[:space:]]*include[[:space:]]*[<"])eigen3/@\1@' "$f"
        printf 'Eigen include fixed: %s\n' "${f#"$srcdir"/ros2/src/}"
    done < <(grep -rlIZE --exclude-dir=.git \
                 '#[[:space:]]*include[[:space:]]*[<"]eigen3/' "$srcdir/ros2/src" || true)

    _boost_subset_prepare
}

# (PATCHES.md #17) Unpack the Boost 1.86 subset, then prove it is enough: code
# using Asio the way mitsubishi_robot_hardware does must compile against it
# without a single header coming from the system Boost in /usr/include.
_boost_subset_prepare() {
    local b=$srcdir/$_boost_stage members=() m std deps
    rm -rf "$b"
    mkdir -p "$b/include"
    for m in "${_boost_subset[@]}"; do
        members+=("$_boost_dir/boost/$m")
    done
    bsdtar -xf "$srcdir/$_boost_dir.tar.bz2" -C "$b/include" --strip-components 1 \
        "${members[@]}" "$_boost_dir/LICENSE_1_0.txt"
    mv "$b/include/LICENSE_1_0.txt" "$b/"

    cat > "$b/asio_test.cpp" <<'EOF'
#include <boost/asio.hpp>
#include <cstring>
#include <memory>
#include <string>
void asio_test()
{
  auto io = std::make_unique<boost::asio::io_service>();
  boost::asio::ip::tcp::socket tcp_socket(*io);
  boost::asio::ip::udp::socket udp_socket(*io);
  boost::asio::ip::tcp::resolver tcp_resolver(*io);
  boost::asio::ip::tcp::resolver::query tcp_query(boost::asio::ip::tcp::v4(), "localhost", "10001");
  boost::asio::connect(tcp_socket, tcp_resolver.resolve(tcp_query));
  boost::asio::ip::udp::resolver udp_resolver(*io);
  boost::asio::ip::udp::resolver::query udp_query(boost::asio::ip::udp::v4(), "localhost", "10000");
  auto endpoints = udp_resolver.resolve(udp_query);
  udp_socket.open(boost::asio::ip::udp::v4());
  udp_socket.bind(boost::asio::ip::udp::endpoint(boost::asio::ip::udp::v4(), 0));
  udp_socket.connect(*endpoints.begin());
  char buf[8] = "x\r";
  boost::asio::write(tcp_socket, boost::asio::buffer(buf, std::strlen(buf)));
  boost::asio::streambuf reply;
  boost::asio::read_until(tcp_socket, reply, '\r');
  udp_socket.send(boost::asio::buffer(buf, sizeof(buf)));
  udp_socket.receive(boost::asio::buffer(buf, sizeof(buf)));
}
EOF
    for std in c++17 gnu++20 c++23; do
        g++ -std=$std -fsyntax-only -isystem "$b/include" "$b/asio_test.cpp"
        deps=$(g++ -std=$std -M -isystem "$b/include" "$b/asio_test.cpp")
        if [[ $deps == */usr/include/boost/* ]]; then
            printf 'The Boost subset is missing headers (-std=%s); these came from /usr/include/boost:\n' "$std" >&2
            grep -o '/usr/include/boost/[^ ]*' <<< "$deps" >&2
            return 1
        fi
    done
    printf 'Boost %s subset: Asio test compiles with C++17, GNU C++20 and C++23\n' "$_boost_ver"
}

build() {
    _clean_ros_env

    # Parallelism sized to RAM (PATCHES.md #14): one package at a time, and about
    # one compiler job per 2 GB, since MoveIt's larger files need 1-2 GB each.
    local mem_gb jobs
    mem_gb=$(( $(grep -Po 'MemTotal:\s+\K\d+' /proc/meminfo) / 1048576 ))
    jobs=$(( mem_gb / 2 ))
    (( jobs > $(nproc) )) && jobs=$(nproc)
    (( jobs < 1 )) && jobs=1
    export MAKEFLAGS="-j$jobs"
    export COLCON_EXTRA_ARGS="${COLCON_EXTRA_ARGS:-} --executor sequential"
    printf "\nBuilding one package at a time with %s compiler jobs (%s GB of RAM).\n\n" "$jobs" "$mem_gb"

    ## For people with the old version of makepkg.conf
    unset CPPFLAGS
    ## For people with the new version of makepkg.conf
    CFLAGS=$(sed "s/-Wp,-D_FORTIFY_SOURCE=[23]\s//g" <(echo $CFLAGS))
    CXXFLAGS=$(sed "s/-Wp,-D_FORTIFY_SOURCE=[23]\s//g" <(echo $CXXFLAGS))
    ## Fix missing cstdint headers in many packages
    CXXFLAGS+=" --include=cstdint"
    ## Eigen's assert messages compile its header paths into the libraries. Record
    ## them as their final location, not the staging folder used below.
    CFLAGS+=" -ffile-prefix-map=$srcdir/$_eigen_stage=$_ros_root"
    CXXFLAGS+=" -ffile-prefix-map=$srcdir/$_eigen_stage=$_ros_root"

    export CMAKE_POLICY_VERSION_MINIMUM=3.5

    # Eigen 3.4.0: headers and CMake config only (it is header-only, nothing compiles).
    # Putting it first on CMAKE_PREFIX_PATH makes every find_package(Eigen3) in the
    # ROS build pick it over the system Eigen 5 in /usr.
    cmake -B "eigen-${_eigen_ver}/build" -S "eigen-${_eigen_ver}" -Wno-dev \
        -DCMAKE_INSTALL_PREFIX="$srcdir/$_eigen_stage" \
        -DBUILD_TESTING=OFF \
        -DEIGEN_BUILD_DOC=OFF \
        -DEIGEN_BUILD_PKGCONFIG=OFF
    cmake --install "eigen-${_eigen_ver}/build"

    # assimp 5.2.2 (PATCHES.md #18) with the options Ubuntu builds it with: a shared
    # library using the system zlib, no tools, tests, samples or docs. assimp
    # compiles itself with -Werror, and GCC 16 warns about its 2022 code, so -w
    # turns warnings off, as rviz_assimp_vendor does when it builds assimp itself.
    # ASSIMP_BUILD_MINIZIP: use assimp's own copy of minizip. Otherwise assimp uses
    # Arch's minizip whenever it is installed, and fails with "unzip.h: No such
    # file or directory": Arch's minizip.pc doesn't name /usr/include/minizip.
    # ASSIMP_IGNORE_GIT_HASH: otherwise assimp records the commit of this
    # repository (the nearest .git folder) as its own revision.
    cmake -B "assimp-${_assimp_ver}/build" -S "assimp-${_assimp_ver}" -Wno-dev \
        -DCMAKE_BUILD_TYPE=None \
        -DCMAKE_INSTALL_PREFIX="$srcdir/$_assimp_stage" \
        -DCMAKE_C_FLAGS="$CFLAGS -w" \
        -DCMAKE_CXX_FLAGS="$CXXFLAGS -w" \
        -DASSIMP_BUILD_ZLIB=OFF \
        -DASSIMP_BUILD_ASSIMP_TOOLS=OFF \
        -DASSIMP_BUILD_TESTS=OFF \
        -DASSIMP_BUILD_SAMPLES=OFF \
        -DASSIMP_BUILD_DOCS=OFF \
        -DASSIMP_BUILD_MINIZIP=ON \
        -DASSIMP_IGNORE_GIT_HASH=ON
    cmake --build "assimp-${_assimp_ver}/build"
    cmake --install "assimp-${_assimp_ver}/build"

    # Both staging folders come first on CMAKE_PREFIX_PATH, so every find_package(Eigen3)
    # and find_package(assimp) in the ROS build finds them before Arch's versions in /usr.
    export CMAKE_PREFIX_PATH="$srcdir/$_eigen_stage:$srcdir/$_assimp_stage"
    # geometric_shapes links assimp privately, so when MoveIt links a program
    # against it, the linker has to find libassimp.so.5 by itself, and it looks in
    # LD_LIBRARY_PATH. After installing, ROS's setup puts /opt/ros/humble/lib there.
    export LD_LIBRARY_PATH="$srcdir/$_assimp_stage/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"

    # FFmpeg 4.4 (PATCHES.md #20), the series Ubuntu 22.04 ships, for OpenCV's video
    # input and for usb_cam, which doesn't compile against Arch's current FFmpeg.
    # Arch's ffmpeg4.4 package keeps its headers and pkg-config files apart, so
    # pointing pkg-config there changes only where libav*/libsw* are found.
    export PKG_CONFIG_PATH=/usr/lib/ffmpeg4.4/pkgconfig

    # OpenCV 4.5.4 (PATCHES.md #19) with Ubuntu's options where they matter here:
    # GTK 3 windows, FFmpeg, Eigen (the 3.4.0 above, which is why it is built after
    # Eigen), the system image libraries, OpenCL, no run paths, and cv2 as one
    # module file. dnn reads model files with OpenCV's own copy of protobuf (3.5.1),
    # because Arch's protobuf is too new for its 2021 generated code. Every other
    # optional library is switched off by name, so the result doesn't depend on
    # what else is installed. NumPy 2 has no numpy.distutils, which OpenCV 4.5.4
    # uses to find NumPy's headers, so it gets their folder directly. OpenCV writes
    # its compiler flags into its build information (cv::getBuildInformation()),
    # so it gets them without the Eigen path map above, which names the staging
    # folder and which it doesn't need: its release build compiles Eigen's
    # assertions out.
    local ocv=opencv-${_opencv_ver}
    cmake -B "$ocv/build" -S "$ocv" -Wno-dev \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_C_FLAGS="${CFLAGS% -ffile-prefix-map=*}" \
        -DCMAKE_CXX_FLAGS="${CXXFLAGS% -ffile-prefix-map=*}" \
        -DCMAKE_INSTALL_PREFIX="$_ros_root" \
        -DCMAKE_SKIP_RPATH=ON \
        -DOPENCV_EXTRA_MODULES_PATH="$srcdir/opencv_contrib-${_opencv_ver}/modules" \
        -DBUILD_LIST="$(IFS=,; printf %s "${_opencv_modules[*]}")" \
        -DPYTHON3_EXECUTABLE=/usr/bin/python3 \
        -DPYTHON3_NUMPY_INCLUDE_DIRS="$(python3 -c 'import numpy; print(numpy.get_include())')" \
        -DOPENCV_SKIP_PYTHON_LOADER=ON \
        -DOPENCV_GENERATE_PKGCONFIG=ON \
        -DOPENCV_GENERATE_SETUPVARS=OFF \
        -DENABLE_PRECOMPILED_HEADERS=OFF \
        -DBUILD_TESTS=OFF -DBUILD_PERF_TESTS=OFF -DBUILD_EXAMPLES=OFF -DBUILD_DOCS=OFF \
        -DBUILD_JAVA=OFF -DBUILD_opencv_apps=OFF \
        -DWITH_GTK=ON -DWITH_GTK_2_X=OFF -DWITH_QT=OFF -DWITH_OPENGL=OFF \
        -DWITH_FFMPEG=ON -DWITH_V4L=ON -DWITH_EIGEN=ON -DWITH_OPENCL=ON \
        -DWITH_JPEG=ON -DWITH_PNG=ON -DWITH_TIFF=ON -DWITH_WEBP=ON -DWITH_OPENJPEG=ON \
        -DWITH_JASPER=OFF -DWITH_OPENEXR=OFF -DWITH_GDAL=OFF -DWITH_GDCM=OFF \
        -DWITH_GSTREAMER=OFF -DWITH_GPHOTO2=OFF -DWITH_1394=OFF -DWITH_VA=OFF -DWITH_VA_INTEL=OFF \
        -DWITH_CUDA=OFF -DWITH_LAPACK=OFF -DWITH_TBB=OFF -DWITH_VTK=OFF \
        -DWITH_PROTOBUF=ON -DBUILD_PROTOBUF=ON \
        -DWITH_IPP=OFF -DWITH_ITT=OFF -DWITH_ADE=OFF -DWITH_QUIRC=OFF
    cmake --build "$ocv/build"
    DESTDIR="$srcdir/$_opencv_stage" cmake --install "$ocv/build"

    # OpenCV joins the staging folders, so cv_bridge, image_geometry and the camera
    # packages find 4.5.4 before Arch's OpenCV 5. Its libraries link each other
    # privately, like assimp in geometric_shapes, hence LD_LIBRARY_PATH too. Its
    # assertions compile header paths into the packages that use it; record them
    # as their final location, as for Eigen above.
    export CMAKE_PREFIX_PATH="$CMAKE_PREFIX_PATH:$srcdir/$_opencv_stage$_ros_root"
    export LD_LIBRARY_PATH="$srcdir/$_opencv_stage$_ros_root/lib:$LD_LIBRARY_PATH"
    CFLAGS+=" -ffile-prefix-map=$srcdir/$_opencv_stage$_ros_root=$_ros_root"
    CXXFLAGS+=" -ffile-prefix-map=$srcdir/$_opencv_stage$_ros_root=$_ros_root"

    # OpenSSL 3 (PATCHES.md #22), the series Ubuntu 22.04 ships and the one earlier
    # versions of this package were built with. Fast-DDS doesn't compile against
    # Arch's OpenSSL 4; Arch keeps OpenSSL 3 in its openssl-3 package. Every package
    # that looks for OpenSSL with CMake's FindOpenSSL gets it, and in a kept build
    # tree these settings replace the OpenSSL 4 paths CMake cached.
    local openssl3=(" -DOPENSSL_INCLUDE_DIR=/usr/include/openssl-3"
                    " -DOPENSSL_SSL_LIBRARY=/usr/lib/openssl-3/libssl.so"
                    " -DOPENSSL_CRYPTO_LIBRARY=/usr/lib/openssl-3/libcrypto.so")

    # (PATCHES.md #20) usb_cam asks pkg-config for FFmpeg but doesn't use the folders
    # it reports, so it would compile against the current FFmpeg in /usr/include.
    # This file, which CMake reads right after usb_cam's project() call (as in
    # #17), puts FFmpeg 4.4's folders first. It also silences a warning GCC 16 added
    # (non-C-compatible typedef names), which usb_cam's -Werror makes an error.
    cat > "$srcdir/usb_cam-settings.cmake" <<'EOF'
include_directories(BEFORE SYSTEM /usr/include/ffmpeg4.4)
link_directories(BEFORE /usr/lib/ffmpeg4.4)
add_compile_options(-Wno-non-c-typedef-for-linkage)
EOF

    # Build
    ## To resolve the io_service removal in Asio 1.33.0, build FastRTPS against third-party Asio.
    colcon build --merge-install ${COLCON_EXTRA_ARGS} --packages-up-to fastrtps --cmake-args " -DTHIRDPARTY_Asio=FORCE" " -DBUILD_TESTING=OFF" " -Wno-dev" "${openssl3[@]}"
    ## Libraries Ubuntu ships as system packages, built first and in this order with
    ## the options Ubuntu uses (PATCHES.md #11). The main build below skips them so
    ## its common options never reconfigure them.
    ## Every CMake flag is its own argument; colcon passes a quoted string with
    ## several flags to CMake as one argument (PATCHES.md #13).
    colcon build --merge-install --packages-select libccd \
        --cmake-args " -DBUILD_TESTING=OFF" " -DENABLE_DOUBLE_PRECISION=ON" " -Wno-dev"
    colcon build --merge-install --packages-select octomap \
        --cmake-args " -DBUILD_TESTING=OFF" " -DCMAKE_CXX_STANDARD=17" " -Wno-dev"
    colcon build --merge-install --packages-select fcl \
        --cmake-args " -DBUILD_TESTING=OFF" " -DFCL_WITH_OCTOMAP=ON" " -Wno-dev"
    colcon build --merge-install --packages-select ompl \
        --cmake-args " -DBUILD_TESTING=OFF" " -DOMPL_BUILD_TESTS=OFF" " -DOMPL_BUILD_DEMOS=OFF" \
                     " -DOMPL_BUILD_PYBINDINGS=OFF" " -DOMPL_BUILD_PYTESTS=OFF" " -DOMPL_REGISTRATION=OFF" " -Wno-dev"
    ## Build all packages.
    colcon build --merge-install ${COLCON_EXTRA_ARGS} --cmake-args " -DBUILD_TESTING=OFF" " -Wno-dev" "${openssl3[@]}" \
        " -DCMAKE_PROJECT_usb_cam_INCLUDE=$srcdir/usb_cam-settings.cmake" \
        --packages-skip libccd octomap fcl ompl --packages-ignore "${_ignore[@]}"
}

package() {
    local root=$pkgdir$_ros_root stage=$srcdir/$_eigen_stage astage=$srcdir/$_assimp_stage f
    local ostage=$srcdir/$_opencv_stage$_ros_root
    mkdir -p "$root"
    cp -r "$srcdir"/install/* "$root"/
    cp -a "$stage"/. "$astage"/. "$ostage"/. "$root"/
    mkdir -p "$pkgdir$_boost_root"
    cp -a "$srcdir/$_boost_stage/include" "$pkgdir$_boost_root/"
    _course_settings_install

    # Installed text files can contain four build-time paths: the Eigen, assimp and
    # OpenCV staging folders (packages that record where they found Eigen or
    # OpenCV in their CMake or pkg-config files, and assimp's own pkg-config file)
    # and colcon's install folder (the plain-sh setup scripts). Point them all at
    # /opt/ros/humble.
    while IFS= read -r -d '' f; do
        sed -i -e "s|${stage//./\\.}|${_ros_root}|g" \
               -e "s|${astage//./\\.}|${_ros_root}|g" \
               -e "s|${ostage//./\\.}|${_ros_root}|g" \
               -e "s|${srcdir//./\\.}/install|${_ros_root}|g" "$f"
        echo "  build path updated: ${f#"$pkgdir"}"
    done < <(grep -rlIZF -e "$stage" -e "$astage" -e "$ostage" -e "$srcdir/install" "$pkgdir")
    # Binaries can't be edited safely. The -ffile-prefix-map flag in build() should
    # leave none; anything listed here is at most a wrong path in an error message.
    if grep -rlF -e "$stage" -e "$astage" -e "$ostage" "$pkgdir"; then
        printf 'WARNING: the binary files above still mention a staging folder.\n' >&2
    fi

    # Anything that found the system Eigen 5 instead would hand both Eigens to your workspaces.
    if grep -rlIF -- /usr/include/eigen3 "$pkgdir"; then
        printf 'WARNING: the files above mention the system Eigen in /usr/include/eigen3.\n' >&2
    fi
    # Likewise for Arch's assimp: RViz and MoveIt would load meshes with it.
    if grep -rlF -e /usr/include/assimp -e /usr/lib/cmake/assimp -e libassimp.so.6 "$pkgdir"; then
        printf 'WARNING: the files above use the system assimp instead of assimp %s.\n' "$_assimp_ver" >&2
    fi
    # And for Arch's OpenCV 5, which would give your workspaces two OpenCVs.
    if grep -rlF -e /usr/include/opencv5 -e /usr/lib/cmake/opencv5 -e libopencv_core.so.500 "$pkgdir"; then
        printf 'WARNING: the files above use the system OpenCV instead of OpenCV %s.\n' "$_opencv_ver" >&2
    fi

    # License texts (BSD and similar licenses must ship them): every license file a
    # repository ships at its top level or one folder down, named after its path,
    # e.g. ros2_rclcpp_LICENSE or extra_octomap_octomap_LICENSE.txt. Plus Eigen's.
    local lic rel licdir=$pkgdir/usr/share/licenses/$pkgname
    while IFS= read -r -d '' lic; do
        rel=${lic#"$srcdir/ros2/src/"}
        install -Dm644 "$lic" "$licdir/${rel//\//_}"
    done < <(find "$srcdir"/ros2/src/*/* -maxdepth 2 -type f \
                  \( -iname 'licen[cs]e*' -o -iname '*-licen[cs]e*' -o -iname 'copying*' \) -print0)
    for lic in "$srcdir/eigen-${_eigen_ver}"/COPYING.*; do
        install -Dm644 "$lic" "$licdir/eigen-${lic##*/}"
    done
    # assimp, and the bundled libraries compiled into it that ship a license file
    # (zlib, draco and gtest are not built).
    local adir=$srcdir/assimp-${_assimp_ver}
    install -Dm644 "$adir/LICENSE" "$licdir/assimp-LICENSE"
    for lic in "$adir"/contrib/{clipper/License.txt,openddlparser/LICENSE,poly2tri/LICENSE,rapidjson/license.txt,zip/UNLICENSE}; do
        rel=${lic#"$adir/"}
        install -Dm644 "$lic" "$licdir/assimp-${rel//\//_}"
    done
    install -Dm644 "$srcdir/$_boost_stage/LICENSE_1_0.txt" "$licdir/boost-LICENSE_1_0.txt"
    # OpenCV and opencv_contrib, and the code from OpenCV's 3rdparty folder compiled
    # into it, whose license texts OpenCV installs in share/licenses/opencv4.
    install -Dm644 "$srcdir/opencv-${_opencv_ver}/LICENSE" "$licdir/opencv-LICENSE"
    install -Dm644 "$srcdir/opencv_contrib-${_opencv_ver}/LICENSE" "$licdir/opencv_contrib-LICENSE"
    for lic in "$root"/share/licenses/opencv4/*; do
        install -Dm644 "$lic" "$licdir/opencv-${lic##*/}"
    done
}

# (PATCHES.md #17) Settings some course code needs on Arch, applied with no
# colcon options and no files in your home folder. Sourcing the setup scripts
# sets CMAKE_TOOLCHAIN_FILE (unless it is already set) to a file that sets no
# compiler or platform: it only names the projects that need extra settings.
# CMake reads a project's settings file right after that project's project()
# call; every other project configures exactly as it would without it.
_course_settings_install() {
    local share=$pkgdir$_ros_root/share/ros2_humble_arch
    mkdir -p "$share/cmake/projects" "$pkgdir$_ros_root/share/colcon-core/packages"

    cat > "$share/cmake/toolchain.cmake" <<'EOF'
# ros2-humble-arch (PATCHES.md #17). Sourcing /opt/ros/humble/setup.* sets
# CMAKE_TOOLCHAIN_FILE to this file unless it is already set. It sets no
# compiler or platform; it only names projects that need extra settings, which
# CMake reads right after that project's project() call. Every other project
# configures exactly as without it.
set(CMAKE_PROJECT_mitsubishi_robot_hardware_INCLUDE
    "${CMAKE_CURRENT_LIST_DIR}/projects/mitsubishi_robot_hardware.cmake")
EOF

    cat > "$share/cmake/projects/mitsubishi_robot_hardware.cmake" <<EOF
# ros2-humble-arch (PATCHES.md #17). The Mitsubishi driver uses Boost.Asio's
# io_service and resolver::query, which Boost 1.87 removed. Build it against
# the Boost 1.86 headers in $_boost_root, as it builds against
# Boost 1.74 on Ubuntu 22.04, instead of Arch's newer Boost. Clearing the two
# cached paths makes CMake look again on every configure instead of reusing a
# location it saved before.
message(STATUS "ros2-humble-arch: mitsubishi_robot_hardware uses the Boost 1.86 headers in $_boost_root")
set(Boost_NO_BOOST_CMAKE ON)
set(Boost_NO_SYSTEM_PATHS ON)
set(BOOST_INCLUDEDIR $_boost_root/include)
unset(Boost_INCLUDE_DIR CACHE)
unset(Boost_DIR CACHE)
EOF

    # The setup scripts apply share/<package>/package.dsv for every name listed in
    # share/colcon-core/packages; this entry has no dependencies and no ament index
    # entry, so `ros2 pkg list` doesn't show it.
    printf 'set-if-unset;CMAKE_TOOLCHAIN_FILE;share/ros2_humble_arch/cmake/toolchain.cmake\n' \
        > "$share/package.dsv"
    : > "$pkgdir$_ros_root/share/colcon-core/packages/ros2_humble_arch"
    chmod 644 "$share/cmake/toolchain.cmake" "$share/cmake/projects/mitsubishi_robot_hardware.cmake" \
              "$share/package.dsv" "$pkgdir$_ros_root/share/colcon-core/packages/ros2_humble_arch"
}

# A shell with ROS sourced (as ~/.zshrc usually does) lets CMake find the installed
# /opt/ros/humble, or a sourced workspace, while the new one builds. Vendor packages
# then skip libraries they think already exist, and the new package can ship
# without them. Start from a shell with no ROS in it.
_clean_ros_env() {
    # Every sourced ROS install or workspace is listed in these two variables;
    # drop their bin/ folders from PATH, along with anything under /opt/ros.
    local sourced=":${AMENT_PREFIX_PATH:-}:${COLCON_PREFIX_PATH:-}:" dir dirs keep=()
    IFS=: read -ra dirs <<< "$PATH"
    for dir in "${dirs[@]}"; do
        [[ $dir == /opt/ros/* ]] && continue
        [[ $dir == ?*/bin && $sourced == *":${dir%/bin}:"* ]] && continue
        keep+=("$dir")
    done
    PATH=$(IFS=:; printf '%s' "${keep[*]}")
    unset AMENT_PREFIX_PATH AMENT_CURRENT_PREFIX COLCON_PREFIX_PATH CMAKE_PREFIX_PATH \
          CMAKE_TOOLCHAIN_FILE PYTHONPATH LD_LIBRARY_PATH PKG_CONFIG_PATH RMW_IMPLEMENTATION \
          ROS_DISTRO ROS_VERSION ROS_PYTHON_VERSION ROS_LOCALHOST_ONLY ROS_DOMAIN_ID
}
