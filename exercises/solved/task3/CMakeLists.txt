cmake_minimum_required(VERSION 3.12)

project(Task3 VERSION 1.0.0)
add_compile_options(-Wall -Wextra)
set(CMAKE_BUILD_TYPE "Release" CACHE STRING "" FORCE)


add_subdirectory(app)
add_subdirectory(libBar)
add_subdirectory(libBaz)
add_subdirectory(libFoo)