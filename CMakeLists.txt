# SPDX-License-Identifier: MIT OR LicenseRef-CISST
# Copyright (c) 2011-2026 Johns Hopkins University

cmake_minimum_required(VERSION 3.16)
project (sawKeyboardAll VERSION 1.5.0)

find_package (cisst 1.5 REQUIRED)
cisst_cpack_settings (
  VENDOR "JHU"
  MAINTAINER "anton.deguet@jhu.edu")

add_subdirectory (components)

include (CPack)
cpack_add_component (sawKeyboard)
