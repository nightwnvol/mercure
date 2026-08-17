cmake_minimum_required(VERSION 3.10)
project(getdcmtags CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(DCMTK REQUIRED)

add_executable(getdcmtags main.cpp)

# Prefer the usage requirements exported by DCMTK. This lets the selected
# DCMTK build provide its own character-set backend and transitive libraries
# instead of hard-coding oficonv (or a platform-specific link order) here.
if(TARGET DCMTK::DCMTK)
    target_link_libraries(getdcmtags PRIVATE DCMTK::DCMTK)
else()
    target_include_directories(getdcmtags PRIVATE ${DCMTK_INCLUDE_DIRS})
    target_link_libraries(getdcmtags PRIVATE ${DCMTK_LIBRARIES})
endif()
