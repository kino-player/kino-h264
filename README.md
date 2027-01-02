# kino-h264

Pure-Crystal H.264 / AVC software decoder (Baseline, Main, and High profiles with CAVLC/CABAC and B-frames) and Constrained Baseline encoder, with optional transparent hardware acceleration via `kino-hw`.

## Features

- **Pure-Crystal H.264 Decoder (`Kino::H264::Decoder`)**: Supports Baseline, Main, and High profiles, CAVLC and CABAC entropy coding, I/P/B slices, deblocking filter, and POC-ordered frame output from both Annex-B streams and ISO BMFF `avcC` / length-prefixed samples.
- **Optional Hardware Acceleration (`kino-hw`)**: Automatically uses `Kino::HW::VideoDecoder` when `hardware: true` and supported on the current platform (e.g. Apple VideoToolbox on macOS/iOS), with seamless fallback to the pure-Crystal software decoder.
- **Pure-Crystal Constrained Baseline Encoder (`Kino::H264::Encoder`)**: Encodes `yuv420p` (BT.709) frames into IDR keyframes and P-frames with raw SPS/PPS NAL units suitable for MP4 `avcC` muxing.

## Installation

Add to your `shard.yml`:

```yaml
dependencies:
  kino-h264:
    github: kino-player/kino-h264
    branch: main
```

## Usage

### Decoding an Annex-B bitstream

```crystal
require "kino-h264"

data = File.read("clip.h264").to_slice
decoder = Kino::H264::Decoder.new(hardware: true)
begin
  frames = decoder.decode_annex_b(data)
  frames.each do |frame|
    # Access Y/U/V planes or convert to Kino::Video::Frame
  end
ensure
  decoder.close
end
```

### Decoding AVCC samples (e.g. from `kino-mp4`)

```crystal
require "kino-h264"

decoder = Kino::H264::Decoder.from_avcc(avcc_bytes, hardware: true)
begin
  if frame = decoder.decode_avcc_sample(sample_bytes)
    # Process decoded frame
  end
ensure
  decoder.close
end
```
