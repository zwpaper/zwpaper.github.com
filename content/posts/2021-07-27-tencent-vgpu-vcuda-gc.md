+++
title = "腾讯 vGPU 和 4paradigm vGPU"
author = ["kWeiZh"]
date = 2021-07-27
tags = ["kubernetes"]
categories = ["Tech"]
draft = true
+++

https://github.com/4paradigm/k8s-device-plugin/

allocateOne
- 分配 vGPU 资源
- 挂载 =/dev/nvidiaX=, =/dev/nvidiactl=, =/dev/nvidia-uvm=
- 挂载 vcuda-client
- 写入分配的 Annotations
- LD LIBRARY PATH


- 挂载 VM ID 文件到 Pod 内
- 保存在 allocatedPod

PreStartContainer



** 4paradigm 解决的问题和改进

- ld.so.preload 代替 LD LIBRARY PATH
- 固定 vGPU 的配额，解决 Pod 无法匹配问题
- 新增拓展内存的能力

** 现状

   还是存在很多其它问题

   - 性能隐患
