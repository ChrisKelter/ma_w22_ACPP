add_library(
    Foo
    "${CMAKE_CURRENT_SOURCE_DIR}/foo.hpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/foo.cpp"
)

target_include_directories(Foo PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")