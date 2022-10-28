add_executable(MainApp app.cpp)
target_compile_features(MainApp PUBLIC cxx_std_17)

target_link_libraries(MainApp PRIVATE Bar)
target_link_libraries(MainApp PRIVATE Baz)
target_link_libraries(MainApp PRIVATE Foo)