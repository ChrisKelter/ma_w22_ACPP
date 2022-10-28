add_library(
    Baz
    "${CMAKE_CURRENT_SOURCE_DIR}/baz.hpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/baz.cpp"
)

target_include_directories(Baz PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(Baz PRIVATE Bar)