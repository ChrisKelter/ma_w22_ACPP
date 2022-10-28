add_library(
    Bar
    "${CMAKE_CURRENT_SOURCE_DIR}/bar.hpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/bar.cpp"
)

target_include_directories(Bar PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")

