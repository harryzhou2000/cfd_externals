cmake_minimum_required(VERSION 3.21)
project(cfd_bitshuffle VERSION 0.5.2 LANGUAGES C)

find_package(MPI REQUIRED COMPONENTS C)
find_package(HDF5 CONFIG REQUIRED COMPONENTS C shared)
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
if(TARGET hdf5::hdf5-shared)
    set(hdf_target hdf5::hdf5-shared)
elseif(TARGET hdf5-shared)
    set(hdf_target hdf5-shared)
else()
    message(FATAL_ERROR "Bitshuffle requires the shared HDF5 target")
endif()
target_link_libraries(h5bshuf PRIVATE ${hdf_target} LZ4::lz4_static)
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    target_link_options(h5bshuf PRIVATE "LINKER:-z,defs")
endif()
if(UNIX)
    if(APPLE)
        set_target_properties(h5bshuf PROPERTIES INSTALL_RPATH "@loader_path/../..")
    else()
        set_target_properties(h5bshuf PROPERTIES INSTALL_RPATH "$ORIGIN/../..")
    endif()
endif()
install(TARGETS h5bshuf DESTINATION "${CFD_HDF_PLUGIN_DIR}")
