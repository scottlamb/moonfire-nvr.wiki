# Cameras: Dahua

## Dahua IPC-HDW5231R-Z

This is a popular model on the ipcamtalk.com forums (see [thread](https://ipcamtalk.com/threads/dahua-starlight-varifocal-turret-ipc-hdw5231r-z.14683/)).

RTSP paths:
   * main stream: `/cam/realmonitor?channel=1&subtype=0`
   * sub stream: `/cam/realmonitor?channel=1&subtype=0`

Video encoding: Moonfire NVR supports the H.264H mode (not H.265 yet; see [issue #33](https://github.com/scottlamb/moonfire-nvr/issues/33)). "Smart Codec" appears to work correctly (see [issue #41](https://github.com/scottlamb/moonfire-nvr/issues/41)).

Audio encoding: Not yet supported—regardless of your settings, Moonfire NVR won't record audio. See [issue #34](https://github.com/scottlamb/moonfire-nvr/issues/34).

Motion detection: In progress (see [issue #29](https://github.com/scottlamb/moonfire-nvr/issues/29)). There are various APIs for this:

  1. Dahua's proprietary API, described [here](https://www.telecamera.ru/bitrix/components/bitrix/forum.interface/show_file.php?fid=1022477&action=download). The experimental [camera-motion](https://github.com/scottlamb/moonfire-playground/tree/master/camera-motion) program uses this successfully.
  2. ONVIF PullPoint API. Not recommended. This camera's support is buggy. In particular, as described in [this thread](https://ipcamtalk.com/threads/api-for-event-stream-such-as-motion-detection.36494/), the camera supports up to five active subscriptions. Each time a connection is abruptly lost (such as if the NVR machine loses power), one of these is "leaked" until a timeout frustratingly far in the future.
  3. ONVIF Basic Subscriptions. Not tried. This is a poor API, as described [here](http://community.geniusvision.net/platform/cprndr/ta/onvifimpfaq/entry-h.tt7i90tcrqic.html).
  4. ONVIF/RTSP Metadata Streams. These appear to work on this camera, as described [here](https://stackoverflow.com/questions/54664094/vnd-onvif-metadata-setmetadataconfiguration-with-dahua-cameras). Moonfire NVR doesn't support configuring or using them. It might someday.