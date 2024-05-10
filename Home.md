Run whisper:

`docker run --name whisper --restart=always -d --gpus all -p 9000:9000 -e ASR_MODEL=large-v3 -e ASR_ENGINE=faster_whisper onerahmet/openai-whisper-asr-webservice:latest-gpu`