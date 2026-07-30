# Two of the sixteen modules are monochrome

The L16 was sold as sixteen 13 MP cameras. It is not sixteen colour cameras: **two of
the modules carry an AR1335 with no colour filter array at all**. They are panchromatic,
full 4160x3120, no demosaic, and they collect roughly twice the light of their colour
neighbours.

Nothing in the manual, the press material or this archive mentions them. Android's
Camera2 does not show them either — it exposes the L16 as a single logical camera, and
`org.codeaurora.qcamera3.sensor_meta_data.is_mono_only` in `camera-info.txt` reads `0`
because that tag describes the logical camera, not the modules behind Light's ASIC.

## Module map

| Group | Focal length | Modules | Monochrome |
| --- | --- | --- | --- |
| A | 28 mm | A1–A5 | **A2** |
| B | 70 mm | B1–B5 | — |
| C | 150 mm | C1–C6 | **C6** |

All sixteen ids were covered with two shots: a 28 mm frame carries the A group, a
103 mm frame carries B and C. Verified on one device (LFCLHMB7C0700105, LightOS
1.3.5.1). Other units are assumed to match but that is untested — if you own an L16,
this is cheap to check and worth reporting.

## Evidence

### 1. The camera says so, in every shot

Each `.lri` carries an `hw_info` section mapping `CameraID` to `SensorType`. For the
two modules above it reads `SENSOR_AR1335_MONO` instead of `SENSOR_AR1335`, and their
`sensor_bayer_red_override` is `(-1, -1)` — the value that means "no CFA" — while every
colour module reports a real Bayer phase.

### 2. The pixels say so, independently of the metadata

A colour sensor modulates its raw plane on a 2x2 grid: under most light the two green
sites sit well above red and blue. Averaging that over a whole frame can be fooled by a
neutral scene, so do it per tile. For each 64x64 tile, take the mean of each of the four
phases and divide the spread by the tile's own level. Any coloured patch anywhere in the
frame then gives a CFA sensor away:

```text
A1  Ar1335      tiled CFA test (2303 tiles):  median 67.7%   p95 83.2%
A2  Ar1335Mono  tiled CFA test (2999 tiles):  median  1.2%   p95  4.0%
C6  Ar1335Mono  tiled CFA test (3120 tiles):  median  1.2%   p95  3.5%
```

Whole-frame phase means for the same A2 plane: 199.5 / 199.0 / 199.6 / 199.2. A spread
of 0.6 counts out of 199 is photon noise, not filters.

### 3. The firmware says so

On the device, `/vendor/lib/liblightcalibration.so` contains the strings
`SENSOR_AR1335`, `SENSOR_AR1335_MONO` and `SENSOR_IMX386_MONO`.

### 4. The gallery app has a whole monochrome pipeline

`APKs/light_gallery_decompiled/lib/arm64-v8a/libcp.so` and `assets/lric` in this
archive already contain it — nobody had looked:

```text
SensorType::Panchromatic
SensorColorPattern::Panchromatic
lt::MonoFusion::initialize()
lt::Internal::MonoPipelinePayload
lt::Internal::PostProcessingGray
color2MonoCoeffs
"Mono sensor does not have panchromatic noise calibration!"
"Panchromatic noise model doesn't exist!"
```

`MonoFusion` sits in the same family as `ColorFusionBayer`, `StackFusion` and
`ExposureFusion`, and the mono payload runs through the same stages as the colour one:
`setLensShading`, `setToneMapping`, `setToneAdjust`, `setContrastAdjust`. The noise model
treats panchromatic separately, and `color2MonoCoeffs` converts colour data into a mono
equivalent for it.

The factory calibration format agrees: `ColorCalibration.SpectralData.ChannelFormat` has
three values — `MONO`, `RGB`, `BAYER_RGGB` — so Light measured the spectral response of
the monochrome modules as its own channel type at the factory.

## What they are worth

At the same exposure and scene, A2's mean level was 199 against A1's 85 — about **1.2
stops** more light, which is the price colour filters normally charge. Add no demosaic
at all, and these two modules are the sharpest and cleanest luminance record the camera
can produce. The 28 mm and 150 mm ends both have one; 70 mm does not.

For anyone who wants a true monochrome camera, the L16 already is one at two focal
lengths — the frames are sitting in every `.lri` ever shot on it.

## Reproducing this

Parse the `.lri` with [lri-rs](https://github.com/gennyble/lri-rs); it already maps
`SENSOR_AR1335_MONO` to `SensorModel::Ar1335Mono` and reports `cfa_string() == None` for
those planes. Unpack the 10-bit plane, subtract black (the container's
`SensorCharacterization` reports `black=42 white=1023`), and run the tiled phase test
above.

A small Rust tool that does this — the phase test plus monochrome PNG export from either
the panchromatic modules or the colour ones — is part of the openlight-camera project
under `scripts/lri-mono`: <https://github.com/isamarin/openlight-camera>.
