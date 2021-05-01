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
