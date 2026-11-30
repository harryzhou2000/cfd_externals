cmake_minimum_required(VERSION 3.21)
project(cfd_bitshuffle VERSION 0.5.2 LANGUAGES C)

include(../HDF5Plugin.cmake)
find_package(lz4 CONFIG REQUIRED)

set(source "${CMAKE_CURRENT_SOURCE_DIR}/../../repos/bitshuffle/src")
add_library(h5bshuf MODULE
    "${source}/bshuf_h5plugin.c"
    "${source}/bshuf_h5filter.c"
    "${source}/bitshuffle.c"
    "${source}/bitshuffle_core.c"
    "${source}/iochain.c")
target_compile_definitions(h5bshuf PRIVATE
    BSHUF_VERSION_MAJOR=${PROJECT_VERSION_MAJOR}
    BSHUF_VERSION_MINOR=${PROJECT_VERSION_MINOR}
    BSHUF_VERSION_POINT=${PROJECT_VERSION_PATCH})
target_link_libraries(h5bshuf PRIVATE LZ4::lz4_static)
install_hdf5_plugin(h5bshuf)
