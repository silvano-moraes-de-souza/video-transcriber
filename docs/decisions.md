# Decisões de design

| # | Decisão | Motivo | Alternativas consideradas |
|---|---|---|---|
| 1 | API (Next.js na Vercel) e worker (Python em Docker) separados | Download, extração de áudio e transcrição levam minutos; uma função Vercel estoura o tempo em 30 s. | Serverless em chunks (complexo, caro); fila gerenciada com Redis/Bull (mais infraestrutura). |
| 2 | yt-dlp, FFmpeg e a API Whisper da OpenAI | yt-dlp cobre o maior número de fontes, FFmpeg é o padrão para áudio, a API Whisper dá boa qualidade por dólar. | faster-whisper local (precisa de GPU); AssemblyAI ou Deepgram (custo parecido, menos controle). |
| 3 | Vídeos de até 60 min, áudio a 64 kbps mono | A API Whisper aceita 25 MB por upload; 60 min a 64 kbps mono dá cerca de 24 MB. | Chunking automático, planejado para a v2. |
| 4 | Um worker, polling a cada 3 s, um job por vez | O mais simples de operar numa primeira versão. | Workers paralelos e uma fila de prioridade, planejado para a v2. |
| 5 | Sem login na v1 | MVP público para verificar se alguém quer usar. | Contas e rate limiting depois. |
| 6 | Postgres do Supabase como fila e estado | Free tier, SQL puro, tabelas `transcription_jobs` e `transcripts`. | Um serviço de fila separado. |
