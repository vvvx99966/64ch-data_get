#cmake_minimum_required(VERSION 3.16)

## 指定组件目录（如果模块在components文件夹下）
#set(EXTRA_COMPONENT_DIRS ${CMAKE_CURRENT_LIST_DIR}/components)

# 引入ESP-IDF项目配置
#include($ENV{IDF_PATH}/tools/cmake/project.cmake)

# 项目名称
#project(64ch) 


cmake_minimum_required(VERSION 3.16)

set(EXTRA_COMPONENT_DIRS components)  # 设置额外的组件目录


include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(64ch)
