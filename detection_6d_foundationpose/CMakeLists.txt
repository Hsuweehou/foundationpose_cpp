cmake_minimum_required(VERSION 3.8)
project(detection_6d_foundationpose)

add_compile_options(-std=c++17)
add_compile_options(-O3)
set(CMAKE_CXX_STANDARD 17)

# 防止 Windows 头文件定义 min/max 宏，避免与 std::min/std::max 冲突
if(MSVC)
    add_definitions(-DNOMINMAX)
endif()

set(CMAKE_THREAD_LIBS_INIT "-lpthread")
set(CMAKE_HAVE_THREADS_LIBRARY 1)
set(CMAKE_USE_WIN32_THREADS_INIT 0)
set(CMAKE_USE_PTHREADS_INIT 1)
set(THREADS_PREFER_PTHREAD_FLAG ON)

# ##########################################################
# # Setting path for 3rd party libraries
# ##########################################################
set(THIRD_PARTY_LIBRARY_DIR ${CMAKE_SOURCE_DIR}/../../../../3rdParty CACHE PATH "The path of third party libraries.")  # set to the relative path to current CmakeLists.txt
if (NOT DEFINED CMAKE_BUILD_TYPE)
    message("CMAKE_BUILD_TYPE is not defined! Set it as Debug by default.")
    set(CMAKE_BUILD_TYPE "Debug" CACHE STRING "The build type (Important for gRPC) for project.")
    # message("CMAKE_BUILD_TYPE is not defined! Set it as Release by default.")
    # set(CMAKE_BUILD_TYPE "Release" CACHE STRING "The build type (Important for gRPC) for project.")
endif()

# packages dep

# #OpenCV
set(OpenCV_DIR ${THIRD_PARTY_LIBRARY_DIR}/OpenCV/opencv4/build/x64/vc15/lib)
message(STATUS "OpenCV_DIR = ${OpenCV_DIR}")
find_package(OpenCV 4.5.1 REQUIRED)
if(OpenCV_FOUND)
    message ("opencv found")
else()
    message (FATAL_ERROR "Cannot find opencv")
endif()

option(USE_OPENCV "Build with OpenCV support" ON)

# #gflags
set(gflags_DIR ${THIRD_PARTY_LIBRARY_DIR}/gflags/lib/cmake/gflags)
#message(STATUS "gflags_DIR = ${gflags_DIR}")
find_package(gflags REQUIRED)
if(gflags_FOUND)
    message ("gflags found")
else()
    message (FATAL_ERROR "Cannot find gflags")
endif()

# #glog
set(glog_DIR ${THIRD_PARTY_LIBRARY_DIR}/glog/lib/cmake/glog)
#message(STATUS "glog_DIR = ${glog_DIR}")
find_package(glog REQUIRED)
if(glog_FOUND)
    message ("glog found")
else()
    message (FATAL_ERROR "Cannot find glog")
endif()

# Eigen3
set(Eigen3_DIR ${THIRD_PARTY_LIBRARY_DIR}/Eigen/share/eigen3/cmake)
message(STATUS "Eigen3_DIR = "${Eigen3_DIR})
find_package(Eigen3 REQUIRED PATHS ${Eigen3_DIR})
if(Eigen3_FOUND)
	message("eigen3 found!")
else()
	message(FATAL_ERROR "Can not find eigen3!")
endif()


# 直接查找和链接 assimp 库（不使用 CMake 包配置）
set(ASSIMP_BASE_DIR ${THIRD_PARTY_LIBRARY_DIR}/assimp-5.2.5-vs2022)
message(STATUS "ASSIMP_BASE_DIR = ${ASSIMP_BASE_DIR}")

# 查找 assimp 头文件目录
find_path(ASSIMP_INCLUDE_DIR
    NAMES assimp/Importer.hpp assimp/scene.h
    PATHS ${ASSIMP_BASE_DIR}
    PATH_SUFFIXES include
    NO_DEFAULT_PATH
)

if(NOT ASSIMP_INCLUDE_DIR)
    message(FATAL_ERROR "Cannot find assimp include directory. Please check: ${ASSIMP_BASE_DIR}/include")
endif()
message(STATUS "ASSIMP_INCLUDE_DIR = ${ASSIMP_INCLUDE_DIR}")

# 查找 assimp 库文件（根据构建类型选择 Debug 或 Release）
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    set(ASSIMP_LIB_DIR ${ASSIMP_BASE_DIR}/lib/x64/Debug)
    set(ASSIMP_LIB_NAME assimp-vc143-mtd)
else()
    set(ASSIMP_LIB_DIR ${ASSIMP_BASE_DIR}/lib/x64/Release)
    set(ASSIMP_LIB_NAME assimp-vc143-mt)
endif()

# 尝试多个可能的库文件名
set(ASSIMP_LIB_NAMES
    ${ASSIMP_LIB_NAME}
    assimp-vc143-mtd
    assimp-vc143-mt
    assimpd
    assimp
    libassimp
)

find_library(ASSIMP_LIBRARY
    NAMES ${ASSIMP_LIB_NAMES}
    PATHS ${ASSIMP_BASE_DIR}/lib/x64/Debug ${ASSIMP_BASE_DIR}/lib/x64/Release ${ASSIMP_BASE_DIR}/lib/x64
    NO_DEFAULT_PATH
)

if(NOT ASSIMP_LIBRARY)
    message(FATAL_ERROR "Cannot find assimp library. Searched in: ${ASSIMP_BASE_DIR}/lib")
