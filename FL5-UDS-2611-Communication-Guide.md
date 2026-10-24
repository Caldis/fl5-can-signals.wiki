# FL5 挡位读取与 UDS 通信排障

读取 DID 0x2611 的一次完整应答, 可以取得已验证车辆的 1–6 挡状态. 通信使用经典 CAN、29 位标识符和 ISO-TP 多帧传输; 挡位解码从完整 UDS 应答开始

本手册面向具备 CAN 基础的 FL5 车主和开发者. 首次接入以一笔只读事务为目标, 保留请求、流控和应答的完整原始记录, 再判断失败发生在哪一层

[信号字典](https://github.com/Caldis/fl5-can-signals#7-signal-tables-by-module--did--offset)

## 适用范围

现有实车证据来自一辆经过 Hondata 解锁的 FL5. 该车在点火 ON、发动机停机时可以读取诊断数据, ACC 状态没有取得应答; 其他年款、市场和 ECU 软件的支持情况仍需实测

该车读取时省略了 DiagnosticSessionControl (0x10)、SecurityAccess (0x27) 和 TesterPresent (0x3E). 这些观察与 Hondata 解锁之间的因果关系尚未证实, 原厂车的可用性也尚未确认

0x2611 无应答的根因需要对方的总线记录才能定位. 单凭超时, 安全访问限制、接线问题和软件未实际发包仍处于待核对状态

本手册的挡位偏移对应 63 字节 DID 数据. 遇到 54 字节数据或其他长度, 保存原始应答和 ECU 标定信息, 使用对应版本的映射

## R 挡正常, 1–6 挡无应答

按本项目字典, R 挡来自 VSA 的 DID 0x4007, 前进挡来自发动机 ECU 的 DID 0x2611. 两项读取使用不同的目标地址、应答 ID 和字段偏移. R 挡正常说明 VSA 这条诊断路径已经工作; 发动机 ECU 的地址路径和 DID 支持性仍需单独验证

| 项目 | R 挡 | 1–6 挡 |
| --- | --- | --- |
| 模块 | VSA, 地址 0x28 | ECM, 地址 0x10 |
| 请求 CAN ID | `0x18DA28F1` | `0x18DA10F1` |
| 应答 CAN ID | `0x18DAF128` | `0x18DAF110` |
| 原始请求数据 | `03 22 40 07 55 55 55 55` | `03 22 26 11 55 55 55 55` |
| 首帧后流控发送 ID | `0x18DA28F1` | `0x18DA10F1` |
| 解码 | `(data[11] & 0x02) != 0` | `data[19]`, 1–6 为前进挡 |

从 R 挡读取代码切换到前进挡时, 同时核对请求 ID、接收 ID、接收过滤器和流控发送 ID. 仅修改请求中的 DID 为 2611, 仍保留 VSA 地址, 会向 VSA 请求发动机的数据; 仅修改发送 ID, 仍只接收 18DAF128, 则可能过滤掉 ECM 的真实应答. 两种情况均是优先排查假设, 对方实际故障仍需原始帧确认

在相同硬件、点火和独占条件下, 以同一 ECM 地址另做一笔 0x2610 对照读取. 请求为 `18DA10F1#0322261055555555`, 接收 ID 为 `18DAF110`, 多帧应答的流控仍发往 `18DA10F1`. 每笔事务完成或超时后再继续; 对照读取保留全部 TX/RX, 包括负应答

| 对照结果 | 下一步 |
| --- | --- |
| VSA 4007 正常, ECM 2610 与 2611 均无应答 | 先核对 ECM 寻址、接收过滤和发送记录, 再核 ECU 在线状态及车型软件条件 |
| ECM 2610 正常, 2611 完全静默 | 保留同条件两笔事务, 核对 2611 请求字节、ECU 软件与该 DID 的支持条件 |
| ECM 2611 返回首帧 | 请求已获响应, 转查 ECM 流控 ID、流控时序和连续帧重组 |
| ECM 2611 返回 `7F 22 xx` | 按实际 NRC 排查范围、车辆条件或访问条件 |

对方提供一笔正常 R 挡事务和一笔失败 2611 事务即可开始比对. 记录包含 CAN ID、29 位标志、全部数据字节和相对时间. 如果 R 挡来自其他软件、物理开关或其他信号, 先确认其来源, 再采用上述对照

## 连接与点火状态

已验证车辆的 OBD 接口使用 pin 6 作为 CAN H、pin 14 作为 CAN L、pin 4 作为地, pin 16 提供车辆 12 V 电源. 连接方向以插头标号为准, 适配器使用适合汽车电气环境的设备

12 V 电源仅连接适配器规定的车辆电源端, 逻辑 IO 使用其额定电压. 在现有车辆上, OBD 网关外的被动监听可以保持静默; 这种静默同时保留了正常网关行为和接线故障两种可能

| 项目 | 设置或检查 |
| --- | --- |
| CAN 类型 | 经典 CAN, CAN FD 关闭 |
| 波特率 | 500000 bit/s |
| 标识符 | 29 位扩展帧, IDE 置位 |
| 适配器模式 | 正常收发, listen-only 关闭 |
| 点火状态 | ON; 已验证车辆允许发动机停机 |
| CAN H / CAN L | OBD pin 6 / pin 14 |
| 地 / 车辆电源 | OBD pin 4 / pin 16 |
| 诊断工具占用 | 同一时刻一个 tester 发起该地址的事务 |

FlashPro 或其他应用同时使用 tester 地址 0xF1 时, 诊断事务可能冲突. 调试期间独占诊断通信; ECU 刷写期间只运行刷写工具

## 配置独立的 SocketCAN 适配器

Linux 示例使用独占的 can0 适配器. 以下命令会改变接口状态和波特率, 执行前确认 can0 对应本次调试设备

```sh
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000 listen-only off
sudo ip link set can0 up
ip -details -statistics link show can0
```

接口回读需要显示预期的 500000 bit/s 和可发送模式. Python 构造函数中的 bitrate 参数本身, 对系统实际接口配置的证明能力有限; 以 SocketCAN 回读为准

另开一个终端保留原始 CAN 时序, 记录范围包含 tester 请求和 ECU 应答

```sh
candump -tz can0
```

SocketCAN 的本机 TX echo 证明报文进入了本机发送路径. ECU 是否收到请求仍需结合应答、接口错误统计或独立监听证据判断, 接口命令与驱动行为参考 [python-can SocketCAN 文档](https://python-can.readthedocs.io/en/stable/interfaces/socketcan.html)

## 地址、数据层次与请求

DID 0x2611 是 UDS ReadDataByIdentifier (0x22) 的数据标识符. CAN 标识符承担 tester 与 ECM 的寻址, ISO-TP 在 CAN 数据区中承担长度和分帧控制

| 参数 | 值 | 含义 |
| --- | --- | --- |
| Tester 地址 | 0xF1 | 诊断客户端 |
| ECM 地址 | 0x10 | 发动机控制模块 |
| Tester TX CAN ID | 0x18DA10F1 | 请求和流控使用的 CAN ID |
| Tester RX CAN ID | 0x18DAF110 | ECU 应答使用的 CAN ID |
| ISO-TP 寻址模式 | `Normal_29bits` | 29 位 CAN ID, 常规数据区布局 |
| UDS 服务 | 0x22 | ReadDataByIdentifier |
| DID | 0x2611 | 本次读取的数据标识符 |
| UDS 请求 | `22 26 11` | 传给 ISO-TP API 的三个字节 |
| 原始 CAN 请求 | `03 22 26 11 55 55 55 55` | 单帧长度、UDS 请求与填充 |

`Extended_29bits` 会在数据区增加一个地址字节, 与这里的布局不同. 29 位 CAN ID 本身对应 CAN 扩展帧; ISO-TP 模式仍选择 `Normal_29bits`, 参见 [can-isotp 寻址文档](https://can-isotp.readthedocs.io/en/latest/isotp/addressing.html)

使用原始 CAN API 时发送完整的八字节请求. 使用 ISO-TP API 时只提交 `22 26 11`, 长度字节和分帧交给协议栈处理

## 启动协议栈并完成一次读取

can-isotp v2 的 `send()` 负责请求入队, 协议栈还需要执行发送、接收和流控处理. 后台模式调用 `stack.start()`, 手动模式持续调用 `process()`; 一次运行选择其中一种模式, 参见 [实现说明](https://can-isotp.readthedocs.io/en/latest/isotp/implementation.html) 与 [官方示例](https://can-isotp.readthedocs.io/en/latest/isotp/examples.html)

[公开 Quick Start](https://github.com/Caldis/fl5-can-signals#3-quick-start) 的旧版缺少 `stack.start()` 或持续的 `process()` 循环, 单独执行 `send()` 后可能仍停留在软件队列. 原始记录中的 TX 请求是下一层排查的起点

`CanStack` 使用的同一个 bus 接收队列应有单一消费者. 额外线程同时调用 `bus.recv()` 可能抢走首帧或连续帧; 记录可使用统一 Notifier 分发, 或使用独立的 SocketCAN socket

一次地址配对只保留一笔未完成事务. 首次成功后可从 1 Hz 开始轮询, 每次等待上一笔完成; 一旦超时, 停止后续请求并保存证据

此可执行示例仅适用于已经初始化的 Linux SocketCAN 接口. Windows、macOS、串口或 ELM 类适配器需要各自的驱动与后端; 标准 OBD PID 支持和本文所需的原始 29 位 UDS 收发能力需要分别确认

以下为完整程序, 保存为 `read_gear.py`, 在该文件所在目录安装依赖并执行. 程序只请求一次 0x2611, 自动回复流控, 最后打印原始帧与挡位原始值

```sh
python -m pip install "python-can>=4.6,<5" "can-isotp>=2.0.7,<3"
python read_gear.py --channel can0
```

```python
#!/usr/bin/env python3
"""Read ECM DID 2611 once through an already configured SocketCAN interface."""
import argparse
import sys
import time

import can
import isotp

TX_ID, RX_ID = 0x18DA10F1, 0x18DAF110


def read_gear(bus, initial_timeout=1.0, pending_timeout=5.0):
    trace, errors = [], []
    last_tx = 0.0

    def receive(timeout):
        msg = bus.recv(timeout)
        if msg is None:
            return None
        if (msg.is_error_frame or msg.is_remote_frame or msg.is_fd
                or not msg.is_extended_id or msg.arbitration_id != RX_ID):
            return None
        trace.append((time.time(), "RX", msg.arbitration_id, bytes(msg.data)))
        return isotp.CanMessage(arbitration_id=msg.arbitration_id,
                                data=msg.data, dlc=msg.dlc, extended_id=True)

    def transmit(msg):
        nonlocal last_tx
        raw = bytes(msg.data)
        padding = {bytes.fromhex("03 22 26 11"): 0x55,
                   bytes.fromhex("30 00 00"): 0xAA}
        if msg.arbitration_id != TX_ID or not msg.is_extended_id or raw not in padding:
            raise RuntimeError("Unexpected outgoing CAN frame")
        wait = 0.002 - (time.monotonic() - last_tx)
        if wait > 0:
            time.sleep(wait)
        frame = raw.ljust(8, bytes([padding[raw]]))
        bus.send(can.Message(arbitration_id=TX_ID, is_extended_id=True, data=frame),
                 timeout=0.1)
        last_tx = time.monotonic()
        trace.append((time.time(), "TX", TX_ID, frame))

    address = isotp.Address(isotp.AddressingMode.Normal_29bits,
                           txid=TX_ID, rxid=RX_ID)
    stack = isotp.TransportLayer(rxfn=receive, txfn=transmit, address=address,
                                error_handler=errors.append, read_timeout=0.01,
                                params={"blocksize": 0, "stmin": 0,
                                        "blocking_send": True})
    try:
        stack.start()
        started = time.monotonic()
        deadline = started + initial_timeout
        stack.send(bytes.fromhex("22 26 11"), send_timeout=initial_timeout)
        while True:
            remaining = deadline - time.monotonic()
            if remaining <= 0:
                raise TimeoutError("No complete UDS response before deadline")
            payload = stack.recv(block=True, timeout=remaining)
            if payload is None:
                raise TimeoutError("No complete UDS response before deadline")
            if len(payload) == 3 and payload[:2] == bytes.fromhex("7F 22"):
                if payload[2] == 0x78:
                    deadline = started + pending_timeout
                    continue
                raise RuntimeError(f"UDS negative response: NRC 0x{payload[2]:02X}")
            if payload[:3] != bytes.fromhex("62 26 11"):
                raise ValueError(f"Unexpected UDS response: {payload.hex(' ')}")
            data = payload[3:]
            if len(data) != 63:
                raise ValueError(f"Expected 63 data bytes, received {len(data)}")
            if errors:
                raise RuntimeError(f"ISO-TP error: {errors[0]}")
            return data[19]
    finally:
        stack.stop()
        for timestamp, direction, can_id, raw in trace:
            print(f"{timestamp:.6f} {direction} {can_id:08X} {raw.hex(' ')}")
        for error in errors:
            print(f"ISO-TP error: {error}", file=sys.stderr)


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--channel", default="can0")
    args = parser.parse_args()
    try:
        with can.Bus(interface="socketcan", channel=args.channel) as bus:
            gear = read_gear(bus)
            print(f"GEAR raw={gear}; expected values: 0 through 6")
        return 0
    except (can.CanError, isotp.IsoTpError, RuntimeError, TimeoutError, ValueError) as exc:
        print(f"Read failed: {exc}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
```

程序使用 `TransportLayer` 的 RX/TX 回调分别设置请求填充 55 和流控填充 AA. `stack.start()` 启动后台协议处理, `stack.send(bytes.fromhex("22 26 11"))` 的输入只含 UDS 请求. 初始应答等待上限为 1 s, 收到 NRC 78 后总期限固定为请求起始后 5 s, 连续帧等待采用库的 1000 ms 默认值; 这些都是客户端配置

输出中的 `TX` 表示底层发送调用已返回, `RX` 表示主机收到了对应帧. 原始帧在通信结束后统一打印, 时间戳来自主机时钟. 完整应答头与数据区长度通过检查后, `GEAR raw=4` 表示该字段值为 4; 映射范围为 0–6, 其他值保留为待确认原始值

该示例已在 python-can 4.6.1 / can-isotp 2.0.7 的虚拟 CAN 上验证正常应答、NRC 31、NRC 78 后正应答、静默超时与长度不符. 实车逐帧样本来自已有采集; 此 Python 示例在真实适配器和其他车辆上的结果尚未验证

一次正常读取依次经过请求 TX、首帧 RX、流控 TX、连续帧 RX 和完整 UDS 应答. 程序输出原始帧和解码值, 原始帧可复算完整 payload 与总长度, 便于区分传输成功与映射适用性

0x2610 可作为同一 ECM 的初步对照读取, 使用独立事务. 0x2610 成功说明这条地址路径至少能完成该项读取; 0x2611 的支持情况和响应条件仍需单独核对

## 多帧响应与流控

已验证的 0x2611 正应答以 `10 42 62 26 11` 开头. `10 42` 属于 ISO-TP 首帧头, 声明完整 UDS payload 长度为 0x42, 即 66 字节; 其中 `62 26 11` 是三个 UDS 头字节, 后面有 63 字节 DID 数据

| 帧 | CAN ID | 数据格式 | 处理 |
| --- | --- | --- | --- |
| 请求 | 0x18DA10F1 | `03 22 26 11 55 55 55 55` | 发送单帧读取请求 |
| 首帧 FF | 0x18DAF110 | `10 42 62 26 11 D00 D01 D02` | 取得长度与前六字节 payload |
| 流控 FC | 0x18DA10F1 | `30 00 00 AA AA AA AA AA` | tester 允许 ECU 继续发送 |
| 连续帧 CF | 0x18DAF110 | `21 ...` 到 `29 ...` | 按序重组到声明长度 |

流控中的 0x30 表示 Continue To Send, Block Size 为 0 表示允许剩余连续帧连续传完, STmin 为 0 请求额外最小帧间隔为零. ECU 的实际发送间隔仍可更长, 协议字段含义参见 [Linux ISO-TP 文档](https://docs.kernel.org/networking/iso15765-2.html)

协议栈收到首帧后应立即自动发出 FC. 现有证据没有给出 ECU 可接受的硬性毫秒截止值; 旧说明中的“几毫秒内”属于实现建议, 时序样本中的间隔也仅描述该次事务

本次响应由首帧中的六字节 payload、八个完整连续帧各七字节, 以及最后一个连续帧中的四字节组成: `6 + 8 × 7 + 4 = 66`. 重组时检查连续帧序号, 并按声明长度截去最后的 padding

## 一笔已验证的四挡事务

下面是一笔严格重组后得到四挡的实车记录. 时间相对请求起点, 来源为主机时间戳; 这些数值可以用于比较帧的先后关系, ECU 的硬性响应限值仍属未知

| 相对时间 ms | 方向 | CAN ID | 八字节 CAN 数据 |
| ---: | --- | --- | --- |
| 0.000 | TX | 18DA10F1 | `03 22 26 11 55 55 55 55` |
| 10.100 | RX | 18DAF110 | `10 42 62 26 11 FF C0 00` |
| 10.209 | TX | 18DA10F1 | `30 00 00 AA AA AA AA AA` |
| 15.359 | RX | 18DAF110 | `21 00 0C 0F 7F C7 78 66` |
| 17.538 | RX | 18DAF110 | `22 80 7F 79 98 02 03 2E` |
| 19.628 | RX | 18DAF110 | `23 2D 01 04 02 71 04 9D` |
| 20.962 | RX | 18DAF110 | `24 1D DF 09 25 1F 34 1F` |
| 27.823 | RX | 18DAF110 | `25 40 02 ED 34 31 18 6B` |
| 28.954 | RX | 18DAF110 | `26 03 AC 01 F5 83 10 45` |
| 31.040 | RX | 18DAF110 | `27 45 0F 0F 22 22 32 03` |
| 34.926 | RX | 18DAF110 | `28 03 00 00 00 00 26 26` |
| 36.882 | RX | 18DAF110 | `29 00 00 00 00 55 55 55` |

最后一帧的四个 0x00 属于 payload, 三个 0x55 属于填充. 首帧到 FC 的主机时间差为 0.109 ms, 这只是本次记录中的观测值

## 从完整应答解码挡位

先验证 UDS 正应答头 `62 26 11` 和 66 字节总长度, 再剥离头部. 以下下标均从零开始, `payload` 指 ISO-TP 重组后的 UDS 字节串

| 对象 | 表达式 | 结果 |
| --- | --- | --- |
| DID 数据 | `data = payload[3:]` | 63 字节 |
| 挡位字段 | `gear = data[19]` | DID 数据的第 20 字节 |
| 等价偏移 | `gear = payload[22]` | UDS payload 的第 23 字节 |
| 本次示例 | `gear == 4` | 四挡 |

原始样本中, 挡位恰好位于 `23 2D 01 04 ...` 的第 4 字节. 实际解码仍以完整事务为单位, 单独截取一个 0x23 连续帧会丢失请求归属、序号和长度检查

| 字段值 | 已验证含义 |
| --- | --- |
| 0 | 空挡或离合状态 |
| 1–6 | 对应前进挡位 |
| 其他 | 保留原始值, 映射待确认 |

倒挡使用另一项数据的 `0x4007 data[11]` bit 1. 仅凭 0x2611 可以输出上述字段值, R 状态需要额外证据; ECU 内部如何生成挡位字段仍未确定

## 按最后一条有效证据排障

排障从原始时序中最后完成的一层继续. 请求已经进入本机发送路径、ECU 已返回首帧和应用已得到完整 payload, 分别对应不同的完成状态

| 观察 | 下一项检查 | 可确认的边界 |
| --- | --- | --- |
| 没有请求 TX | `start()` 或 `process()`, 接口名称和接口状态 | 软件入队与实际发送分开记录 |
| 有 TX, 完全没有 RX | IDE、CAN ID、500 kbit/s、接线、ON、接收过滤、ECU 版本 | 本机 echo 仍需 ECU 或独立监听证据补充 |
| 有 FF, 后续没有 CF | FC 的自动发送、时序、0x18DA10F1 和寻址模式 | ECU 已经开始应答 |
| 有 CF, 应用仍超时 | 连续帧序号、缺帧、声明长度、接收队列竞争 | 原始帧到完整 payload 的路径待核对 |
| 收到 `7F 22 xx` | 按 NRC 分类并保留原始字节 | ECU 已返回 UDS 负应答 |
| 完整应答长度不同 | 保留长度、payload、ECU 标定信息 | 使用与该长度匹配的字段定义 |
| 长度符合, 挡位异常 | 零起始偏移、完整事务归属、原始值 | 通信成功与字段映射分别检查 |

UDS 负应答以 `7F 22 NRC` 表示. 例如原始 CAN 单帧 `03 7F 22 31 55 55 55 55`, 重组后的 payload 为 `7F 22 31`

| NRC | 含义 | 处理 |
| --- | --- | --- |
| 0x31 | 请求超出范围 (Request Out Of Range) | 核对 DID 范围、ECU 支持性和会话条件 |
| 0x22 | 条件不满足 (Conditions Not Correct) | 记录当前点火与车辆条件 |
| 0x33 | 安全访问被拒绝 (Security Access Denied) | 记录访问被拒绝和原始应答, 支持条件待确认 |
| 0x78 | 响应待完成 (Response Pending) | 等待终态, 设置有界的总截止时间 |
| 其他 | 当前分类之外的负应答 | 保留 NRC 和完整事务 |

示例的初始应答等待上限为 1 s; 收到 NRC 78 (Response Pending) 后, 总截止时间固定为请求起始后 5 s. 这些是客户端示例的选择, ECU 的标准时限需要另行核对; 截止后停止轮询并保存所有已收帧

## 提交可复核的记录

有效的反馈同时包含车辆身份范围、接口状态和一笔完整事务. 原始数据足够时, 接收过滤、ISO-TP 重组和字段偏移可以分别复查

| 类别 | 保留内容 |
| --- | --- |
| 车辆 | 年款、市场、ECU 标定信息、原厂或改装状态 |
| 环境 | 适配器型号、固件、驱动、python-can 和 can-isotp 版本 |
| 条件 | 点火 ON 状态, 是否同时运行其他诊断应用 |
| 请求 | CAN ID、IDE、DLC、全部帧字节 |
| 时序 | TX、FF、FC、CF、NRC, 相对时间与时间戳来源 |
| 结果 | 声明长度、实际长度、完整 payload、原始挡位值 |
| 接口 | 测试前后错误统计和接口配置回读 |

公开分享前移除 VIN、设备序列号、绝对位置和绝对时间, 保留帧之间的相对时间. 对于尚无对方原始记录的失败, 结论保留为根因未确定

## 许可

文档与数据沿用项目 CC BY-SA 4.0, 示例代码沿用 MIT; 署名 Caldis, 许可全文见[文档许可](https://github.com/Caldis/fl5-can-signals/blob/master/LICENSE)与[代码许可](https://github.com/Caldis/fl5-can-signals/blob/master/LICENSE-CODE)
