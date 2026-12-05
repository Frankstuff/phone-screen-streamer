# Public API route to a first USB iPhone screen frame

Research resolution for [Verify the public API path to a first iPhone screen frame](https://github.com/Frankstuff/phone-screen-streamer/issues/2), 2026-12-04.

**Decision:** Try macOS AVFoundation capture, preceded by CoreMediaIO screen-device discovery configuration. Select the phone's screen source explicitly, attach `AVCaptureVideoDataOutput`, and display a received image. This is a public-API experiment with historical Apple support, not a claim that the particular phone/OS combination works. No capture session or app was implemented for this research. The session's environment check found no USB-connected phone.

## Evidence and its limits

Apple's WWDC2014 presentation describes iOS screen devices as CoreMediaIO DAL devices and demonstrates setting `kCMIOHardwarePropertyAllowScreenCaptureDevices` on the system object. This is direct historical evidence for the intended API route. The original session webpage now redirects to the conference index; Apple's [original slides remain available, especially PDF pages 23–28](https://devstreaming-cdn.apple.com/videos/wwdc/2014/508xxfvaehrll14/508/508_camera_capture_manual_controls.pdf#page=23). Apple's [QuickTime Player guide](https://support.apple.com/en-gb/guide/quicktime-player/qtp356b55534/mac) still describes capturing the contents of a connected iPhone through New Movie Recording. That confirms a current Apple product workflow, not a guarantee that every third-party capture configuration behaves identically.

The [screen-device property remains publicly documented](https://developer.apple.com/documentation/coremediaio/kcmiohardwarepropertyallowscreencapturedevices) and declared in the installed SDK. Its current header describes a `UInt32`: `1` exposes screen devices to the process, `0` ignores them, and **the documented default is now `1`**. The separate wireless property defaults to `0`. Do not repeat the historical opt-in requirement as proof that today's wired default is zero. Read the runtime value and explicitly request `1`, logging all results. Leave the wireless property unchanged for the USB experiment. [SDK-A]

The sources reviewed do not provide a current compatibility matrix for stock iPhone screen capture, a guaranteed discovery delay, or an explicit modern promise that every screen source reports `.external` plus `.muxed`. That combination is the first discovery hypothesis; broaden the inventory before interpreting an empty result. No private MobileDevice/CoreDevice calls, DAL installation, or security-setting changes are part of this proposal.

## Discovery, identity, and readiness

On `kCMIOObjectSystemObject`, use a `CMIOObjectPropertyAddress` with selector `kCMIOHardwarePropertyAllowScreenCaptureDevices`, global scope, and `kCMIOObjectPropertyElementMain`. Check property existence and settability, read its `UInt32`, then use `CMIOObjectSetPropertyData` with a four-byte value of `1`. Record errors and later readback. `Main` replaces the deprecated `Master` spelling shown in the old slides. These are public APIs. [SDK-A, SDK-B; [setter reference](https://developer.apple.com/documentation/coremediaio/cmioobjectsetpropertydata(_:_:_:_:_:_:))]

Treat this as asynchronous discovery. The CoreMediaIO header explicitly says property changes can complete asynchronously; a successful setter is not proof that a device has appeared. Register listeners before changing configuration. Retain the `AVCaptureDevice.DiscoverySession`, observe its `devices` array, and record connected/disconnected notifications. Optionally also observe `kCMIOHardwarePropertyDevices` for diagnostics. Keep the run loop and observation queues alive. Use a bounded, reported test window, for example 15 seconds after connection/unlock/trust; that duration is an experiment choice, not an Apple readiness contract. [SDK-B; [discovery documentation](https://developer.apple.com/documentation/avfoundation/avcapturedevice/discoverysession)]

The first focused query is `deviceTypes: [.external], mediaType: .muxed, position: .unspecified`. Also inventory `.external` with `mediaType: nil`, logging `hasMediaType(.video)`, `.audio`, and `.muxed`. `nil` permits any media type. `.muxed` describes combined media; it is neither a screen-identity guarantee nor a pixel format. Do not accept only the first device or the default camera. [SDK-C; [discovery initializer](https://developer.apple.com/documentation/avfoundation/avcapturedevice/discoverysession/init(devicetypes:mediatype:position:)); [muxed media](https://developer.apple.com/documentation/avfoundation/avmediatype/muxed)]

**Continuity Camera is the iPhone's rear camera, not its screen.** It can also connect through USB, so a cable and an iPhone-looking name are insufficient identification. Log `uniqueID`, `localizedName`, `modelID`, `deviceType`, `transportType`, and `isContinuityCamera`; reject Continuity Camera candidates for this test. A separate diagnostic inventory may include `.continuityCamera` and `.builtInWideAngleCamera`. `NSCameraUseContinuityCameraDeviceType = true` opts into the distinct type; without it the current header says Continuity Camera may report the built-in wide-angle type. This key does not enable iPhone screen capture. Names and model strings are diagnostics, not a stable screen-selection contract. [SDK-C; [Apple's Continuity Camera explanation](https://developer.apple.com/documentation/avfoundation/supporting-continuity-camera-in-your-macos-app); [identity property](https://developer.apple.com/documentation/avfoundation/avcapturedevice/iscontinuitycamera)]

## Runtime and privacy configuration

The observed runtime is **macOS 15.7.3 arm64**, with Xcode 26.0.1, Swift 6.2, and the macOS 26.0 SDK. SDK presence does not make macOS 26-only APIs callable on macOS 15.

| API used by the proposal | Minimum macOS in inspected SDK/docs |
| --- | --- |
| CoreMediaIO property access functions | 10.7 |
| `AVCaptureDevice.DiscoverySession` | 10.15 |
| `.external`, `.continuityCamera` | 14.0 |
| `isContinuityCamera` | 13.0 |
| capture authorization methods | 10.14 |
| `AVCaptureSession`, device input, video data output | 10.7 |

All are usable at this runtime's API availability level. `.externalUnknown` is the deprecated synonym of `.external` from macOS 14. Build with a deployment target that includes macOS 15 and avoid adding unguarded macOS 26-only conveniences. Availability does not establish device support. [SDK-B–D; [external device type](https://developer.apple.com/documentation/avfoundation/avcapturedevice/devicetype-swift.struct/external)]

Use a normal Mac app bundle with a clear `NSCameraUsageDescription`; enable the Camera entitlement under App Sandbox/Hardened Runtime as applicable. Check `.video` authorization and request it if undetermined before capture. **Never request authorization for `.muxed`: the API accepts only `.video` and `.audio`, and other types raise an exception.** If opening the muxed source requires an audio path, provide `NSMicrophoneUsageDescription`, the appropriate audio resource entitlement, and audio authorization too. Prepare the diagnostic bundle for that possibility, but add only a video output and record the actual prompts/statuses. The general Apple privacy documentation does not conclusively specify the exact TCC behavior of this USB screen source on this runtime; do not silently substitute a Mac Screen Recording permission requirement. [SDK-C; [capture authorization](https://developer.apple.com/documentation/avfoundation/requesting-authorization-to-capture-and-save-media); [Camera entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.device.camera)]

## Smallest proposed hardware proof

1. Connect one stock iPhone using a data-capable USB cable. Record model, iOS version, cable/port, lock state, Finder visibility, and trust state. Unlock and complete Apple's [Trust This Computer flow](https://support.apple.com/en-us/109054) when prompted. Put distinctive, non-sensitive content on screen.
2. Run the observed discovery procedure above. Record timestamped initial inventory, property checks/readback, notifications, and inventory after unlock/trust. Select the intended candidate explicitly by its observed identity.
3. On a serial capture queue, create `AVCaptureDeviceInput(device:)`, record input ports and errors, and add it to an `AVCaptureSession` only after `canAddInput`. Add one `AVCaptureVideoDataOutput` after `canAddOutput`. Use a supported session preset and retain the session/delegate. Attach an efficient delegate on a serial callback queue; record the resulting video connection. Apple's [capture setup](https://developer.apple.com/documentation/avfoundation/capture-setup) documents this input–session–output structure.
4. Set `videoSettings = nil` to request a default uncompressed format, then log negotiated settings. An empty dictionary means device-native samples, which may be compressed and lack an image buffer. Avoid unnecessary fixed dimensions or BGRA conversion for this proof. Start the session off the main thread: [`startRunning()` blocks](https://developer.apple.com/documentation/avfoundation/avcapturesession/startrunning()). Observe runtime errors and interruptions. [SDK-D; [output settings](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutput/videosettings)]
5. In `captureOutput(_:didOutput:from:)`, log sample validity/readiness, format subtype, dimensions, PTS, host receipt time, and whether `CMSampleBufferGetImageBuffer` returns a pixel buffer. Convert that buffer to a displayable image and present it on the main thread. No movie writer or companion iPhone app is needed by this proposed graph. [Apple's video-data output API](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutput)

**Pass:** a person recognizes the actual phone-screen content in the received Mac image, deliberately changes that content, and recognizes the corresponding change in a later received image. Record both observations and the selected device identity. A running session, device name, camera image, black buffer, or single stale screenshot does not pass. This establishes a first-frame route, not preview latency, source frame rate, or acceptable live-preview behavior.

## What failure establishes

An empty immediate query rules out little: readiness, filtering, trust, permissions, and transport remain possible causes. An empty broad inventory after the reported test window establishes only that this attempt did not expose a candidate. Input/output errors or missing pixel buffers localize a different failure than discovery; preserve full error domains/codes and negotiated formats.

Use QuickTime's connected-device workflow as a separate control if needed, then close its capture window before retrying to avoid device contention. QuickTime success alongside app failure points toward discovery/configuration differences; it does not prove the app's API graph works. Failure in both leaves phone/cable/trust/OS compatibility unresolved. A confirmed screen source with no frames warrants a narrower capture investigation. None of these outcomes alone proves that public capture is impossible. The phone's actual enumeration, audio-consent behavior, formats, and first recognizable frame remain hardware unknowns.

## Installed public-header evidence

Inspected under `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.sdk/System/Library/Frameworks/` (the SDK returned by `xcrun --sdk macosx --show-sdk-path`):

- **SDK-A:** `CoreMediaIO.framework/Headers/CMIOHardwareSystem.h`, lines 72–123: system scope, device list, screen/wireless property semantics and defaults.
- **SDK-B:** `CoreMediaIO.framework/Headers/CMIOHardwareObject.h`, lines 15–24, 179–195, 269–374: asynchronous changes, main element, property checks/access and availability.
- **SDK-C:** `AVFoundation.framework/Headers/AVCaptureDevice.h`, lines 473–599, 2020–2055, 2539–2547, 2838–2870: device types, Continuity classification, authorization media restrictions, discovery filters and observation.
- **SDK-D:** `AVFoundation.framework/Headers/AVCaptureInput.h`, lines 188–220, and `AVCaptureVideoDataOutput.h`, lines 22–90, 293–312: opening devices, output availability, serial delivery, decoding settings and sample buffers.
