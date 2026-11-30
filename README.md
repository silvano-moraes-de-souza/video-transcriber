<p align="center">
  <img src="docs/banner.svg" alt="Video Transcriber" width="100%">
</p>

<p align="center">
  <a href="https://video-transcriber-gilt.vercel.app"><img src="https://img.shields.io/badge/live-video--transcriber-000000?logo=vercel&logoColor=white" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/Next.js-TypeScript-000000?logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Supabase-Postgres%20queue-3ecf8e?logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/Python-worker-3776ab?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FFmpeg-audio-007808?logo=ffmpeg&logoColor=white" alt="FFmpeg">
  <img src="https://img.shields.io/badge/Whisper-OpenAI-412991?logo=openai&logoColor=white" alt="Whisper">
</p>

> Cole o link de um vídeo público, acompanhe o job passando por download, extração de áudio e transcrição, e baixe o resultado em texto simples ou em legendas SRT. **[Experimente ao vivo](https://video-transcriber-gilt.vercel.app)**.

[![Página inicial do Video Transcriber](docs/screenshot.png)](https://video-transcriber-gilt.vercel.app)

## Arquitetura

```mermaid
flowchart LR
    B[Browser] -->|POST /api/transcribe| A[Next.js API<br/>on Vercel]
    A -->|validate URL,<br/>3 jobs/hour per client| J[(transcription_jobs<br/>Supabase Postgres)]
    A -->|job id + secret token| B
    B -->|poll GET /api/jobs/:id?token=| A
    W[Python worker<br/>long-running, Docker] -->|pick oldest queued job| J
    W --> D[yt-dlp<br/>download]
    D --> F[FFmpeg<br/>64 kbps mono MP3,<br/>duration check]
    F --> T[Whisper API]
    T -->|text + segments| R[(transcripts)]
    W -->|status + progress| J
```

A transcrição leva minutos; uma função Vercel estoura o tempo bem antes disso. Então o lado web só cria e lê jobs, e um processo Python separado faz o trabalho. O Postgres é a fila: o worker busca o job `queued` mais antigo, move por `downloading → extracting → transcribing → completed` com porcentagem de progresso, e a página consulta a mesma linha.

## Detalhes que valem olhar

| Área | Como funciona |
|---|---|
| Controle de acesso sem contas | Cada job recebe um token aleatório de 48 caracteres. Ler um job exige seu id **e** seu token, então ids de job não podem ser enumerados. |
| Limite de abuso | No máximo 3 jobs por cliente por hora. O IP do cliente é guardado apenas como hash SHA-256 salgado com um segredo do servidor. |
| Validação de entrada | Só HTTP/HTTPS, limite de 2.000 caracteres, plataforma detectada pelo hostname. |
| Controle de custo | O áudio é convertido para MP3 mono de 64 kbps antes do upload, e vídeos acima de 60 minutos (configurável) são recusados antes de chamar a API. |
| Saída | Texto simples ou SRT construído a partir dos segmentos com tempo do Whisper, gerado no navegador. |
| Segredos | A chave de serviço do Supabase fica só no servidor e no worker; o navegador nunca fala direto com o Supabase. |

Cerca de 240 linhas de TypeScript, Python e SQL. As decisões de design estão registradas em [`docs/decisions.md`](docs/decisions.md).

## Como rodar

1. Supabase: execute `supabase/migrations/001_initial.sql` no SQL editor.
2. Web (Vercel ou local): defina `SUPABASE_URL`, `SUPABASE_SECRET_KEY`, `JOB_HMAC_SECRET`, depois `npm install && npm run dev`.
3. Worker (precisa do FFmpeg instalado):

```bash
cd worker
cp .env.example .env      # SUPABASE_URL, SUPABASE_SECRET_KEY, OPENAI_API_KEY, OPENAI_TRANSCRIPTION_MODEL
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt yt-dlp
python worker.py
```

Para produção, `worker/Dockerfile` roda como um container de longa duração.

## Decisões de engenharia

| Decisão | Alternativas | Motivo |
|---|---|---|
| API e worker separados | Tudo em funções serverless | Download mais FFmpeg mais transcrição não cabem no timeout de uma função serverless. |
| Tabela do Postgres como fila | Redis + Bull, uma fila gerenciada | O estado do job precisa ser guardado de qualquer jeito, e uma tabela serve de fila, status e histórico sem infraestrutura extra. |
| API do Whisper | faster-whisper self-hosted | Sem GPU para rodar ou pagar no volume do MVP. |
| Token de capacidade por job | Contas de usuário | Permite que qualquer um use sem se cadastrar, mantendo cada resultado privado para quem o criou. |

## Limitações

- Apenas URLs públicas que o yt-dlp consegue alcançar. Conteúdo privado ou protegido por login falha, e não há tentativa de burlar controles de acesso.
- O worker pega um job com uma leitura seguida de update. Com um único worker isso funciona; rodando vários seria preciso um claim atômico (`UPDATE ... WHERE status = 'queued' ... RETURNING`, ou `FOR UPDATE SKIP LOCKED`).
- Vídeos acima do limite de duração são recusados em vez de divididos em chunks.
- Sem testes automatizados.

## Autor

**Silvano Moraes de Souza**, Engenheiro de Software · Python, APIs, automação e dados em produção
[LinkedIn](https://www.linkedin.com/in/silvano-moraes-de-souza) · [Portfólio](https://silvanomsouza.vercel.app/) · [GitHub](https://github.com/silvano-moraes-de-souza)
