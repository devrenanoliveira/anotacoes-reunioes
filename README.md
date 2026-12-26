# Anotações de Reuniões

App web (PWA) que grava reuniões, transcreve com IA e gera resumo, decisões e tarefas.

## Como usar

1. Abra o app pelo link HTTPS (microfone e instalação exigem HTTPS).
2. Na aba **IA**, escolha o provedor e cole a sua chave de API.
3. Grave (**Microfone** ou **Reunião online**, que mistura a aba do Meet com o microfone e requer Chrome no notebook), importe um áudio ou cole uma transcrição.
4. Toque em **Transcrever com IA**. O resumo é gerado em seguida.

A transcrição ao vivo usa o reconhecimento de voz do navegador e pode falhar. A transcrição por IA sobre o áudio gravado é o caminho confiável.

## Arquitetura

Sem servidor, sem build e sem dependências instaladas.

| Arquivo | Função |
|---|---|
| `index.html` | Todo o app: HTML, CSS e JavaScript |
| `sw.js` | Service worker: cache dos arquivos do app para abrir offline |
| `manifest.json`, `icon-*.png` | Instalação como app |

Fluxo: áudio (`MediaRecorder`) → API do provedor → falas → resumo e tarefas.

| Provedor | Transcrição | Observação |
|---|---|---|
| Google Gemini (padrão) | `generateContent`; arquivo acima de 14 MB vai pela Files API | Acima de 8 min, envia em trechos de 3 min com 12 s de sobreposição |
| Groq | Whisper | Não separa falantes |
| OpenAI | `gpt-4o-transcribe-diarize` ou `whisper-1` | Limite de 25 MB por envio |

Sem chave salva, o app gera um resumo simples no próprio aparelho.

## Onde ficam os dados

- **Reuniões e áudios:** IndexedDB do navegador, neste aparelho. Salvos a cada 2 s e ao sair da tela.
- **Chaves de API:** `localStorage`, neste aparelho. Não entram no backup nem na ata.
- **Backup (.json):** títulos, falas, resumos e tarefas, **sem áudio**. Importar junta com o que já existe.

Limpar os dados do navegador apaga tudo. Baixe o backup e o áudio do que for importante.

Durante a gravação o áudio é salvo a cada segundo. Se o app fechar no meio, ele é recuperado na próxima abertura.

## Privacidade

Transcrever ou resumir com IA envia áudio ou texto ao provedor escolhido. Na camada gratuita do Gemini, o Google pode usar esse conteúdo para melhorar os produtos dele. Para reunião sigilosa, use uma chave paga e aprovada pela empresa.

## Ao alterar o app

O service worker busca na rede primeiro e usa o cache só sem internet. Antes de recarregar para atualizar, confirme que não há gravação ou transcrição em andamento.
