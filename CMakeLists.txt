cmake_minimum_required (VERSION 3.10)
project (hello C)

set (CMAKE_C_STANDARD 99)

add_executable (${PROJECT_NAME} hello.c)

install (TARGETS ${PROJECT_NAME} DESTINATION ${CMAKE_INSTALL_BINDIR})
