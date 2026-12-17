# PerfPowerServices high CPU — PowerLog retries memorystatus_control after EINVAL
# PerfPowerServices 持续高占用，PowerLog 读取进程列表失败后反复重试

> 🔗 **Track / 关注此问题:** [#37 — watch & discuss on GitHub](https://github.com/jizhi0v0/macos27-beta-issues/issues/37)

| | |
|---|---|
| **Status / 状态** | 🟡 Recurred on the release build. Trigger unknown. / 正式版再次复现，触发条件未知。 |
| **macOS** | 27.3 RC `26C60` (2026-12-15) · 27.3 `26C62` (2026-12-17) |
| **Component** | Apple PowerLog · PerfPowerServices · PowerlogLiteOperators |
| **Apple Feedback** | [FB25990948](https://feedbackassistant.apple.com/feedback/25990948) |

## 2026-12-17 · Release 26C62 / 正式版复发

At 14:02 both ProcessMonitor and Coalitions logged receipt of the SBC notification. Only ProcessMonitor logged receipt in the next four cycles. The CPU report recorded 90 CPU seconds in 122 seconds. At 16:22 the same daemon was at 132.8% CPU. Both queues below spent 1,207 of 1,207 samples in `PLProcessMetricsForIdleBand` during a 10-second sample.

14:02 两个组件均记录了 SBC 通知，随后四轮日志中仅见 ProcessMonitor 记录。系统报告显示 122 秒内消耗了 90 秒 CPU 时间。16:22 同一进程仍占用 132.8% CPU，10 秒采样中两条队列各有 1,207 个样本，全部命中上述统计函数。

At 16:43 the retained trace spanned 51.104 ms. Pairing events by thread yielded 146,070 complete calls after excluding one unmatched initial return. / 16:43 的追踪记录覆盖 51.104 毫秒，排除开头一条缺少入口的返回事件后，按线程配对得到 146,070 次完整调用。

| Queue / 队列 | Size query OK / 查询成功 | Read EINVAL / 读取失败 | Read OK / 读取成功 |
|---|---:|---:|---:|
| PLCoalitionAgent | 36,568 | 36,568 | 0 |
| PLPerformanceAgent | 36,467 | 36,467 | 0 |
| **Total** | **73,035** | **73,035** | **0** |

Every query returned 22,776 bytes. The trace did not show the buffer length supplied to the read, so the cause of EINVAL remains unknown. After SIGTERM the replacement showed 0% CPU at 19 seconds and again at 2 min 14 s. These checks preceded the next sampling cycle.

所有长度查询均返回 22,776 字节。追踪未显示读取时实际传入的缓冲区长度，无法确定 EINVAL 的原因。SIGTERM 后新进程在第 19 秒和第 2 分 14 秒均为 0% CPU，这两次检查尚未覆盖下一轮统计。

## 2026-12-15 · RC 26C60

### Symptom and timing / 症状与时间线

PerfPowerServices repeatedly showed 40–99% CPU in Activity Monitor terms (100% represents one logical CPU). The system CPU resource report recorded **90 CPU seconds over 144 seconds**. All 18 samples for this daemon passed through `PLProcessMetricsForIdleBand`.

系统在 14:28:44 记录了 SBC 周期统计通知，14:28:51 首次采到异常调用栈。15:16 的实时采样仍显示两个线程持续读取进程优先级列表。系统 CPU 超限报告中该进程的 18 个样本均命中同一统计路径。

### Diagnostic signature / 诊断特征

A 10-second sample showed both serial queues in the same read loop for all 1,522 samples per queue. / 10 秒实时采样中，两条队列各有 1,522 个样本，全部经过同一读取路径。

```text
PLCoalitionAgent → logCoalitionObjectMemory:withOSMetrics: → OverallMemoryUsage
PLPerformanceAgent → logEventPointSystemMemory:
    ↳ both → PLProcessMetricsForIdleBand → PLProcessPrioritiesRead
           → memorystatus_control
```

The first 5,000 matching kernel trace events covered ~66 ms. Pairing entry and return events by thread yielded 2,500 calls. / 按线程配对前 5,000 条匹配的内核事件，覆盖约 66 毫秒，共 2,500 次调用。

| Queue / 队列 | Size query OK / 查询长度成功 | Read EINVAL / 读取失败 | Read OK / 读取成功 |
|---|---:|---:|---:|
| PLCoalitionAgent | 852 | 852 | 0 |
| PLPerformanceAgent | 398 | 398 | 0 |
| **Total** | **1,250** | **1,250** | **0** |

Every data read returned `0x16` (decimal 22, `EINVAL`). On this build, `PLProcessPrioritiesRead` retries that error immediately with no retry limit. This explains the CPU use. The trace did not capture the fifth argument (supplied buffer length), so the reason for rejection remains unknown.

每次实际读取都返回 `EINVAL`，本版本的读取函数随即重新查询长度，没有退避或次数上限。查询结果为 28,536、28,584 或 28,608 字节，长度连续不变时也出现失败。追踪未记录实际传入的缓冲区长度，无法证明缓冲区不足、固定进程数阈值或某个应用触发了故障。

### Workaround and limits / 临时恢复与验证边界

Capture a sample before restarting if possible. Send SIGTERM only to the verified PerfPowerServices PID. In this incident launchd started a replacement at 15:48:58 without a reboot. Both ProcessMonitor and Coalitions logged receipt of the next SBC notification at 16:19:57. By 16:20:08 the replacement had used **17.98 CPU seconds in 31 min 10 s** and showed 0% CPU.

建议先保留异常采样，确认当前 PerfPowerServices 的 PID 后用 `sudo kill -TERM <PID>` 结束该实例。本次系统自动拉起新进程，下一轮统计通知后未见持续高占用。未再次追踪系统调用，无法确认每次读取的返回值。

The workload changed between observations. The trace implied 1,189–1,192 list entries. After restart the simulator was absent and a later process count was about 900. These counts come from different sources. A matched-load retest is still needed.

重启前后的负载不同，模拟器已退出，进程数量也下降了。下次复现时应对照相近负载下重启前后的调用返回值，并观察下一轮周期统计。当前只验证了本次恢复，尚无稳定复现步骤。
