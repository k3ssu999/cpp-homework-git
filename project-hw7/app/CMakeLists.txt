add_executable(geometry_demo main.cpp)
target_link_libraries(geometry_demo PRIVATE geometry)

# Put the executable in the root of the build directory.
set_target_properties(geometry_demo PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR})
