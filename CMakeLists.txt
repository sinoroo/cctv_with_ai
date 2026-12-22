cmake_minimum_required(VERSION 3.22)
project(CctvMonitorVMS VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt6 REQUIRED COMPONENTS Core Gui Quick Multimedia)
find_package(PkgConfig REQUIRED)
pkg_check_modules(FFMPEG REQUIRED libavformat libavcodec libavutil libswscale)

add_executable(CctvMonitorVMS
    src/main.cpp
)

target_include_directories(CctvMonitorVMS PRIVATE
    src/core
    src/media
    src/ui
    ${FFMPEG_INCLUDE_DIRS}
)

target_link_libraries(CctvMonitorVMS PRIVATE
    Qt6::Core
    Qt6::Gui
    Qt6::Quick
    Qt6::Multimedia
    ${FFMPEG_LIBRARIES}
)
