# melonDS DS · RetroTool 联机核心（ttver1-20261128）

这是 RetroTool 用的 **melonDS DS 1.4.0** 自编译核心，带本地双实例联机（libretro netpacket）
所需的 MP 收包超时调整。**不是**上游官方发布版，修改内容见下。

## 文件

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `melondsds_libretro_ttver1-20261128.dll` | 9,342,837 B | `A3F6490ED0308A3682B5618147FB8ECBF1EB8DEE1FC644F0E1D061971311B21D` |
| `melonDS-DS-ttver1.diff` | 11.6 KB | 相对上游 `f394adb` 的完整改动 |
| `README.md` / `LICENSE` | — | 本说明 / GPLv3 |
| `source/` | — | 完整源码包（已打 patch 的 melonDS DS + melonDS fork） |

版本串：`melonDS DS 1.4.0-ttver1-20261128`（前端只对含 `ttver` 的核心开放 NDS 联机）。

## 改了什么

1. `src/libretro/net/mp.cpp`
   - 上游 `RECV_TIMEOUT_MS = 25`（本地双实例会出现 150ms 级单帧停顿、音乐断续）。
   - 稳态自适应：6ms 起步；每次完整超时把等待提到 12ms，收到包立刻回 6ms。
     `RETROTOOL_MP_RECV_TIMEOUT_MS` / `RETROTOOL_MP_RECV_TIMEOUT_MAX_MS` 可调。
   - **入会预算**：收到第一个包后的 3 秒内，每帧收包等待**总时长**上限 24ms；
     单次等待仍是 6~12ms，不提前返回。
     `RETROTOOL_MP_HANDSHAKE_TIMEOUT_MS`（默认 24）、`RETROTOOL_MP_HANDSHAKE_SEC`（默认 3）。
   - 只改等待上限/预算，不改协议、包格式、时间戳。
2. `CMakeLists.txt`
   - `MELONDSDS_VERSION` 追加 `-ttver1-20261128`。

## 验收（2026-11-28，MKDS，用户手动 + 探针）

- 手动 2P 加入 1P：**入会卡顿明显减少**，连接稳定、无固件错误；
- 探针 180 秒：进入比赛、链路到结束；
- 2P 在 P1 建组后约 **5 秒**才在列表看到 1P：这是 MKDS 组队列表刷新周期，不是传输层问题；
- 注意：`base4`（`RETROTOOL_MP_RECV_TIMEOUT_MS=4`）探针 PASS，但**手动 2P 会触发
  “An error has occurred”**；默认必须保持 base6/max12。

## 已知限制

- 入会头 1~3 秒仍可能有少量 25~35ms 单帧；
- 绝对 `p99≤20ms` 未达到；P2 帧时间天然高于 P1；
- 单向 1ms 内可稳定；2ms 起失败（DS 无线回包窗口约 1ms），互联网需另做同步/中继；
- 真正的两台机器 LAN 未测（同机真实网卡地址已验证）。

## 怎么用

1. 放到 RetroTool 的 `cores\` 下，命名为 `melondsds_libretro.dll`；
2. 菜单“工具 → NDS 联机（本机双开：1P + 2P）”；
3. 自己导入的原版核心仍可单机，但前端会拒绝用它开联机。

## 源码 / 构建

- melonDS DS：https://github.com/JesseTG/melonds-ds ，commit `f394adb`（1.4.0）
- melonDS fork：https://github.com/JesseTG/melonDS ，分支 `jtg/fix-uninitialized-opengl`，commit `16f127d`
- 源码包在 `source/`，或 `git apply melonDS-DS-ttver1.diff` 到 `f394adb`；
- 环境：Windows + MSYS2 UCRT64（g++ 16.2.0、cmake 4.4.4、ninja 1.13.2）；
- **必须全量构建**（增量对象可能产出无法联机的坏核心）：

```
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DTRACY_ENABLE=OFF -DBUILD_TESTING=OFF \
  -DFETCHCONTENT_SOURCE_DIR_MELONDS=<本地 melonDS fork 路径>
cmake --build build --target clean
cmake --build build -j 8
```

## 许可证

melonDS DS 为 GPLv3（作者 Jesse Talavera），见 `LICENSE`。本仓库分发修改过的二进制，
修改内容以 diff 与 `source/` 形式提供；上游源码可从上述仓库获取。
