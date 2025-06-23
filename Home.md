Fazantix is a live video mixer.

Features:
- headless
- low latency (1 frame?)
- mixing at 1080p resolution, 60 Hz refresh rate
- smooth transitions
- ingestion: local from v4l2/file/stdin, over the network from ffmpeg/gstreamer/...
- output: raw video to stdout
- persistent on sources dropping
- json api

Limitations:
- no audio mixing
- no interactive gui (yet, but easy to implement)

## ingest
- v4l2
- ffmpeg
- local file

## scenes
### changing scenes
<pre>curl 'http://mixer_ip:6666/scene' -H "Content-Type: application/json" --data '{"name": "dedo"}'
curl 'http://mixer_ip:6666/scene' -H "Content-Type: application/json" --data '{"name": "default"}'
curl 'http://mixer_ip:6666/scene' -H "Content-Type: application/json" --data '{"name": "baba"}'
</pre>

## config file example
https://github.com/FOSDEM/video-fazantix/blob/master/sample_config.yaml