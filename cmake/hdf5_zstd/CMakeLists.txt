cmake_minimum_required(VERSION 3.21)
project(cfd_hdf5_zstd LANGUAGES C)

include(../HDF5Plugin.cmake)
find_package(zstd CONFIG REQUIRED)

add_library(h5zstd MODULE "../../repos/hdf5_plugins/ZSTD/src/H5Zzstd.c")
target_link_libraries(h5zstd PRIVATE zstd::libzstd_static)
install_hdf5_plugin(h5zstd)
