cmake_minimum_required(VERSION 3.18)

if(NOT DEFINED CMAKE_CUDA_ARCHITECTURES OR CMAKE_CUDA_ARCHITECTURES STREQUAL "")
  if(CMAKE_VERSION VERSION_GREATER_EQUAL "3.24")
    set(CMAKE_CUDA_ARCHITECTURES native)
  else()
    set(CMAKE_CUDA_ARCHITECTURES 75)
  endif()
endif()

project(nmesh_ray LANGUAGES CXX CUDA)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CUDA_STANDARD 17)
set(CMAKE_CUDA_STANDARD_REQUIRED ON)

# -D wins, then the environment variable, then a sibling checkout.
function(nt_resolve_root var marker sibling hint)
  if(NOT ${var} AND DEFINED ENV{${var}} AND NOT "$ENV{${var}}" STREQUAL "")
    set(${var} "$ENV{${var}}" PARENT_SCOPE)
    return()
  endif()
  if(NOT ${var} AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/${sibling}/${marker}")
    get_filename_component(found "${CMAKE_CURRENT_SOURCE_DIR}/${sibling}" ABSOLUTE)
    set(${var} "${found}" PARENT_SCOPE)
    return()
  endif()
  if(NOT ${var})
    message(FATAL_ERROR "${var} is not set. Pass -D${var}= or export ${var}. ${hint}")
  endif()
endfunction()

nt_resolve_root(NTV_ROOT "src/nvec3.h" "../ntv/ntv" "NTV_ROOT is the ntv repo that contains src/nvec3.h.")
nt_resolve_root(NMESH_ROOT "src/nmesh.h" "../nmesh" "NMESH_ROOT is the nmesh repo that contains src/nmesh.h.")

if(NOT IS_ABSOLUTE "${NTV_ROOT}")
  get_filename_component(NTV_ROOT "${NTV_ROOT}" ABSOLUTE)
endif()
if(NOT IS_ABSOLUTE "${NMESH_ROOT}")
  get_filename_component(NMESH_ROOT "${NMESH_ROOT}" ABSOLUTE)
endif()
if(NOT EXISTS "${NTV_ROOT}/src/nvec3.h")
  message(FATAL_ERROR "NTV_ROOT does not contain src/nvec3.h: ${NTV_ROOT}")
endif()
if(NOT EXISTS "${NMESH_ROOT}/src/nmesh.h")
  message(FATAL_ERROR "NMESH_ROOT does not contain src/nmesh.h: ${NMESH_ROOT}")
endif()

set(BUNNY_GEO "${CMAKE_CURRENT_SOURCE_DIR}/samplegeo/mixed_manifold_bunny.geo")
if(NOT EXISTS "${BUNNY_GEO}")
  message(FATAL_ERROR "missing samplegeo/mixed_manifold_bunny.geo")
endif()

find_package(CUDAToolkit REQUIRED)
find_package(Threads REQUIRED)

add_executable(nmesh_ray_tests test/main.C test/test_ray.C)
target_include_directories(nmesh_ray_tests PRIVATE
  ${CMAKE_CURRENT_SOURCE_DIR}/src
  ${CMAKE_CURRENT_SOURCE_DIR}/test
  ${NMESH_ROOT}/src
  ${NTV_ROOT}/src
)
target_compile_definitions(nmesh_ray_tests PRIVATE BUNNY_GEO="${BUNNY_GEO}")
target_compile_options(nmesh_ray_tests PRIVATE -Wall -Wextra -Wpedantic)
target_link_libraries(nmesh_ray_tests PRIVATE Threads::Threads)

add_executable(rtiow_bvh
  samples/CUDA/src/main.cu
  samples/CUDA/src/bunny_load.cpp
)
set_target_properties(rtiow_bvh PROPERTIES
  CUDA_SEPARABLE_COMPILATION ON
  CUDA_RESOLVE_DEVICE_SYMBOLS ON
)
target_include_directories(rtiow_bvh PRIVATE
  ${CMAKE_CURRENT_SOURCE_DIR}/samples/CUDA/src
  ${CMAKE_CURRENT_SOURCE_DIR}/src
  ${NMESH_ROOT}/src
  ${NTV_ROOT}/samples/CUDA/src
  ${NTV_ROOT}/src
)
target_compile_definitions(rtiow_bvh PRIVATE BUNNY_GEO="${BUNNY_GEO}")
target_compile_options(rtiow_bvh PRIVATE
  $<$<COMPILE_LANGUAGE:CUDA>:-DNTL_HD=__host__\ __device__>
  $<$<COMPILE_LANGUAGE:CUDA>:--expt-relaxed-constexpr>
)
target_link_libraries(rtiow_bvh PRIVATE CUDA::cudart)

add_executable(rtiow_bvh_cpu
  samples/CPU/src/main.cpp
  samples/CUDA/src/bunny_load.cpp
)
target_include_directories(rtiow_bvh_cpu PRIVATE
  ${CMAKE_CURRENT_SOURCE_DIR}/samples/CPU/src
  ${CMAKE_CURRENT_SOURCE_DIR}/samples/CUDA/src
  ${CMAKE_CURRENT_SOURCE_DIR}/src
  ${NMESH_ROOT}/src
  ${NTV_ROOT}/samples/CUDA/src
  ${NTV_ROOT}/src
)
target_compile_definitions(rtiow_bvh_cpu PRIVATE BUNNY_GEO="${BUNNY_GEO}")
target_compile_options(rtiow_bvh_cpu PRIVATE -Wall -Wextra -Wpedantic)
target_link_libraries(rtiow_bvh_cpu PRIVATE Threads::Threads)

message(STATUS "NTV_ROOT: ${NTV_ROOT}")
message(STATUS "NMESH_ROOT: ${NMESH_ROOT}")
message(STATUS "CUDA architectures: ${CMAKE_CUDA_ARCHITECTURES}")
