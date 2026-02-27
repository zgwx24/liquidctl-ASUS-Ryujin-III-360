# ASUS ROG RYUJIN III Support for liquidctl / ASUS ROG RYUJIN III 支持补丁

[English](#english) | [中文](#chinese)

---

<a name="english"></a>
## English

This fork adds support for the **ASUS ROG RYUJIN III 360** (Standard Edition, USB ID: `0x0B05:0x1AA2`).

### The Problem
The official `liquidctl` (as of v1.16.x) includes drivers for the Ryujin III *Extreme* and *EVA Edition*, but fails to recognize the standard Ryujin III 360 because its USB Product ID (`1AA2`) is missing from the match list.

### The Fix
This repository patches `liquidctl/driver/asus_ryujin.py` to include the `0x1AA2` ID, using the same protocol offsets as the Extreme edition.

### How to Use
1. **List devices**:
   ```bash
   sudo liquidctl list
   ```
2. **Check Status**:
   ```bash
   sudo liquidctl --match RYUJIN status
   ```
3. **Control the Embedded Fan (The noisy small fan)**:
   The Ryujin III has a small 60mm fan inside the pump block to cool the VRM. It can be very noisy at default speeds. To set it to a fixed speed (e.g., 40%):
   ```bash
   sudo liquidctl --match RYUJIN set pump-fan speed 40
   ```
4. **Control the Pump**:
   ```bash
   sudo liquidctl --match RYUJIN set pump speed 80
   ```

---

<a name="chinese"></a>
## 中文

这个 fork 版本为 **ASUS ROG RYUJIN III 360**（标准版，USB ID: `0x0B05:0x1AA2`）增加了支持。

### 问题背景
官方版的 `liquidctl`（截至 v1.16.x）虽然支持 Ryujin III *Extreme* 和 *EVA 限定版*，但无法识别标准版的 Ryujin III 360，原因在于其驱动的匹配列表中缺失了标准版的 USB 产品 ID (`1AA2`)。

### 修复方案
本仓库修改了 `liquidctl/driver/asus_ryujin.py`，将 `0x1AA2` ID 加入匹配列表，并套用了与 Extreme 版一致的协议参数。

### 使用方法
1. **列出设备**:
   ```bash
   sudo liquidctl list
   ```
2. **查看实时状态**:
   ```bash
   sudo liquidctl --match RYUJIN status
   ```
3. **调节嵌入式小风扇（那个很吵的小马达）**:
   Ryujin III 的水冷头内部有一个 60mm 的小风扇用于针对 VRM 供电模块散热。默认转速下噪音可能非常刺耳。你可以将其设置为固定转速（例如 40%）：
   ```bash
   sudo liquidctl --match RYUJIN set pump-fan speed 40
   ```
4. **调节水泵转速**:
   ```bash
   sudo liquidctl --match RYUJIN set pump speed 80
   ```

### 提示
如果你不想每次都输入 `sudo`，请参考官方文档配置 `udev` 规则。
