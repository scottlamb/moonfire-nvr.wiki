Reolink is a budget camera brand that is [not well-loved](https://ipcamtalk.com/threads/why-the-hate-for-reolink.44172/#post-406389) on the ipcamtalk.com forums.

# Reolink RLC-410, hardware version IPC_3816M

Not recommended! This model is [discontinued](https://www.reddit.com/r/reolinkcam/comments/kl7ac8/rlc422w_hw_ver_ipc_3816m_firmware_update/gh9qyzo/). As of 2021-04-29, the latest firmware is [v2.0.0.1441_19032101](https://support.reolink.com/hc/en-us/articles/360021715373-03-21-2019-Firmware-for-Reolink-IP-Cameras-IPC-3816M-), released 2019-03-21.

RTSP URLs:

*   main (aka "clear") stream: `rtsp://ip:554/h264Preview_01_main`
*   sub (aka "fluid") stream: `rtsp://ip:554/h264Preview_01_sub`


basic RTSP streaming support:

*   serious bug: RTSP sessions sometimes receive unexpected RTP data streams, even prior to authentication, as described [here](https://github.com/scottlamb/moonfire-nvr/issues/114#issuecomment-829847828).
*   common bug: RTP timestamps jump forward or backward when the clock is adjusted (periodically via SNTP). This violates [RFC 3550 section 5.1](https://tools.ietf.org/html/rfc3550#section-5.1), which says "The sampling instant MUST be derived from a clock that increments monotonically and linearly in time to allow synchronization and jitter calculations (see Section 6.4.1)". Currently Moonfire NVR drops the connection on backward time jumps.
*   minor bug: the RTSP implementation sends the `ssrc` as an attribute in the `PLAY` response's `RTP-Info` header, where it should be an attribute of the `SETUP` response's `Transport` header.
*   The sub stream is a very low resolution (640x352) which may be inadequate for good on-camera analytics.
*   has a gap of several seconds between video frames when transitioning between day and night (IR) mode.
*   sends RTCP Sender Reports but not the ONVIF RTP `0xABAC` timestamp extension.

Configuration:

*   Web UI: depends on Adobe Flash, which is [end-of-lifed](https://www.adobe.com/products/flashplayer/end-of-life.html). The preview and motion alert configuration are broken.
*   Desktop software: There's a desktop app for Windows and macOS which still works.
*   ONVIF: unsure if basic configuration works.

On-camera motion detection:

*   ONVIF/RTSP metadata streams: broken. `GetMetadataConfigurations` returns a SOAP fault with no debugging information.
*   ONVIF PullPoint stream: broken. `PullMessagesRequest` drops the HTTP connection without responding.
*   ONVIF / WS Base Notifications (callbacks): seems to work in limited testing. This is an [awkward API](http://community.geniusvision.net/platform/cprndr/ta/onvifimpfaq/entry-h.tt7i90tcrqic.html), though.
*   Reolink proprietary API: `/api.cgi?cmd=GetMdState` is a polling-based API. Untested but probably works.

# Reolink RLC-822A, hardware version IPC_523128M8MP

Not currently recommended. May improve with updated firmware.

Basic compatibility: the firmware this camera ships with (`v3.0.0.177_21012107`, as of 19 Aug 2021) doesn't support H.264 on the main stream, only H.265. [Browsers don't support H.265](https://caniuse.com/hevc), and so neither does Moonfire NVR (see [#33](https://github.com/scottlamb/moonfire-nvr/issues/33)). However, if you write to Reolink support, they will send you a beta firmware which uses H.264 on the main stream, and so Moonfire NVR can support it.

Future on-NVR analytics support: this planned feature will need a "Goldilocks" stream: high enough resolution to zoom in on a portion of the image and run an object detection model, low enough resolution and frame rate that the NVR machine can decode streams from all cameras in real time. This camera doesn't have one:

*   the "clear" stream is too expensive. The only resolution choices are 3840x2160, 2560x1440, or 2304x1296.
*   the "fluent" stream is too low-quality, at a fixed resolution of 640x360.

Ideally Reolink would support three configurable streams (as some other brands' cameras do):

*   a full-resolution, high-frame rate stream for forensics
*   a medium-resolution, low-frame rate (or temporal SVC-enabled) stream for on-NVR analytics. 1280x720 or 1920x1080 at 5 fps might be about right.
*   a low-resolution stream for mobile live streams.

# Other Reolink Information

A interesting page, [Hacking Reolink cameras for fun and profit](https://www.thirtythreeforty.net/posts/2020/05/hacking-reolink-cameras-for-fun-and-profit/), describe George Hilliard's "pwning" [owning] the operating system within a Reolink camera and then installing gstreamer to replace Reolink's server.  The RLC-410 and RLC-420 use the open source [Live555 Streaming Media Server](http://live555.com/) as the server within the camera.