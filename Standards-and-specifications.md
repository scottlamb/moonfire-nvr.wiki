Moonfire NVR implements or uses various standards. They can be hard to track down. Here are a few links.

# Multimedia container formats

*   `.mp4`: ISO/IEC 14496-12:2015 is available as a [zip file](https://standards.iso.org/ittf/PubliclyAvailableStandards/c068960_ISO_IEC_14496-12_2015.zip) that was once linked from ISO's publicly available standards page. (See this [archive.org copy](https://standards.iso.org/ittf/PubliclyAvailableStandards/) of that page.) [server/src/mp4.rs](https://github.com/scottlamb/moonfire-nvr/blob/master/server/src/mp4.rs) likely won't make any sense without at least skimming this standard.

# Video codecs

Moonfire NVR mostly avoids knowing too much about video codecs. It doesn't encode video. Decoding uses ffmpeg's libavcodec and is only necessary for (in-development) on-NVR video analytics. However, it needs some understanding of these standards to properly place the encoded video frames into the container format and to describe features of the video such as its dimensions.

*   H.264
    *   ISO/IEC 14496-10:2014 is available as a [zip file](https://standards.iso.org/ittf/PubliclyAvailableStandards/c066069_ISO_IEC_14496-10_2014.zip) on ISO's [publicly available standards page](https://standards.iso.org/ittf/PubliclyAvailableStandards/) page. Parts of this help understand [server/src/h264.rs](https://github.com/scottlamb/moonfire-nvr/blob/master/server/src/h264.rs).
    *   ISO/IEC 14496-15 describes how H.264 is encoded into `.mp4` files. I can't find a free, legal copy of the published standard. However, [this working draft](https://www.itscj.ipsj.or.jp/sc29/open/29view/29n12786t.doc) is likely nearly identical to one. There's a summary of the most important parts and some other relevant links on [this blog post](http://neurocline.github.io/dev/2016/07/28/video-and-containers.html).
*   H.265: free download from [T-REC-H.265](https://www.itu.int/rec/T-REC-H.265) on ITU's website. Not yet implemented; see [#33](https://github.com/scottlamb/moonfire-nvr/issues/33).

# Audio codecs

TODO

# ONVIF camera standards

ONVIF is the main standards body for IP security cameras. The full text of their standards and supporting WSDL/XSD files are linked from their [Network Interface Specifications page](https://www.onvif.org/profiles/specifications/).

These specifications have information that would be helpful in implementing many features:

*   camera discovery, as in finding all cameras on a network segment.
*   automatically learning cameras' RTSP stream URIs.
*   consuming on-camera video analytics and audio analytics. (The `vnd.onvif.metadata` RTSP stream appears to be the most well-supported way to do this.)
*   configuring the cameras from the Moonfire NVR UI, including video/audio configuration and analytics.

# RTSP streaming standards

*   [RFC 2326](https://datatracker.ietf.org/doc/html/rfc2326) defines RTSP/1.0, the version used by ONVIF IP cameras. It's defined in terms of other protocols, including SDP and RTP.
*   [RFC 3550](https://datatracker.ietf.org/doc/html/rfc3550) defines RTP.
*   [RFC 8866](https://datatracker.ietf.org/doc/html/rfc8866) defines SDP.
*   [RFC 6184](https://datatracker.ietf.org/doc/html/rfc6184) defines the payload format for H.264 over RTP.
*   [RFC 3640](https://datatracker.ietf.org/doc/html/rfc3640) defines the payload format for AAC over RTP. (It also defines the payload format for the older mp4 video format. This is different from H.264, and no one uses it anymore.)