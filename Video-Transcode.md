## Video Transcode
MPP supports most common video decoders, so it can be used with RGA filter and MPP encoder to form a zero-copy transcoding pipeline.
This can maximize transcoding efficiency, and if the hardware supports it, AFBC can be automatically enabled to increase speed.

<img src="https://github.com/nyanmisaka/ffmpeg-rockchip/assets/14953024/69c58ae9-26f6-4eb4-8992-f7ff54aa0e8b" width="500">

### MPP decode + MPP encode (fastest)
```shell
./ffmpeg -hwaccel rkmpp -hwaccel_output_format drm_prime -afbc rga -i /path/to/any_4k_10bit_hevc.mkv -c:a copy -strict -2 \
-vf scale_rkrga=w=1920:h=1080:format=nv12:afbc=1 -c:v h264_rkmpp -rc_mode VBR -b:v 6M -maxrate 6M \
-bufsize 12M -profile:v high -g:v 120 -y /path/to/1080p_h264_6M.mkv
```

### MPP decode + Software encode
This requires the `--enable-libx264` configure option.
```shell
./ffmpeg -hwaccel rkmpp -hwaccel_output_format drm_prime -afbc rga -i /path/to/any_4k_10bit_hevc.mkv -c:a copy -strict -2 \
-vf scale_rkrga=w=1920:h=1080:format=nv12,hwmap=mode=read,format=nv12 -c:v libx264 -preset superfast -b:v 6M -maxrate 6M \
-bufsize 12M -profile:v high -g:v 120 -y /path/to/1080p_h264_6M.mkv
```

### Software decode + MPP encode
```shell
./ffmpeg -i /path/to/any_4k_10bit_hevc.mkv -c:a copy -strict -2 -vf scale=s=1920x1080:flags=fast_bilinear,format=yuv420p \
-c:v h264_rkmpp -rc_mode VBR -b:v 6M -maxrate 6M -profile:v high -g:v 120 -y /path/to/1080p_h264_6M.mkv
```