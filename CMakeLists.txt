cmake_minimum_required(VERSION 3.20)
project(LearnOpenGL LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_definitions(-D_UNICODE)
add_definitions(-DUNICODE)

include(cmake/OutputDirectories.cmake)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()

if(WIN32)
    add_definitions(-DNOMINMAX -D_USE_MATH_DEFINES)
endif()

message(STATUS "Build type: ${CMAKE_BUILD_TYPE}")

find_package(OpenGL REQUIRED)

# Project
add_subdirectory(packages/glad)
setup_output_directories(glad)

set(BUILD_SHARED_LIBS ON)
add_subdirectory(packages/glfw)
setup_output_directories(glfw)

add_subdirectory(HelloTriangle)

