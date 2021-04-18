# Amcrest IP2M-841

Both main and sub streams work with [moonfire-nvr](https://github.com/scottlamb/moonfire-nvr) on the RTSP URIs streams specified below.

> It was tested on IP2M-841B model, with recording only and no audio.

Amcrest makes the user manual and technical specifications for IP2M-841 model family available at the following URLs:

   * [User Manual](https://support.amcrest.com/hc/en-us/articles/360001642072-User-Manual-IP2M-841-)

   * [Technical Specifications](https://support.amcrest.com/hc/en-us/articles/360001642092-Technical-Specifications-IP2M-841-)

RTSP URIs:
   * main stream: `rtsp://<ip>:<port>/cam/realmonitor?channel=1&subtype=0` (eg: `rtsp://192.168.254.10:554/cam/realmonitor?channel=1&subtype=0`).

   * sub stream: `rtsp://<ip>:<port>/cam/realmonitor?channel=1&subtype=1` (eg: `rtsp://192.168.254.10:554/cam/realmonitor?channel=1&subtype=1`).
