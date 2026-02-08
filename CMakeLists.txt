cmake_minimum_required(VERSION 3.19)
project(DesignPatterns LANGUAGES CXX)

find_package(Qt6 6.5 REQUIRED COMPONENTS Core)

qt_standard_project_setup()

qt_add_executable(DesignPatterns src/main.cpp)

add_subdirectory(src/Creational)
add_subdirectory(src/Structural)
add_subdirectory(src/Behavioral)

target_link_libraries(DesignPatterns PRIVATE Qt::Core)

include(GNUInstallDirs)

install(TARGETS DesignPatterns
    BUNDLE  DESTINATION .
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
)


