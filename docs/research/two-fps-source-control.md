# Determine what a two-fps request can prove

Research for [Determine what a two-fps request can prove](https://github.com/Frankstuff/phone-screen-streamer/issues/4), 2026-12-04. Target: the actual screen of one USB-connected stock iPhone, using public native macOS Swift APIs, without a companion phone app. The reported symptom is steady preview latency. The case record identifies macOS 15.7.3 arm64, Xcode 26.0.1, Swift 6.2 and SDK 26, with no iPhone currently detected. This investigation read documentation and SDK headers; it performed no capture, application implementation, or hardware test.

## Decision

Public macOS AVFoundation APIs provide a **device-level frame-duration request**, conditional on the selected device format. They do not establish that this iPhone screen source supports two fps. Discover its actual advertised ranges before attempting the request. Apple’s camera examples demonstrate generic API usage, not iPhone screen-source compatibility. [Apple: capture formats](https://developer.apple.com/documentation/avfoundation/capture-device-formats)

Report three separate outcomes: **configuration accepted and retained**, **received frame cadence changed**, and **phone production/USB transmission changed**. The first two can be investigated through the APIs below. Neither entails the third. The reviewed interfaces expose no screen-producer frame counter or per-frame USB accounting, so a public-API capture test cannot conclusively establish the third outcome.

## Controls and platform boundaries

| Control | Relevant meaning and availability |
| --- | --- |
| `AVCaptureDevice.activeVideoMinFrameDuration` | Public on macOS 10.7+. A minimum duration of `CMTime(value: 1, timescale: 2)` requests a maximum rate of two fps, if the active format supports it. [Apple](https://developer.apple.com/documentation/avfoundation/avcapturedevice/activevideominframeduration) |
| `activeVideoMaxFrameDuration` | Public on macOS 10.9+. Maximum duration is the inverse of minimum rate. Setting both durations to one half second requests equal bounds; it is not a measurement of screen production. [Apple](https://developer.apple.com/documentation/avfoundation/avcapturedevice/activevideomaxframeduration) |
| `AVCaptureConnection.videoMinFrameDuration` | Public on macOS 10.7+, gated by `isVideoMinFrameDurationSupported`. This limits an output connection; `videoMaxFrameDuration` and its support flag are also available on macOS 10.9+. SDK comments explicitly permit different connection output rates on macOS. Their deprecation annotations concern iOS/Mac Catalyst, not macOS. Treat this as output throttling, not proof of phone-side control. [Apple: minimum](https://developer.apple.com/documentation/avfoundation/avcaptureconnection/videominframeduration), [support flag](https://developer.apple.com/documentation/avfoundation/avcaptureconnection/isvideominframedurationsupported); SDK evidence below. |
| `AVCaptureVideoDataOutput.minFrameDuration` | Unavailable on macOS in SDK 26; the older iOS property is deprecated. Do not copy it from old examples into native Mac Swift code. [Apple availability metadata](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutput/minframeduration.md) |
| `AVCaptureDeviceInput.videoMinFrameDurationOverride` | Unavailable on macOS; it is not a native-Mac resource-saving alternative. [Apple](https://developer.apple.com/documentation/avfoundation/avcapturedeviceinput/videominframedurationoverride); SDK evidence below. |
| `AVCaptureDeviceInput.activeLockedVideoFrameDuration` | Requires macOS 26 and actual support checks. Its stronger contract concerns precise device-input delivery. It cannot be used on the observed macOS 15.7.3 runtime merely because SDK 26 declares it; no evidence establishes support by an iPhone screen input. [Apple](https://developer.apple.com/documentation/avfoundation/avcapturedeviceinput/activelockedvideoframeduration) |

The online connection minimum-duration discussion currently calls the inverse a *minimum* rate. The SDK says maximum rate, consistent with the mathematics: a lower bound on frame spacing is an upper bound on frequency.

## Validating and retaining a request

Enumerate `formats`, record the selected `activeFormat`, dimensions/subtype, and every `videoSupportedFrameRateRanges` entry. `AVFrameRateRange` supplies both rate bounds and exact `CMTime` duration bounds. Require the numeric half-second duration to lie within an advertised range, using time comparisons rather than rounded fps strings. An empty range list or a minimum supported rate above two makes the requested setting unsupported for that format. Changing resolution/format to obtain support requires its own matched baseline. [Apple: ranges](https://developer.apple.com/documentation/avfoundation/avframeraterange)

Serialize session configuration. Use `beginConfiguration`, acquire `lockForConfiguration`, recheck the chosen format/ranges, apply the supported format and duration pair, release the lock, and balance `commitConfiguration`, including on a lock failure. Preserve `minimum duration ≤ maximum duration`. Do not call `startRunning` or `stopRunning` inside an uncommitted configuration block. Apple documents batching the format and both durations together; the SDK documents the start/stop exception. [Apple: active format](https://developer.apple.com/documentation/avfoundation/avcapturedevice/activeformat), [atomic configuration](https://developer.apple.com/documentation/avfoundation/avcapturesession/beginconfiguration())

Unsupported duration setters raise `NSInvalidArgumentException`; missing device locks raise `NSGenericException` in the SDK. A failed lock is a throwing Swift error, but ordinary Swift `do/catch` does not safely catch Objective-C setter exceptions. Preflight instead of probing unsupported values. [Apple: locking](https://developer.apple.com/documentation/avfoundation/avcapturedevice/lockforconfiguration()), [Cocoa errors versus exceptions](https://developer.apple.com/documentation/swift/handling-cocoa-errors-in-swift)

Also inspect automatic frame-rate state where available. On macOS 15+, setting either duration while `isAutoVideoFrameRateEnabled` is true raises an exception. Do not blindly set camera-related properties on the screen device; check support before a supported configuration change. [Apple: automatic frame rate](https://developer.apple.com/documentation/avfoundation/avcapturedevice/isautovideoframerateenabled)

Read back the active format and durations after commit, after start, and during measurement; observe changes. macOS sessions can automatically reconfigure formats. Preset changes can reset durations. A transient successful assignment followed by a reset does not qualify as a retained request. [Apple: macOS format behavior](https://developer.apple.com/documentation/avfoundation/capture-device-formats), [duration resets](https://developer.apple.com/documentation/avfoundation/avcapturedevice/activevideominframeduration)

## Dropping and measurement boundaries

`alwaysDiscardsLateVideoFrames`, available on macOS, defaults to true. It drops frames when the callback queue cannot keep up. Apple’s TN2445 describes a one-frame queue at the end of processing that avoids accumulating additional backlog there; it does not promise to remove upstream or rendering delay. Keep this setting constant and callbacks lightweight. [Apple: property](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutput/alwaysdiscardslatevideoframes), [TN2445](https://developer.apple.com/library/archive/technotes/tn2445/_index.html)

Log `captureOutput(_:didDrop:from:)` timestamps and available attachments. Dropped buffers carry metadata, not image data. Reasons include late processing, exhausted buffers, and discontinuity; the last can represent an unknown number of lost frames. The current web documentation describes reason attachments generally, while the installed output header qualifies their inclusion with “On iOS.” CoreMedia declares the reason keys on macOS. Record missing reasons explicitly; neither missing reasons nor zero drop callbacks proves zero losses elsewhere. [Apple: drop callback](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutputsamplebufferdelegate/captureoutput(_:diddrop:from:)); SDK evidence below.

## Proposed controlled hardware test

This is a future experiment, not a result. First obtain a recognizable frame and verify that the selected input shows the phone’s screen. Play the same pre-made video containing changing numbered frames and motion in a stock phone app, with a rate well above two fps. Include several visible irregular events so static content or periodic aliasing cannot explain repeated frames. No installed companion app is needed.

Keep device, cable, orientation, content, format, output pixel format, renderer, audio state, and other capture consumers fixed. Measure equal windows, for example 60 seconds after settling, repeat them, and restore/read back the baseline between conditions:

| Condition | Intervention |
| --- | --- |
| A: baseline | Original supported device settings; no connection cap or deliberate application discarding. |
| B: device request | If supported, set both device durations to one half second. Leave connection/output handling unchanged. Otherwise record the advertised limitation and skip this condition. |
| C: local discard | Restore A; log every callback first, then select the newest available frame for presentation every half second. Avoid a FIFO backlog or blocking the capture queue. |
| D: optional output cap | Restore A; when its support flag permits, set only the connection minimum duration to one half second. Keep this result separate from B. |

Before any deliberate discarding, record per-callback monotonic arrival time, sequence number, PTS, duration/validity, format changes, and an inexpensive content identifier. Separately record application discard counts, renderer submission and presentation observations, drop callbacks, session errors, and configuration readbacks. Report arrival-interval and PTS-interval distributions, including long gaps and bursts, not only mean fps. Hashing or image inspection must not itself overload the callback queue.

Capture timestamps use the session’s `synchronizationClock`. Convert between known clock domains before comparing PTS with host arrival time; log unavailable mappings. A sample PTS is not documented here as the instant the iPhone panel visibly changed. [Apple: synchronization clock](https://developer.apple.com/documentation/avfoundation/avcapturesession/synchronizationclock)

For preview latency, independently film the physical phone screen and Mac preview together at adequate frame rate, or use an equivalent synchronized optical measurement. Match the visible event/frame identifiers. Report measurement resolution and repeated-event latency distribution. This observes the definition in the project glossary without assuming synchronized phone/Mac wall clocks.

## Interpretation rules

- **Accepted/readback half second:** AVFoundation retained the requested configuration for this input and trial. It does not locate the implementation inside the phone, USB path, or Mac capture stack.
- **Approximately two callbacks per second:** reduced received frame rate at the application capture boundary. PTS spacing can characterize that delivered stream; unreported upstream discarding remains possible.
- **A-like callbacks in C, two presented frames per second:** directly demonstrates local frame discarding. D demonstrates output-connection limiting if observed, not source frame-rate support.
- **Duplicate hashes or numbered frames:** evidence about delivered content only. They do not count producer frames or USB transfers. Lower CPU use can result solely from less Mac-side work.
- **Lower aggregate USB bytes:** evidence of less measured traffic, not necessarily fewer screen frames; compression, frame sizes, audio and other device traffic are confounders. Protocol-aware observation that identifies complete screen-frame transfers could establish transmitted frame cadence, but still not how many frames the phone produced before discarding. No such observation was performed, and it is not exposed by the reviewed capture APIs.

The decisive test within scope is therefore whether B is supported, stays configured, changes delivered cadence, and improves or worsens optically measured preview latency relative to A and C. **Actual phone production remains unknown without producer-side evidence; actual screen-frame transmission remains unknown without suitable transport evidence.** Do not relabel either as proven because B differs from C.

Two fps also introduces a 500 ms sampling/presentation period. Under ideal periodic sampling and uniformly timed changes, waiting for the next sample alone is 0–500 ms, averaging 250 ms; these are mathematical consequences, not measurements. A held preview ages between updates. Lowering load may reduce queue delay, yet slower sampling can worsen freshness or miss brief events. Measure both effects rather than treating two fps as a latency fix.

## SDK evidence

Inspected Apple’s installed SDK 26 public headers under `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/System/Library/Frameworks/`:

- `AVFoundation.framework/Headers/AVCaptureDevice.h`: lines 285–404, 3008–3066 and 3199–3206 (ranges, setters, exceptions, availability).
- `AVFoundation.framework/Headers/AVCaptureSession.h`: lines 482–499 and 1152–1198 (atomic changes and macOS connection controls).
- `AVFoundation.framework/Headers/AVCaptureVideoDataOutput.h`: lines 227–244 and 315–329 (unavailable old property, late frames, drop callback caveat).
- `AVFoundation.framework/Headers/AVCaptureInput.h`: lines 274–307 (unavailable override and macOS 26 locked duration).
- `CoreMedia.framework/Headers/CMSampleBuffer.h`: lines 1736–1786 (drop reason keys and discontinuity semantics).

These platform declarations refine the linked Apple documentation. No device formats, successful setter/readback, callback rates, USB traffic, or latency values were observed in this research.
