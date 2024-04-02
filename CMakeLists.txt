cmake_minimum_required(VERSION 3.21.1)
project(fvad VERSION 1.0.1 LANGUAGES C)

set(CMAKE_CXX_STANDARD 20)

option(ENABLE_EXAMPLES "build the fvadwav example program; requires libsndfile" OFF)

add_subdirectory(src)

install(TARGETS ${PROJECT_NAME} DESTINATION lib)

if(${ENABLE_EXAMPLES})
    add_subdirectory(examples)
endif()

install(DIRECTORY include DESTINATION .)
