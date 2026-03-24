cmake_minimum_required(VERSION 3.10)
project(myprog)

add_executable(myboostapp main.cpp)

target_link_libraries(myboostapp PRIVATE uring)
