cmake_minimum_required(VERSION 3.20)

project(HelloTriangle LANGUAGES CXX)

add_executable(HelloTriangle
    DrawTriangle.cpp
)
setup_output_directories(HelloTriangle)

target_link_libraries(HelloTriangle PRIVATE glad)
target_link_libraries(HelloTriangle PRIVATE glfw)
target_link_libraries(HelloTriangle PRIVATE OpenGL::GL)