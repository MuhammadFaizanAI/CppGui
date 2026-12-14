cmake_minimum_required(VERSION 3.21)

project(CppGui
    VERSION 0.1.0
    LANGUAGES CXX
)

add_library(CppGui
    src/CppGui.cpp
)

target_include_directories(CppGui
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_compile_features(CppGui PUBLIC cxx_std_17)

add_library(CppGui::CppGui ALIAS CppGui)
