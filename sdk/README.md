# CC2530 SDK

`cc2530/hal` 和 `basicrf` 收录了自 Breezio-neo 提取、适配 SDCC 的 CC2530 HAL 与 TI Basic RF 源码。原始文件的 TI 版权声明及芯片使用限制已原样保留，详见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。

`cc2530/include/platform.h` 负责编译器适配：在 SDCC 下会直接包含 MCS-51 工具链自带的 `<cc2530.h>`（仓库不重复拷贝）。编译时加上这三个头文件搜索路径即可：

```sh
-I sdk/cc2530/include -I sdk/cc2530/hal -I sdk/basicrf
```

注意这里只放可复用的底层组件，不含板级引脚映射、传感器驱动、UART 配置或启动代码。另外上游 HAL 里以下接口仍是未实现的空壳，调用前需要自行确认或补齐：

- `halRfReadMemory()` / `halRfWriteMemory()`（固定返回 `0`；Basic RF 正常收发不依赖它们）
- `halMcuSetLowPowerMode()`
