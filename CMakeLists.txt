cmake_minimum_required(VERSION 4.1)
project(program_L3)

set(CMAKE_CXX_STANDARD 20)

add_executable(program_L3 cmake-build-debug/main.cpp
        cmake-build-debug/array.h
        cmake-build-debug/array.cpp)
