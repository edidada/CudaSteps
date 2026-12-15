cmake_minimum_required(VERSION 3.28)

project(CudaSteps LANGUAGES CXX CUDA)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CUDA_STANDARD 17)
set(CMAKE_CUDA_STANDARD_REQUIRED ON)

# Target architecture. Override on the command line for your own GPU, e.g.
#   cmake -B build -DCMAKE_CUDA_ARCHITECTURES=86
# The default is sm_75 so that CI (no GPU) and the Colab T4 can build it.
if(NOT DEFINED CMAKE_CUDA_ARCHITECTURES)
    set(CMAKE_CUDA_ARCHITECTURES 75)
endif()

# Every chapter keeps its sources in its own folder and includes ../common/...
# and common/... headers, so add the repository root to the include path.
include_directories(${CMAKE_CURRENT_SOURCE_DIR})

# add_step(<target> <source>...)
function(add_step target)
    add_executable(${target} ${ARGN})
    target_include_directories(${target} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})
endfunction()

# Chapter 2: thread organization (hello world in CUDA and in plain C++).
add_step(capter2-hello-cu capter2/hello.cu)
add_step(capter2-hello-cpp capter2/hello.cpp)

# Chapter 3: basic framework (host and device versions side by side).
add_step(capter3-add-cu capter3/add.cu)
add_step(capter3-add-cpp capter3/add.cpp)

# Chapter 4: error checking.
add_step(capter4-check capter4/check.cu)

# Chapter 5: GPU acceleration. add.cu/clock.cu/main.cpp are separate
# translation units with device functions called across them, so the target
# needs separable compilation (nvcc -rdc=true + device link).
add_step(capter5-clock capter5/add.cu capter5/clock.cu capter5/main.cpp)
set_source_files_properties(capter5/main.cpp PROPERTIES LANGUAGE CUDA)
set_target_properties(capter5-clock PROPERTIES CUDA_SEPARABLE_COMPILATION ON)

# Chapter 6: memory organization.
add_step(capter6-query capter6/query.cu)
add_step(capter6-static capter6/static.cu)

# Chapter 7: global memory.
add_step(capter7-global capter7/global.cu)
add_step(capter7-matrix capter7/matrix.cu)

# Chapter 8: shared memory.
add_step(capter8-matrix capter8/matrix.cu)
add_step(capter8-reduce capter8/reduce.cu)

# Chapter 9: atomics.
add_step(capter9-neighbor capter9/neighbor.cu)
add_step(capter9-reduce capter9/reduce.cu)

# Chapter 10: warp primitives and cooperative groups.
add_step(capter10-reduce capter10/reduce.cu)
add_step(capter10-warp capter10/warp.cu)

# Chapter 11: CUDA streams.
add_step(capter11-stream capter11/stream.cu)
