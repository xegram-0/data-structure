cmake_minimum_required(VERSION 4.1)
project(Problem_Set_4)

set(CMAKE_CXX_STANDARD 14)

include_directories(.)

add_executable(Problem_Set_4
        BinarySearchTree.h
        BinarySearchTreeIterator.h
        BinaryTreeNode.h
        Main.cpp)
