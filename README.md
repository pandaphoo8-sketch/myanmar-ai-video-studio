# Cloud worker plan
Install ffmpeg, ffprobe, yt-dlp (only for sources you own or are authorized to download), Node 20+.
Pipeline: validate/probe -> transcribe -> scene analysis -> original Burmese adaptation -> Burmese TTS -> Remotion render -> FFmpeg assembly/audio mix -> QC -> MP4 export.
Run this on a separate persistent worker, not a short serverless request. Add database-backed job queue and object storage before production.