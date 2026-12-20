# 物联网通信技术

> [!NOTE]
> - 本仓库不使用教学文档内的 IAR EW8051 + Z-Stack 官方工具链，不保证相关代码可在 IAR 环境下直接编译烧录。
> - `tools/xzg-rs/` 为独立子模块仓库（[`WLWTXJS_xzg-rs`](https://github.com/CQUT-OpenProject/WLWTXJS_xzg-rs)），克隆后需先初始化子模块。

## 目录结构

| 目录 | 说明 |
| --- | --- |
| [`EXP/`](EXP/) | 实验一至五的源码与实验报告 PDF |
| [`EXP/report(template)/`](<EXP/report(template)/>) | 实验报告 LaTeX 模板（`cqutreportfonts.sty` 与 `template.tex`） |
| [`CCP/`](CCP/) | 综合课程设计报告 PDF 与 [LaTeX 报告模板](<CCP/report(template)/>) |
| [`resources/`](resources/) | 阅读入口、硬件手册、基础实验、BasicRF 与 Z-Stack 教学资料 |
| [`sdk/`](sdk/README.md) | 复用的 CC2530 HAL 与 TI Basic RF 源码（SDCC 适配） |
| [`tools/xzg-rs/`](tools/xzg-rs/README.md) | Rust 编写的 CC2530 烧录工具 `xzg`（子模块） |

## 实验索引

| 实验 | 主题 | 产物 |
| --- | --- | --- |
| [`EXP_1`](EXP/EXP_1/) | GPIO 控制与流水灯 | `main.c`、报告 PDF |
| [`EXP_2`](EXP/EXP_2/) | 定时器与按键控制流水灯 | `main.c`、报告 PDF |
| [`EXP_3`](EXP/EXP_3/) | 串口控制 LED 灯 | `main.c`、报告 PDF |
| [`EXP_4`](EXP/EXP_4/) | Z-Stack 组网与串口通信实验 | 报告 PDF |
| [`EXP_5`](EXP/EXP_5/) | Z-Stack 点播通信控制 LED | 报告 PDF |

## 写在前面

截至编辑时，本课程依然使用 CC2530 这个较老的芯片（8051 架构）以及配套的官方工具链。如果你使用 macOS，可惜的是这款芯片并没有像 STM32 那样在 Arm 生态上较为成熟的工具链，其工具链根本无法在 macOS（甚至虚拟机）上运行。

因此，本仓库使用了一些小巧思来完成这些实验。在介绍为什么要这么做之前，不妨先来看看教学文档内的这些工具链到底是什么：

### IAR、Z-Stack、BasicRF 与 SmartRF

当你开始学习本课程时，我想你已经接触过了 STM32 与 Keil。**IAR** 与 Keil 类似，是一个完整的**第三方** IDE，你可以使用它编辑和烧录程序。**Z-Stack/BasicRF** 则类似于 STM32 的库函数，调用其提供的函数接口可以快速完成组/入网、收发数据等操作而无需自行实现无线底层协议。而 **SmartRF** 则是一套完整的射频（RF）开发工具，在教学文档中的作用似乎不大。

除了 macOS 无法安装外，这些工具在 Windows 上有什么限制呢？

首先，IAR 需要购买许可证使用。其次，Z-Stack 与 IAR EW8051 工具链深度绑定，其源码中大量使用了 IAR 特有的内联汇编与链接配置等，无法直接使用常见的 C 编译器完成整库编译。

如果你像我一样，不喜欢往电脑里面装破解程序或嵌入式 IDE，可以看看我是怎么做的。

### 如何绕过它们完成实验

> 俗话说，嵌入式开发环境只需要搞定「SDK」+「编译工具」+「烧录工具」就行了（大嘘）

教学文档对应的这三样分别是「Z-Stack & BasicRF」、「IAR EW8051」、「Flash Programmer/IAR & CC Debugger(SmartRF04EB)」。

本项目以「Contiki & BasicRF & ZNP」替代无线协议栈，以「SDCC」替代 IAR 编译器，并提供 Rust 编写的 `xzg` 烧录工具替代 Flash Programmer。目前 `EXP_1`–`EXP_3` 保留了基于 [`sdk/`](sdk/README.md) 的 `main.c` 源码，`EXP_4`–`EXP_5` 仅归档了实验报告 PDF。

## 烧录工具

先初始化子模块，再在仓库根目录构建 `xzg`：

```sh
git submodule update --init --recursive
cargo build --release --manifest-path tools/xzg-rs/Cargo.toml
```

macOS 需要先安装 `libusb` 和 `pkg-config`。使用 `tools/xzg-rs/target/release/xzg probe-ti` 检查仿真器与目标芯片，再用 `tools/xzg-rs/target/release/xzg flash-ti <firmware.hex>` 烧录。

同时连接多个调试器时，先用 `tools/xzg-rs/target/release/xzg list-ti` 查看 USB `bus:address`，再用 `--device <bus>:<address>` 指定目标，例如 `xzg --device 1:13 probe-ti`。完整参数见 [`tools/xzg-rs/README.md`](tools/xzg-rs/README.md)。

## SDK

可复用的 CC2530 HAL 和 TI Basic RF 源码位于 [`sdk/`](sdk/README.md)，来源与 TI 使用条款见 [`sdk/THIRD_PARTY_NOTICES.md`](sdk/THIRD_PARTY_NOTICES.md)。

## 报告模板

`EXP/report(template)/` 与 `CCP/report(template)/` 均可在各自目录运行 `tectonic template.tex` 编译，也可配合自带的 `.latexmkrc` 用 `latexmk` 调用 `xelatex` 编译。

> [!NOTE]
> - BasicRF 源码也与 IAR 生态绑定，使用 SDCC 无法直接编译。
> - 在 Apple Silicon 上使用 `cc-tool` 可能需要安装 Rosetta，推荐直接用本仓库自带的 `xzg`。
> - 特别感谢 [martin-cao/Breezio-neo](https://github.com/martin-cao/Breezio-neo) 为 CC2530 HAL、BasicRF 迁移 SDCC 以及烧录工具等提供了大量参考实现。
