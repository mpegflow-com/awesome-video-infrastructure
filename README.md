# Awesome Video Infrastructure [![Awesome](https://cdn.jsdelivr.net/gh/sindresorhus/awesome@d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

> A curated list of resources for engineers building video infrastructure — codecs, streaming protocols, packagers, players, observability, testing, and the people who do this for a living.

Maintained by [MpegFlow](https://www.mpegflow.com). Vendor-neutral on purpose: a list that hides competitors is a list that's lying to you. Open a PR if we missed something good.

## Contents

- [Codecs & encoding libraries](#codecs--encoding-libraries)
- [Streaming protocols](#streaming-protocols)
- [Packagers & segmenters](#packagers--segmenters)
- [Players](#players)
- [Quality measurement](#quality-measurement)
- [Color & HDR](#color--hdr)
- [Captions & subtitles](#captions--subtitles)
- [Live streaming](#live-streaming)
- [Live ingest transports](#live-ingest-transports)
- [DRM & content protection](#drm--content-protection)
- [Observability for video](#observability-for-video)
- [Test content](#test-content)
- [CLIs & utility tools](#clis--utility-tools)
- [References, specs, books](#references-specs-books)
- [Talks, conferences, podcasts](#talks-conferences-podcasts)
- [Communities](#communities)
- [Companies & services](#companies--services)
- [Open-source platforms](#open-source-platforms)
- [Awesome related](#awesome-related)
- [Contributing](#contributing)

---

## Codecs & encoding libraries

### Video codec specifications

- [H.264 / AVC (ITU-T H.264)](https://www.itu.int/rec/T-REC-H.264) - The dominant video codec since 2003; baseline through high profiles cover almost every use case.
- [H.265 / HEVC (ITU-T H.265)](https://www.itu.int/rec/T-REC-H.265) - Roughly 50% better compression than H.264; license complexity slowed adoption.
- [H.266 / VVC (ITU-T H.266)](https://www.itu.int/rec/T-REC-H.266) - 50% better than HEVC on paper; deployment is still nascent in 2026.
- [AV1 (Alliance for Open Media)](https://aomedia.org/av1/specification/) - Royalty-free codec from AOMedia; YouTube, Netflix, Meta deploying at scale.
- [VP9 (Google)](https://www.webmproject.org/vp9/) - Predecessor to AV1; widely deployed on YouTube and WebM.
- [MPEG-2 Video (ITU-T H.262)](https://www.itu.int/rec/T-REC-H.262) - Legacy broadcast codec; still ubiquitous in DVB and ATSC 1.0.

### Video encoder libraries

- [x264](https://www.videolan.org/developers/x264.html) - Reference open-source H.264 encoder; the gold standard.
- [x265](https://x265.readthedocs.io/) - Open-source HEVC encoder; production-grade on streaming pipelines.
- [SVT-AV1](https://gitlab.com/AOMediaCodec/SVT-AV1) - High-performance AV1 encoder from Intel/Netflix.
- [libaom](https://aomedia.googlesource.com/aom/) - AOMedia's reference AV1 encoder; slower but exhaustive coverage.
- [libvpx](https://chromium.googlesource.com/webm/libvpx) - VP8/VP9 reference encoder.
- [VVenC](https://github.com/fraunhoferhhi/vvenc) - Fraunhofer VVC encoder; production-quality VVC encoding.
- [VVdeC](https://github.com/fraunhoferhhi/vvdec) - Fraunhofer VVC decoder; companion to VVenC.
- [rav1e](https://github.com/xiph/rav1e) - Rust AV1 encoder from Xiph; fast and safe.

### Audio codecs

- [AAC (ISO/IEC 14496-3)](https://www.iso.org/standard/76383.html) - Industry-standard streaming audio codec; LC/HE/HEv2 profiles.
- [Opus](https://opus-codec.org/) - Royalty-free codec with excellent low-latency performance; default for WebRTC.
- [AC-3 / E-AC-3 (ATSC A/52)](https://www.atsc.org/atsc-document/a522017-digital-audio-compression-ac-3-e-ac-3-standard/) - Dolby's surround codecs; standard for broadcast.
- [AC-4](https://www.dolby.com/technologies/ac-4/) - Dolby's next-gen broadcast audio codec; ATSC 3.0 mandatory.
- [FLAC](https://xiph.org/flac/) - Lossless audio compression; archival use.
- [libfdk-aac](https://github.com/mstorsjo/fdk-aac) - Fraunhofer FDK AAC encoder; widely regarded as the highest-quality AAC encoder.

---

## Streaming protocols

- [HLS (HTTP Live Streaming, RFC 8216)](https://datatracker.ietf.org/doc/html/rfc8216) - Apple's adaptive bitrate streaming protocol. RFC 8216bis covers updates including LL-HLS.
- [MPEG-DASH (ISO/IEC 23009-1)](https://www.iso.org/standard/79329.html) - The other half of the streaming-protocol duopoly.
- [CMAF (ISO/IEC 23000-19)](https://www.iso.org/standard/79106.html) - Common Media Application Format; segment format that works for both HLS and DASH.
- [Low-Latency HLS](https://developer.apple.com/documentation/http-live-streaming/enabling-low-latency-http-live-streaming-hls) - Apple's sub-2-second extension to HLS using partial segments and HTTP/2 push hints.
- [LL-DASH (CMAF chunked)](https://dashif.org/guidelines/low-latency-live-v5/) - DASH-IF's low-latency live guidelines via chunked CMAF.
- [WebRTC](https://www.w3.org/TR/webrtc/) - W3C peer-to-peer real-time media protocol; the only sub-second standard option.
- [WHIP](https://datatracker.ietf.org/doc/draft-ietf-wish-whip/) - WebRTC-HTTP Ingestion Protocol; the new standard for live ingest.
- [WHEP](https://datatracker.ietf.org/doc/draft-murillo-whep/) - WebRTC-HTTP Egress Protocol; the playback complement to WHIP.
- [HESP](https://hespalliance.org/) - High-Efficiency Streaming Protocol; competing low-latency standard.

---

## Live ingest transports

- [SRT (Secure Reliable Transport)](https://www.srtalliance.org/) - Open-source low-latency ingest transport; replacing RTMP for serious work.
- [RIST (Reliable Internet Stream Transport)](https://www.rist.tv/) - SMPTE standard for live IP transport; main profile (TR-06-1) and simple profile (TR-06-2).
- [RTMP](https://en.wikipedia.org/wiki/Real-Time_Messaging_Protocol) - Adobe's legacy ingest protocol; still ubiquitous despite being end-of-lifed.
- [Zixi](https://zixi.com/) - Commercial low-latency live transport (proprietary).
- [QUIC](https://datatracker.ietf.org/doc/html/rfc9000) - Foundation for HTTP/3 and emerging low-latency streaming protocols.
- [Media-over-QUIC (MOQ)](https://datatracker.ietf.org/doc/draft-ietf-moq-transport/) - IETF working group standardizing media over QUIC.

---

## Packagers & segmenters

- [Shaka Packager](https://github.com/shaka-project/shaka-packager) - Google's open-source HLS/DASH packager with multi-DRM support.
- [Bento4](https://github.com/axiomatic-systems/Bento4) - Versatile MP4/CMAF tooling: `mp4dump`, `mp4info`, `mp4fragment`, `mp4encrypt`. Indispensable.
- [GPAC / MP4Box](https://github.com/gpac/gpac) - Longest-running open-source MP4/DASH/HLS toolkit.
- [FFmpeg HLS muxer](https://ffmpeg.org/ffmpeg-formats.html#hls-2) - HLS output built into FFmpeg; reasonable for simple cases.
- [FFmpeg DASH muxer](https://ffmpeg.org/ffmpeg-formats.html#dash-2) - DASH output built into FFmpeg; usually superseded by Shaka in production.
- [Unified Streaming Origin](https://www.unified-streaming.com/products/unified-origin) - Commercial just-in-time packager.
- [castLabs Packager](https://castlabs.com/products/packaging-encrypting-content/) - Commercial DRM-aware packager.

---

## Players

### JavaScript players

- [hls.js](https://github.com/video-dev/hls.js) - The dominant open-source HLS player for browsers.
- [dash.js](https://github.com/Dash-Industry-Forum/dash.js) - DASH-IF reference DASH player.
- [Shaka Player](https://github.com/shaka-project/shaka-player) - Google's player with multi-DRM and DASH/HLS support.
- [Video.js](https://github.com/videojs/video.js) - Web video player framework; HLS via plugin.
- [Plyr](https://github.com/sampotts/plyr) - Lightweight HTML5 player with HLS/DASH plugins.
- [Vidstack Player](https://github.com/vidstack/player) - Modern web video player built for component frameworks.
- [media-chrome](https://github.com/muxinc/media-chrome) - Web Components for media player UI; framework-agnostic.

### Native / mobile players

- [AVFoundation](https://developer.apple.com/av-foundation/) - Apple's native HLS playback framework on iOS/macOS/tvOS.
- [AVPlayer](https://developer.apple.com/documentation/avfoundation/avplayer) - Apple's primary playback class.
- [androidx.media3 (ExoPlayer)](https://developer.android.com/jetpack/androidx/releases/media3) - Android's HLS/DASH player; ExoPlayer's official home since 2022.
- [VLC](https://www.videolan.org/vlc/) - Cross-platform open-source player; useful as a reference implementation.
- [mpv](https://mpv.io/) - Modern command-line/UI player with extensive scripting; good for QC workflows.

### Reference / testing players

- [Bitmovin Stream Lab](https://bitmovin.com/streams/) - Web-based test player for HLS/DASH/CMAF debugging.
- [DASH-IF Reference Player](https://reference.dashif.org/dash.js/) - Hosted dash.js for testing.
- [Apple HLS Tools](https://developer.apple.com/documentation/http-live-streaming/about-apple-s-http-live-streaming-tools) - `mediastreamvalidator`, `hlsreport`, etc.
- [THEOplayer](https://www.theoplayer.com/) - Commercial player with thorough device coverage; useful for compatibility testing.

---

## Quality measurement

- [VMAF](https://github.com/Netflix/vmaf) - Netflix's perceptual video quality metric; the de-facto standard for streaming QoE.
- [easyVMAF](https://github.com/gdavila/easyVMAF) - Simplified wrapper around libvmaf.
- [SSIMULACRA2](https://github.com/cloudinary/ssimulacra2) - Cloudinary's perceptual metric; more sensitive to compression artifacts than VMAF.
- [SSIM (FFmpeg `ssim` filter)](https://ffmpeg.org/ffmpeg-filters.html#ssim) - Structural Similarity built into FFmpeg.
- [PSNR (FFmpeg `psnr` filter)](https://ffmpeg.org/ffmpeg-filters.html#psnr) - Peak Signal-to-Noise Ratio built into FFmpeg.
- [Bjøntegaard rate-distortion calculator](https://github.com/Anthchirp/bjontegaard_metric) - BD-rate computation between encoder configurations.
- [butteraugli](https://github.com/google/butteraugli) - Google's perceptual image quality metric.
- [siti-tools](https://github.com/Telecommunication-Telemedia-Assessment/siti-tools) - Spatial/temporal information measurement.

---

## Color & HDR

- [CTA-861-G](https://www.cta.tech/Resources/Standards/Standards-Listing) - HDR10 metadata format reference (paid spec).
- [Dolby Vision Profiles](https://professional.dolby.com/dolby-vision/profiles/) - Profile spec (5, 8.1, 8.4, etc.).
- [HDR10+ specification](https://www.hdr10plus.org/specification/) - Dynamic HDR metadata standard.
- [hdr10plus_tool](https://github.com/quietvoid/hdr10plus_tool) - HDR10+ metadata extraction/injection.
- [dovi_tool](https://github.com/quietvoid/dovi_tool) - Dolby Vision metadata manipulation.
- [zimg](https://github.com/sekrit-twc/zimg) - Color format conversion library; backs FFmpeg's `zscale` filter.
- [colour-science](https://github.com/colour-science/colour) - Python colorimetry library.
- [Calman Studio](https://portrait.com/calman/) - Reference display calibration software (commercial).

---

## Captions & subtitles

- [WebVTT spec](https://www.w3.org/TR/webvtt1/) - W3C Web Video Text Tracks specification.
- [TTML / IMSC 1.2](https://www.w3.org/TR/ttml-imsc1.2/) - W3C Internet Media Subtitles and Captions.
- [CEA-608/708 (CTA standard)](https://shop.cta.tech/products/digital-television-dtv-closed-captioning) - North American broadcast caption standards.
- [ccextractor](https://github.com/CCExtractor/ccextractor) - CEA-608/708 → WebVTT/SRT/TTML extraction; the open-source standard.
- [SubtitleEdit](https://github.com/SubtitleEdit/subtitleedit) - Cross-platform subtitle editor.
- [Aegisub](https://aegisub.org/) - Veteran subtitle editing tool.
- [Eyevinn SubKit](https://github.com/Eyevinn/subkit) - Subtitle handling library from Eyevinn.
- [Kit HLS WebVTT timestamp map readback](https://kit.chcbz.net/tools/hls-webvtt-timestamp-map-readback/) - Maps a local cue time through X-TIMESTAMP-MAP to a 90 kHz MPEGTS value and flags 33-bit rollover.

---

## Live streaming

- [OvenMediaEngine](https://github.com/AirenSoft/OvenMediaEngine) - Sub-second live streaming server (LL-HLS, WebRTC, LL-DASH).
- [Ant Media Server](https://github.com/ant-media/Ant-Media-Server) - Live streaming server with WebRTC, HLS, RTMP.
- [SRS (Simple Realtime Server)](https://github.com/ossrs/srs) - High-performance live server; popular in China.
- [Janus Gateway](https://github.com/meetecho/janus-gateway) - WebRTC gateway server.
- [mediasoup](https://github.com/versatica/mediasoup) - WebRTC SFU library; the workhorse of self-hosted SFUs.
- [LiveKit](https://github.com/livekit/livekit) - Open-source WebRTC video infrastructure with cloud-native architecture.
- [Pion WebRTC](https://github.com/pion/webrtc) - Pure-Go WebRTC stack.
- [Jitsi Videobridge](https://github.com/jitsi/jitsi-videobridge) - SFU from the Jitsi project.
- [OBS Studio](https://github.com/obsproject/obs-studio) - Open-source live streaming and recording software.
- [Larix Broadcaster](https://softvelum.com/larix/) - Mobile live streaming app.
- [Norsk Live](https://norsk.video/) - id3as's commercial low-code live engine.

---

## DRM & content protection

- [Widevine](https://widevine.com/) - Google's DRM system; dominant on Android/Chromium.
- [FairPlay Streaming](https://developer.apple.com/streaming/fps/) - Apple's HLS DRM.
- [PlayReady](https://www.microsoft.com/playready/) - Microsoft's DRM system; required for some Windows/Xbox device classes.
- [Common Encryption (ISO/IEC 23001-7)](https://www.iso.org/standard/76381.html) - Multi-DRM CENC standard.
- [SPEKE](https://docs.aws.amazon.com/speke/) - Secure Packager and Encoder Key Exchange API.
- [DRMtoday (castLabs)](https://castlabs.com/drmtoday/) - Multi-DRM service.
- [ExpressPlay](https://www.expressplay.com/) - Multi-DRM service from Intertrust.
- [Verimatrix](https://www.verimatrix.com/) - Content security platform.
- [Widevine Cloud License Server](https://www.widevine.com/contact) - Cloud-hosted Widevine licensing.

---

## Observability for video

- [Mux Data](https://www.mux.com/data) - QoE analytics platform; widely adopted for streaming services.
- [NPAW (formerly NicePeopleAtWork)](https://www.npaw.com/) - QoE analytics platform; common in European broadcasters.
- [Datadog Video Streaming integration](https://docs.datadoghq.com/integrations/video_streaming/) - Pipeline monitoring.
- [Prometheus](https://prometheus.io/) - Metrics collection; the standard for self-hosted infra observability.
- [Grafana](https://grafana.com/) - Dashboards over Prometheus / time-series data.
- [OpenTelemetry](https://opentelemetry.io/) - Vendor-neutral observability framework.
- [VideoJS Analytics](https://github.com/videojs/videojs-analytics) - Player analytics integration.

---

## Test content

- [Big Buck Bunny](https://peach.blender.org/) - Open-source short film; the canonical first test asset.
- [Sintel](https://durian.blender.org/) - Open-source short film; ~14 min HD with HDR variants available.
- [Tears of Steel](https://mango.blender.org/) - Open-source short with VFX; tests dynamic range.
- [Caminandes](https://gooseberry.studio/) - Open-source animated series.
- [Netflix Public Test Content](https://github.com/Netflix/vmaf/tree/master/python/test/resource) - VMAF test content from Netflix.
- [SVT VMAF Test Suite](https://github.com/Netflix/vmaf_resource) - SVT's curated test set.
- [BBC R&D Test Content](https://www.bbc.co.uk/rd/projects) - BBC research test content (HDR and high frame rate sets).
- [Apple HLS Sample Streams](https://developer.apple.com/streaming/examples/) - Reference HLS streams for player testing.
- [DASH-IF Live Sources](https://livesim.dashif.org/) - Live test streams.
- [TID-2013 Image Database](http://www.ponomarenko.info/tid2013.htm) - Reference distortion-quality dataset.
- [Derf's Test Sequences (Xiph)](https://media.xiph.org/video/derf/) - Long-running collection of uncompressed test sequences.

---

## CLIs & utility tools

### File analysis & manipulation

- [FFmpeg](https://ffmpeg.org/) - The Swiss Army knife of video processing.
- [GStreamer](https://gstreamer.freedesktop.org/) - Pipeline-based multimedia framework; complements FFmpeg.
- [MediaInfo](https://mediaarea.net/MediaInfo) - File-level metadata inspection.
- [TSDuck](https://tsduck.io/) - MPEG-TS analysis and manipulation toolkit.
- [MKVToolNix](https://mkvtoolnix.download/) - Matroska/WebM mux/demux tools.
- [FFprobe](https://ffmpeg.org/ffprobe.html) - Stream-level inspection (part of FFmpeg).
- [h264bitstream](https://github.com/aizvorski/h264bitstream) - H.264 bitstream parser.
- [HEVC ES Browser](https://github.com/virinext/hevcesbrowser) - HEVC bitstream visual inspection.
- [ISO Viewer](https://github.com/sannies/mp4parser) - ISOBMFF box inspection.

### Pipeline / automation tools

- [FFAStrans](https://www.ffastrans.com/) - Visual pipeline automation tool (Windows-only).
- [Vidtransform](https://github.com/Vidtransform) - File-based pipeline tool.
- [Nimble Streamer](https://wmspanel.com/nimble) - Live streaming server (commercial open-source).

### Network / protocol analysis

- [Wireshark](https://www.wireshark.org/) - Packet capture and analysis with full RTP/RTCP/SRT dissectors.
- [tshark](https://www.wireshark.org/docs/man-pages/tshark.html) - Wireshark's CLI counterpart.
- [tcpdump](https://www.tcpdump.org/) - Raw packet capture.
- [iperf3](https://iperf.fr/) - Network bandwidth testing; useful for live transport debugging.

---

## References, specs, books

### Specs (free)

- [ITU-T H.264 spec](https://www.itu.int/rec/T-REC-H.264) - Free official spec.
- [ITU-T H.265 spec](https://www.itu.int/rec/T-REC-H.265) - Free official spec.
- [ITU-T H.266 spec](https://www.itu.int/rec/T-REC-H.266) - Free official spec.
- [RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) - HLS protocol.
- [RFC 6184 (RTP H.264)](https://datatracker.ietf.org/doc/html/rfc6184) - RTP payload format for H.264.
- [DASH-IF Implementation Guidelines](https://dashif.org/guidelines/) - Practical DASH implementation guidance.
- [WebRTC Specifications](https://www.w3.org/TR/webrtc/) - W3C WebRTC standard.

### Specs (paid)

- [ISO/IEC 14496-12 (ISOBMFF)](https://www.iso.org/standard/74428.html) - ISO base media file format.
- [ISO/IEC 14496-14 (MP4)](https://www.iso.org/standard/79110.html) - MP4 file format.
- [ISO/IEC 23000-19 (CMAF)](https://www.iso.org/standard/79106.html) - Common Media Application Format.
- [ISO/IEC 13818-1 (MPEG-TS)](https://www.iso.org/standard/74427.html) - MPEG-2 Transport Stream.
- [ISO/IEC 23001-7 (CENC)](https://www.iso.org/standard/76381.html) - Common Encryption.

### Books

- ["The H.264 Advanced Video Compression Standard" by Iain Richardson](https://www.amazon.com/H-264-Advanced-Video-Compression-Standard/dp/0470516925) - Codec internals.
- ["Practical Internet Video Streaming" by Will Law et al.](https://www.amazon.com/Practical-Internet-Video-Streaming-Akamai/dp/) - Stream delivery practical guide.
- ["High Performance Browser Networking" by Ilya Grigorik](https://hpbn.co/) - Network fundamentals; chapters on RTC and HTTP/2.

### Recurring publications

- [Streaming Media](https://www.streamingmedia.com/) - Industry trade publication; technical articles + analysis.
- [SMPTE Motion Imaging Journal](https://www.smpte.org/publications) - Technical broadcast journal.

---

## Talks, conferences, podcasts

- [Demuxed](https://demuxed.com/) - Annual video engineering conference; talks on YouTube/[Mux YouTube](https://www.youtube.com/@MuxHQ).
- [Eyevinn Technology Webinars](https://www.eyevinntechnology.se/) - Streaming-focused webinars.
- [Streaming Media West/East](https://www.streamingmedia.com/) - Industry conferences.
- [SMPTE Conferences](https://www.smpte.org/conferences) - SMPTE events.
- [NAB Show](https://nabshow.com/) - National Association of Broadcasters annual show.
- [IBC](https://www.ibc.org/) - International Broadcasting Convention (Amsterdam).
- [The Video Insider podcast](https://www.thevideoinsider.com/) - Video engineering podcast.
- [The Streaming Wars podcast](https://thestreamingwars.com/) - Industry analysis.
- [VideoStackable Podcast](https://anchor.fm/videostackable) - Video engineering deep dives.

---

## Communities

- [video-dev Slack](https://video-dev.slack.com/) - The de-facto video engineering Slack ([invite via demuxed.com](https://demuxed.com/)).
- [Demuxed Slack](https://demuxed.com/) - Demuxed conference attendee community.
- [FFmpeg user mailing list](https://ffmpeg.org/contact.html) - FFmpeg user discussions.
- [FFmpeg developer mailing list](https://ffmpeg.org/contact.html) - FFmpeg core development.
- [Reddit r/videoengineering](https://www.reddit.com/r/videoengineering/) - Video engineering subreddit.
- [Stack Overflow: ffmpeg tag](https://stackoverflow.com/questions/tagged/ffmpeg) - FFmpeg Q&A.
- [GitHub Discussions: video-dev/hls.js](https://github.com/video-dev/hls.js/discussions) - HLS.js community.
- [Discord: video-dev](https://discord.gg/video-dev) - Younger engineering community.

---

## Companies & services

This list is intentionally broad. We list our competitors fairly because that's how a useful list works.

### Video API / encoding services

- [MpegFlow](https://www.mpegflow.com/) - Video pipeline orchestration; the org maintaining this list.
- [Bitmovin](https://bitmovin.com/) - Video API: encoding, streaming, analytics, players.
- [Mux](https://mux.com/) - Video API: encoding, streaming, analytics.
- [Cloudflare Stream](https://www.cloudflare.com/products/cloudflare-stream/) - Cloudflare's video encoding/streaming platform.
- [AWS MediaConvert](https://aws.amazon.com/mediaconvert/) - AWS file-based transcoding service.
- [AWS Elemental Live](https://aws.amazon.com/elemental-live/) - AWS live encoding.
- [AWS MediaLive](https://aws.amazon.com/medialive/) - AWS managed live encoding.
- [AWS MediaPackage](https://aws.amazon.com/mediapackage/) - AWS just-in-time packaging.
- [Brightcove](https://www.brightcove.com/) - Enterprise video platform.
- [Wowza](https://www.wowza.com/) - Streaming server and platform.
- [Encoding.com](https://www.encoding.com/) - Cloud transcoding service.
- [api.video](https://api.video/) - Video API platform.
- [Coconut](https://www.coconut.co/) - Video transcoding API.
- [Telestream Vantage](https://www.telestream.net/vantage/) - On-prem media processing platform.
- [Capella Systems Cambria FTC](https://www.capellasystems.net/products/cambria-ftc.html) - File-based transcoder.

### CDN / delivery

- [Akamai](https://www.akamai.com/) - Global CDN with video delivery features.
- [Cloudflare](https://www.cloudflare.com/) - CDN with video-specific products.
- [Fastly](https://www.fastly.com/) - Edge cloud platform with streaming features.
- [BunnyCDN](https://bunny.net/) - Video-friendly CDN; bunny.net acquired bunnyCDN.
- [CloudFront](https://aws.amazon.com/cloudfront/) - AWS CDN.
- [Lumen](https://www.lumen.com/) - Tier-1 ISP with CDN service.

### DRM services

- [DRMtoday (castLabs)](https://castlabs.com/drmtoday/) - Multi-DRM service.
- [ExpressPlay](https://www.expressplay.com/) - Multi-DRM service from Intertrust.
- [Verimatrix](https://www.verimatrix.com/) - Content security platform.

### Observability / QoE

- [Mux Data](https://www.mux.com/data) - QoE analytics.
- [NPAW (NicePeopleAtWork)](https://www.npaw.com/) - QoE analytics.
- [Conviva](https://www.conviva.com/) - QoE analytics.

---

## Open-source platforms

- [Owncast](https://owncast.online/) - Self-hosted live streaming and chat server.
- [PeerTube](https://framagit.org/framasoft/peertube/PeerTube) - Federated video platform.
- [Jellyfin](https://jellyfin.org/) - Open-source media server.
- [Eyevinn Open-Source Cloud](https://www.osaas.io/) - Cloud-native streaming platform.
- [FastoCloud](https://github.com/fastogt/fastocloud) - Open-source video streaming platform.
- [Plex Media Server](https://www.plex.tv/) - Media server (free tier).
- [Pied Piper](https://github.com/pied-piper/pied-piper) - Open-source streaming server.

---

## Awesome related

- [awesome-ffmpeg](https://github.com/transitive-bullshit/awesome-ffmpeg) - General FFmpeg resources.
- [awesome-webrtc](https://github.com/openrtc-io/awesome-webrtc) - WebRTC resources.
- [awesome-broadcast-engineering](https://github.com/krisnova/awesome-broadcast-engineering) - Broadcast engineering.
- [awesome-self-hosted](https://github.com/awesome-selfhosted/awesome-selfhosted) - Self-hostable software (broader than video).
- [awesome-livestreaming](https://github.com/lifkiby/awesome-livestreaming) - Live streaming resources.

---

## Contributing

Pull requests welcome — see [CONTRIBUTING.md](./CONTRIBUTING.md) for the bar. We especially want PRs adding things in: open-source players we missed, observability tools, regional broadcast specs (DVB / ARIB / ISDB-T), test content, talks/podcasts.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the maintainers have waived all copyright and related or neighboring rights to this work. See [LICENSE](./LICENSE).
