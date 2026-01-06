cmake_minimum_required(VERSION 3.18)
project(simple_tests)

add_compile_options(-std=c++17)
add_compile_options(-O3 -fPIC)
set(CMAKE_CXX_STANDARD 17)

# ##########################################################
# # Setting path for 3rd party libraries
# ##########################################################
set(THIRD_PARTY_LIBRARY_DIR ${CMAKE_SOURCE_DIR}/../3rdParty CACHE PATH "The path of third party libraries.")  # set to the relative path to current CmakeLists.txt
if (NOT DEFINED CMAKE_BUILD_TYPE)
    message("CMAKE_BUILD_TYPE is not defined! Set it as Debug by default.")
    set(CMAKE_BUILD_TYPE "Debug" CACHE STRING "The build type (Important for gRPC) for project.")
    # message("CMAKE_BUILD_TYPE is not defined! Set it as Release by default.")
    # set(CMAKE_BUILD_TYPE "Release" CACHE STRING "The build type (Important for gRPC) for project.")
endif()

# JSON
set(nlohmann_json_INCLUDE_DIRS ${THIRD_PARTY_LIBRARY_DIR}/nlohmann/include CACHE PATH "The path of nlohmann_json")
include_directories( ${nlohmann_json_INCLUDE_DIRS} )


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

# #GTest
set(GTest_DIR ${THIRD_PARTY_LIBRARY_DIR}/gtest/lib/cmake/GTest)
#message(STATUS "GTest_DIR = ${GTest_DIR}")
find_package(GTest REQUIRED)
if(GTest_FOUND)
    message ("GTest found")
else()
    message (FATAL_ERROR "Cannot find GTest")
endif()

set(source_file
  src/test_foundationpose.cpp
)

enable_testing()

include_directories(
  include
  ${OpenCV_INCLUDE_DIRS}
  ${CMAKE_SOURCE_DIR}/easy_deploy_tool/inference_core/trt_core/include
  ${CMAKE_SOURCE_DIR}/detection_6d_foundationpose/include
)

add_executable(${PROJECT_NAME} ${source_file})

target_link_libraries(${PROJECT_NAME} PUBLIC
  GTest::gtest_main
  glog::glog
  ${OpenCV_LIBS}
  deploy_core
  trt_core
  detection_6d_foundationpose
)



# 添加头文件包含路径
target_include_directories(${PROJECT_NAME} PUBLIC 
  ${PROJECT_SOURCE_DIR}/include
  ${CMAKE_SOURCE_DIR}/easy_deploy_tool/inference_core/trt_core/include
  ${CMAKE_SOURCE_DIR}/detection_6d_foundationpose/include
)