endif()
message(STATUS "ASSIMP_LIBRARY = ${ASSIMP_LIBRARY}")

# 查找 zlib 库（assimp 的依赖）
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    set(ZLIB_LIB_DIR ${ASSIMP_BASE_DIR}/lib/x64/Debug)
    set(ZLIB_LIB_NAME zlibstaticd)
else()
    set(ZLIB_LIB_DIR ${ASSIMP_BASE_DIR}/lib/x64/Release)
    set(ZLIB_LIB_NAME zlibstatic)
endif()

find_library(ZLIB_LIBRARY
    NAMES ${ZLIB_LIB_NAME} zlibstaticd zlibstatic zlibd zlib
    PATHS ${ZLIB_LIB_DIR} ${ASSIMP_BASE_DIR}/lib/x64
    NO_DEFAULT_PATH
)

if(ZLIB_LIBRARY)
    message(STATUS "ZLIB_LIBRARY = ${ZLIB_LIBRARY}")
else()
    message(WARNING "Cannot find zlib library, but continuing anyway")
endif()

# 创建 assimp 导入目标
add_library(assimp STATIC IMPORTED)
set_target_properties(assimp PROPERTIES
    IMPORTED_LOCATION "${ASSIMP_LIBRARY}"
    INTERFACE_INCLUDE_DIRECTORIES "${ASSIMP_INCLUDE_DIR}"
)

# 如果找到 zlib，也添加到 assimp 的依赖中
if(ZLIB_LIBRARY)
    add_library(zlib_static STATIC IMPORTED)
    set_target_properties(zlib_static PROPERTIES
        IMPORTED_LOCATION "${ZLIB_LIBRARY}"
    )
    set_target_properties(assimp PROPERTIES
        INTERFACE_LINK_LIBRARIES "zlib_static"
    )
endif()

message(STATUS "assimp configured successfully!")


# 查找 pplcv 和 pplcommon（openppl 的组件）
set(OPENPPL_BASE_DIR ${THIRD_PARTY_LIBRARY_DIR}/openppl)
set(OPENPPL_CMAKE_DIR ${OPENPPL_BASE_DIR}/lib/cmake/ppl)
message(STATUS "OPENPPL_CMAKE_DIR = ${OPENPPL_CMAKE_DIR}")

# 查找 pplcv
find_package(pplcv REQUIRED PATHS ${OPENPPL_CMAKE_DIR} NO_DEFAULT_PATH)
if(pplcv_FOUND)
    message(STATUS "pplcv found!")
    message(STATUS "PPLCV_INCLUDE_DIRS = ${PPLCV_INCLUDE_DIRS}")
    message(STATUS "PPLCV_LIBRARIES = ${PPLCV_LIBRARIES}")
else()
    message(FATAL_ERROR "Can not find pplcv!")
endif()

# 查找 pplcommon（pplcv 的依赖）
find_package(pplcommon REQUIRED PATHS ${OPENPPL_CMAKE_DIR} NO_DEFAULT_PATH)
if(pplcommon_FOUND)
    message(STATUS "pplcommon found!")
else()
    message(WARNING "pplcommon not found, but continuing...")
endif()


# cuda dep
find_package(CUDA REQUIRED)
find_package(CUDAToolkit REQUIRED)
# find_package(nvcv_types REQUIRED)
# find_package(cvcuda REQUIRED)
# set(CMAKE_CUDA_COMPILER /usr/local/cuda/bin/nvcc)
enable_language(CUDA)


set(source_file src/nvdiffrast/common/cudaraster/impl/Buffer.cpp
                src/nvdiffrast/common/cudaraster/impl/CudaRaster.cpp
                src/nvdiffrast/common/cudaraster/impl/RasterImpl.cpp
                src/nvdiffrast/common/cudaraster/impl/RasterImpl.cu
                src/nvdiffrast/common/common.cpp
                src/nvdiffrast/common/interpolate.cu
                src/nvdiffrast/common/rasterize.cu
                src/nvdiffrast/common/texture.cu
                src/foundationpose_render.cpp
                src/foundationpose_render.cu
                src/foundationpose_sampling.cpp
                src/foundationpose_sampling.cu
                src/foundationpose_utils.cu
                src/foundationpose_decoder.cu
                src/foundationpose.cpp
                src/mesh_loader/assimp_mesh_loader.cpp
)

include_directories(
  include
  ${OpenCV_INCLUDE_DIRS}
  ${CUDA_INCLUDE_DIRS}
  ${PPLCV_INCLUDE_DIRS}
)

add_library(${PROJECT_NAME} SHARED ${source_file})

# 确保 trt_core 在链接前被构建
if(TARGET trt_core)
    add_dependencies(${PROJECT_NAME} trt_core)
endif()

target_link_libraries(${PROJECT_NAME} PUBLIC
  Eigen3::Eigen
  ${OpenCV_LIBS}
  glog::glog
  deploy_core
  trt_core
  assimp
  # nvcv_types
  # cvcuda
  ${PPLCV_LIBRARIES}
)


target_include_directories(${PROJECT_NAME} PUBLIC ${PROJECT_SOURCE_DIR}/include)

set(TRT_DLLS 
  ${TRT_DIR}/lib/nvinfer_10.dll
  ${TRT_DIR}/lib/nvinfer_plugin_10.dll
)
add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
    ${TRT_DLLS}
    $<TARGET_FILE_DIR:${PROJECT_NAME}>)