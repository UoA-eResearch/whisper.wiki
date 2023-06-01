Run whisper:

`docker run --restart=always --name whisper -d --gpus all -p 6006:9000 -e ASR_MODEL=medium -e ASR_ENGINE=faster_whisper onerahmet/openai-whisper-asr-webservice:latest-gpu`