# voice-samples

A container image that carries custom voice samples. The image is built `FROM scratch`, so it holds nothing but the WAV files in `voices/`, copied to `/voices` inside the image.

## Layout

```
voices/      one WAV file per voice
Dockerfile   copies voices/ into the image
```

## Adding a voice

Cut a clip out of a source video with ffmpeg. The output is mono, 24 kHz, WAV, no video:

```sh
ffmpeg -i anime.mkv -ss 00:06:22 -to 00:06:30 -vn -ac 1 -ar 24000 voices/yachiyo.wav
```

Change the input file, the timestamps, and the output name to match what you want. Keep clips short and clean, with one speaker and little background music.

## Building the image

```sh
docker build -t voice-samples .
```

## Using the image

There is no shell and no default command in a `FROM scratch` image, so `docker run` will not do anything useful. Create a container and copy the files out instead:

```sh
docker create --name voices voice-samples
docker cp voices:/voices ./out
docker rm voices
```
