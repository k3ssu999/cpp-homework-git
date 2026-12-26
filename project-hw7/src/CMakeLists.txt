add_library(geometry geometry.cpp)

target_include_directories(geometry PUBLIC ${PROJECT_SOURCE_DIR}/include)
target_compile_features(geometry PUBLIC cxx_std_17)
