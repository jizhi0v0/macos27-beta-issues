Filed 2026-12-15 as [FB25990948](https://feedbackassistant.apple.com/feedback/25990948) · macOS → System Slow / Unresponsive · No attachments on initial submission.

# Title

PerfPowerServices high CPU when PowerLog retries memorystatus_control after EINVAL

# Description

On macOS 27.3 RC (26C60), PerfPowerServices sustained roughly 40–99% CPU in Activity Monitor terms. A CPU resource report recorded 90 CPU seconds in 144 seconds. I observed one incident during normal use. I don't have a deterministic trigger.

## How to identify the issue

1. Monitor PerfPowerServices across a PowerLog sampling interval. The first matching CPU sample in this incident came seven seconds after the “Received SBC notification!” messages from Coalitions and ProcessMonitor.
2. If CPU stays high, sample PerfPowerServices for 10 seconds and inspect the PLCoalitionAgent and PLPerformanceAgent queues.
3. Trace BSC_memorystatus_control for that process and pair entry and return events by thread. Compare size queries (null buffer) with data reads (non-null buffer).

## Actual results

Both queues stayed in PLProcessMetricsForIdleBand → PLProcessPrioritiesRead for all 1,522 samples per queue. The callers were PLCoalitionAgent logCoalitionObjectMemory:withOSMetrics: via OverallMemoryUsage, and PLPerformanceAgent logEventPointSystemMemory:.

The first 5,000 matching trace events covered about 66 ms. All 1,250 size queries succeeded. All 1,250 data reads returned EINVAL (0x16), followed by immediate retries. PLCoalitionAgent accounted for 852 failed reads and PLPerformanceAgent for 398. No read succeeded in the captured window.

Reported sizes were 28,536, 28,584 and 28,608 bytes. Reads failed even across repeated identical size results. The trace did not expose the supplied buffer length, so the reason for EINVAL is unknown. Historical microstackshots showed the same hot path intermittently over about 80 minutes.

## Expected results

The read should succeed or the sampling pass should end after bounded retries. Please investigate why the data read returns EINVAL and consider backing off or skipping that sample when the error persists.

## Recovery

After SIGTERM and automatic relaunch by launchd, both components received the next periodic notification. CPU returned to idle with 17.98 CPU seconds accumulated over 31 minutes 10 seconds. The workload had changed, so this does not isolate the trigger. No post-restart syscall trace was taken. The final 26C62 build has not been tested.

## Follow-up submitted 2026-12-17 · FB25990948

Attachment: `FB25990948-followup.zip` (timeline, per-queue counts and sanitized CSV). The raw sysdiagnose was not submitted.

Reproduced on macOS 27.3 release (26C62) on Dec 17, 2026. The same PerfPowerServices instance was still at 132.8% CPU more than two hours after the 14:02 SBC notification. A 10-second sample showed both PLCoalitionAgent and PLPerformanceAgent in PLProcessMetricsForIdleBand for 1,207 of 1,207 samples each.

A separate 51.104 ms ktrace window captured 146,070 complete memorystatus_control calls. All 73,035 size queries returned 22,776 bytes. All 73,035 non-null-buffer reads failed with EINVAL. The supplied buffer length was not visible in the trace. The trigger remains unknown. After SIGTERM, the replacement process showed 0% CPU at 19 seconds; longer-term recovery is unverified.

The attached ZIP contains a timeline, per-queue counts and a sanitized CSV of all paired calls. Please investigate the repeated read failure and consider bounding retries so both queues can resume work.
