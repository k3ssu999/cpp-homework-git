add_executable(geometry_tests test_geometry.cpp)
target_link_libraries(geometry_tests PRIVATE geometry)

# The tests rely on assert(), so keep it enabled in Release builds too.
target_compile_options(geometry_tests PRIVATE
    $<IF:$<CXX_COMPILER_ID:MSVC>,/UNDEBUG,-UNDEBUG>)

add_test(NAME geometry_tests COMMAND geometry_tests)
