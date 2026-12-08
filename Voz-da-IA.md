# Tela Voz da IA

**Issue:** [ControleOnline/ui-common#192](https://github.com/ControleOnline/ui-common/issues/192) (parte de [api-whisper#19](https://github.com/ControleOnline/api-whisper/issues/19)) · ui-common 1.2.145 · rota no MANAGER: ui-manager 1.0.35

`src/react/pages/AiVoiceConfigPage.js`, aberta em **Integrações → Voz da IA** (`integrationsCatalog.js`, chave `ai-voice`).

| Bloco | Valor salvo (`/mcp/chat/voice`) |
| --- | --- |
| Responder por áudio | `mode`: `never` · `audio` (quando o cliente mandar áudio) · `always` |
| Voz | `voice` (lista vinda do api-whisper) |
| Velocidade | `speed` 0,5–2 (botões − / Normal / +) |
| Pausa entre frases | `pause` 0 · 0,3 · 0,6 · 1 s |
| Cadência | `cadence` (texto para a IA) |
| Personalidade da fala | `personality` (texto para a IA) |

- **Ouvir prévia** chama `POST /mcp/chat/voice/preview` com os valores da tela (sem salvar) e toca o OGG/Opus pelo `AudioPlayer` do ui-crm. No app iOS nativo o player não toca OGG/Opus; web e Android tocam.
- Aviso na tela quando o servidor não tem a síntese de voz configurada (a IA segue em texto).
- Detalhes do backend: [IA responde por áudio](https://github.com/ControleOnline/api-platform-integration/wiki/IA-responde-por-audio).
