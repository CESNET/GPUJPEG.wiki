0.23.0 - 0.25.0 (2024-04-05)
===================
- removed deprecated `gpujpeg_parameters_chroma_subsampling_42{0,2}`
- removed `comp_count` from `gpujpeg_image_parameters` and moved to `gpujpeg_parameters`. The value should not be set manually, anyways as it is currently bound to subsampling and should be set by `gpujpeg_parameters_chroma_subsampling` (if needed)
- if the input pixel format is subsampled (eg. `UYVY`), and subsampling not set explicitly, encoded **JPEG** is using the same sampling rate
- struct `decoder_output` now contains `param_image` representing metadata of the image
- decoding doesn't require the explicit output format setting, in which case RGB is output (or grayscale for monochromatic JPEG); there are couple of format placeholders meant for automatic format selection depending on the input JPEG properties.
- `gpujpeg_image_save_to_file` can use `.XXX` placeholder for extension causing correct extension to be used depending if the color space is _RGB_ or _YCbCr_. It can be used with command-line application as well (of course, useful mostly with "_-N_" parameter)
- _GPUJPEG_444_U8_P012A_ and _GPUJPEG_444_U8_P012Z_ formats are replaced with single _GPUJPEG_4444_U8_P0123_