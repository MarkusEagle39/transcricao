# 🎙️ Transcrição Instantânea

PWA (Progressive Web App) de transcrição de voz para texto em tempo real, criado para facilitar a comunicação entre **pessoas surdas e ouvintes**.

🔗 **Demo:** http://markuseagle39.github.io/transcricao/

## Sobre

O app funciona como um chat: a pessoa ouvinte fala e o texto aparece transcrito na tela; a pessoa surda responde digitando, e o app lê a resposta em voz alta. Todo o histórico fica visível em formato de conversa.

- 🎤 Pessoa ouvinte fala → toca no microfone → fala vira bolha de texto
- ⌨️ Pessoa surda digita → toca em "Falar em voz alta" → app lê a resposta com voz sintética

## Funcionalidades

- Transcrição em tempo real (texto provisório em cinza, finalizado em branco)
- Resposta por texto com leitura em voz alta (text-to-speech)
- Pausa automática do microfone durante a fala do app (evita autoescuta)
- 8 idiomas para reconhecimento (padrão pt-BR)
- Seleção de voz, velocidade da fala (0.6x–1.6x) e tamanho da fonte (18–56px)
- Salvar/compartilhar conversa em `.txt` (menu de compartilhamento do sistema)
- Copiar conversa inteira para a área de transferência
- Tela mantida acordada durante o uso (Wake Lock)
- Funciona como app instalável (PWA), com ícone na tela inicial

## Estrutura do projeto

| Arquivo | Descrição |
|---|---|
| `index.html` | Marcação/estrutura do app |
| `style.css` | Estilos |
| `app.js` | Lógica (reconhecimento de voz, TTS, ajustes, compartilhamento) |
| `manifest.json` | Metadados do PWA (permite instalar na tela inicial) |
| `sw.js` | Service worker — cacheia o app shell para abrir mesmo sem internet |
| `icon.svg` | Ícone do app |

## Como usar

Instruções detalhadas de instalação, teste local e publicação estão em [`COMO-USAR.md`](./COMO-USAR.md).

Resumo rápido:

```bash
# testar localmente
python3 -m http.server 8000
# abrir no Chrome: http://localhost:8000
```

Para instalar no celular, publique em HTTPS (GitHub Pages, Netlify ou Vercel) e adicione à tela inicial pelo Safari (iPhone) ou Chrome (Android).

## Limitações conhecidas (v1)

- **Não é offline para o reconhecimento de voz.** O áudio é enviado aos servidores do Google (Chrome/Android) ou Apple (Safari iOS) para ser transcrito.
- Safari iOS tende a interromper o reconhecimento após alguns segundos de silêncio (o app tenta reiniciar automaticamente).
- Chrome Android costuma ser o mais estável e preciso para pt-BR.
- A qualidade da transcrição depende do microfone, ruído ambiente e clareza da fala.

## Próximos passos sugeridos

- v2: reconhecimento 100% offline com Whisper via Transformers.js
- Histórico de sessões salvo no IndexedDB
- Modo claro/escuro
- Tradução automática em tempo real

## Tecnologias

Vanilla JavaScript, Web Speech API (`SpeechRecognition` / `SpeechSynthesis`), Service Worker — sem frameworks nem etapa de build.

## Licença

Ainda não definida.
