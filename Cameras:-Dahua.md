**Note:** Moonfire NVR's author discourages buying Dahua cameras for ethical reasons. He believes that Dahua is [writing custom software](https://ipvm.com/reports/dahua-uyghur-warning) to support the [Uyghur genocide](https://en.wikipedia.org/wiki/Uyghur_genocide). Keep using any Dahua cameras you already own, but please don't buy more!

# Dahua IPC-HDW5231R-Z

This has been a popular model on the ipcamtalk.com forums since late 2016 (see [thread](https://ipcamtalk.com/threads/dahua-starlight-varifocal-turret-ipc-hdw5231r-z.14683/)), though as of 2019 there are some newer cameras to consider.

RTSP paths:
   * main stream: `/cam/realmonitor?channel=1&subtype=0`
   * sub stream: `/cam/realmonitor?channel=1&subtype=0`

Security: as with many cheap cameras, this one is hopelessly insecure. Moonfire NVR's author has it installed on a separate LAN segment such that the NVR can initiate TCP connections to the camera, but the camera can not initiate connections to the NVR, LAN, or Internet. See also the [Dahua Camera Best Practices](https://ipcamtalk.com/wiki/ip-cam-talk-cliff-notes/#dahua-camera-best-practices) on ipcamtalk.com.

Configuration:
*   Web UI:
    *   With recent firmware (see [this forum](https://ipcamtalk.com/forums/empiretech-andy.68/)), it works in a modern web browser.
    *   The model's original firmware didn't. Moonfire NVR's author for a while used a Windows 10 virtual machine with Internet Explorer and Dahua's ActiveX plugin.
   * Desktop software: Dahua's SmartPSS software appears to mostly work on macOS and Windows.
   * ONVIF: works in limited testing. Likely doesn't support all features of the camera, such as toggling "Smart Codec" mode.

Video encoding: Moonfire NVR supports the H.264H mode (not H.265 yet; see [issue #33](https://github.com/scottlamb/moonfire-nvr/issues/33)). "Smart Codec" appears to work correctly (see [issue #41](https://github.com/scottlamb/moonfire-nvr/issues/41)).

Audio encoding: Not yet supported—regardless of your settings, Moonfire NVR won't record audio. See [issue #34](https://github.com/scottlamb/moonfire-nvr/issues/34).

On-camera motion detection: In progress (see [issue #29](https://github.com/scottlamb/moonfire-nvr/issues/29)). There are various APIs for this:

  1. Dahua's proprietary API, described [here](https://www.telecamera.ru/bitrix/components/bitrix/forum.interface/show_file.php?fid=1022477&action=download). The experimental [camera-motion](https://github.com/scottlamb/moonfire-playground/tree/master/camera-motion) program uses this successfully, provided the camera has sufficiently new firmware.
        * Firmware 2.622.0000000.18.R doesn't work. It doesn't work for other NVRs either; see [this Synology forum thread](https://forum.synology.com/enu/viewtopic.php?t=131795).
        * [Firmware 2.622.0000000.31.R](https://ipcamtalk.com/threads/latest-new-20180813-firmware-for-dh_ipc-hx5x3x-rhea.31925/) works fine.
  2. ONVIF PullPoint API. Not recommended. This camera's support is buggy. In particular, as described in [this thread](https://ipcamtalk.com/threads/api-for-event-stream-such-as-motion-detection.36494/), the camera supports up to five active subscriptions. Each time a connection is abruptly lost (such as if the NVR machine loses power), one of these is "leaked" until a timeout frustratingly far in the future.
  3. ONVIF Basic Subscriptions. Untested. This is a poor API, as described [here](http://community.geniusvision.net/platform/cprndr/ta/onvifimpfaq/entry-h.tt7i90tcrqic.html).
  4. ONVIF/RTSP Metadata Streams. These appear to work on this camera, as described [here](https://stackoverflow.com/questions/54664094/vnd-onvif-metadata-setmetadataconfiguration-with-dahua-cameras). Moonfire NVR doesn't support configuring or using them. It might someday.