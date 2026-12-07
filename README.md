# J.A.R.V.I.S — assistente pessoal por voz e gestos (Linux)

Assistente de desktop em Python: conversa em português do Brasil, entende comandos naturais,
abre aplicativos, controla janelas/volume/mídia e permite operar o computador **com os dedos**
pela webcam (cursor, clique, arrastar, rolagem, zoom, janelas, menu de aplicativos).
Tudo roda **localmente**: voz offline (Vosk), mãos (MediaPipe) e IA opcional via Ollama.

## Instalação (Linux Mint / Ubuntu)

```bash
cd jarvis
./install.sh            # pacotes do sistema, venv, dependências, modelos, comando 'jarvis'
# opções: --piper (voz neural) --speaker (identificação de voz) --autostart --no-apt
jarvis check            # relatório do que funciona neste ambiente
jarvis                  # inicia
```

Para conversa livre e planejamento de tarefas, instale o [Ollama](https://ollama.com) e um modelo:
`ollama pull qwen2.5:3b` (o JARVIS escolhe o modelo sozinho). Sem Ollama, todos os comandos
por regras continuam funcionando.

## ⚠️ O que foi e o que não foi testado

Desenvolvido e testado num ambiente **sem webcam, microfone, display ou tkinter**. Por isso:

| Parte | Situação |
|---|---|
| Parser PT-BR, ações, confirmações, permissões, memória, config, apps (.desktop), cliente Ollama, roteador de IA, auditoria | ✅ testado (testes automatizados) |
| Classificação de gestos, estabilizador, deslizes, gestos personalizados, máquina de estados do mouse (clique/arrastar/rolagem/zoom/menu/armar) | ✅ testado com **mãos sintéticas** |
| Laço da thread de visão (FPS, modo ocioso, liberar câmera) | ✅ testado com câmera/rastreador falsos |
| Código da interface | ✅ roda sem erros num tkinter simulado; **aparência não verificada** |
| Webcam real + MediaPipe, microfone + Vosk, TTS, xdotool/pyautogui/wmctrl, Wayland | ⚠️ **não executado aqui** — escrito conforme as APIs, precisa de validação na sua máquina |

Os limiares de gestos (`pinch_close`, etc.) vieram de geometria sintética. **Rode `jarvis test-camera`**
na sua webcam para ver a pose reconhecida e ajustar `data/config.json` se necessário.
Os URLs de download dos modelos não puderam ser verificados sem internet.

## Como usar

**Voz.** Diga "JARVIS" + comando. Depois do primeiro comando a sessão fica aberta por 30 s
(`voice.session_timeout_s`): pode falar sem repetir o nome. "Obrigado, até logo" encerra a sessão.
Falar por cima da resposta a interrompe (use fones se sua caixa de som causar eco; ou
`voice.barge_in: false`).

Exemplos: "abra o Firefox" · "abra meu editor de código" · "que horas são" · "aumente o volume" ·
"volume 40" · "pausar a música" · "minimize todas as janelas" · "pesquise gatos fofos na internet" ·
"pesquise isso na internet" (usa o texto selecionado) · "abra a pasta downloads" ·
"abra o arquivo relatório" · "uso de CPU e memória" · "qual sistema operacional" ·
"lembre que o wifi está na gaveta" · "o que você lembra" · "desligue o sistema" (pede confirmação) ·
"abrir o firefox e pesquisar gatos" (várias etapas). Perguntas e pedidos livres vão para a IA.

**Texto.** A caixa de texto da interface (ou `jarvis run --no-gui`, ou `jarvis ask "comando"`).

## Controle por gestos

Os gestos começam **desarmados**. Segure 🤘 (indicador + mindinho, "rock") por ~1 s para armar/desarmar,
ou diga "ativar controle por gestos". É a trava contra ativações acidentais.

| Gesto | Ação |
|---|---|
| ☝️ Indicador | Move o cursor (suavizado; região central da imagem cobre a tela toda) |
| 🤏 Pinça polegar+indicador, rápida | Clique |
| 🤏 Pinça segurada (>0,55 s) e mover | Arrastar e soltar |
| 🤏 Polegar+médio | Duplo clique (configurável) |
| 🤏 Polegar+anelar | Clique direito (configurável) |
| ✌️ Dois dedos, mover a mão | Rolagem vertical e horizontal |
| 🤏🤏 Pinça nas duas mãos, afastar/aproximar | Zoom (Ctrl+rolagem) |
| 🖐 Palma aberta deslizando ↑ / ↓ | Maximizar / restaurar (ou minimizar) |
| 🖐 Palma deslizando ← / → | Área de trabalho anterior / próxima |
| 3 dedos deslizando → / ← | Alternar janela (Alt+Tab) |
| 3 dedos deslizando ↑ | Mostrar área de trabalho |
| 🤙 Shaka (segurar) | Abre o menu de aplicativos |
| 👎 Joinha p/ baixo (segurar 1,2 s) | Fechar janela — **pede confirmação** |
| 👍 Joinha (segurar) | Confirma uma ação pendente (ou diga "sim") |
| ✊ Punho (segurar) | Cancela confirmação pendente / fecha o menu |

**Menu de aplicativos** (janela própria, funciona em X11 e Wayland): deslize a mão para navegar,
pinça para abrir, punho segurado ou Esc para fechar.

### Gestos personalizados
- "JARVIS, **aprender gesto** joinha **para** abrir calculadora" → conte 3 s, mantenha a mão firme 2 s.
- "**associar gesto** joinha **ao comando** abrir firefox" · "listar gestos" · "esquecer gesto joinha".
- O gesto dispara ao ser **segurado** por ~0,7 s. O comando passa pelo mesmo parser (e pelas mesmas confirmações).

Edite `data/gestures.json` para remapear gestos padrão (ex.: `"open_palm:swipe_up": null` desativa) ou trocar
`settings.mouse_map` (`"pinch_middle": "right_click"`).

## Segurança

- O modelo de IA só devolve *intenções*; um catálogo fixo de ações as executa. Nenhum código ou comando
  de terminal vindo da IA é executado, e ações inventadas são descartadas.
- Confirmação obrigatória: desligar/reiniciar/suspender, excluir arquivo (vai para a **lixeira**, nunca `rm`),
  fechar janela por gesto, apagar toda a memória.
- Arquivos e pastas: só em pastas que você autorizou ("posso acessar Documentos?" → sim). Fica em `data/permissions.json`.
- Scripts: só da pasta `data/scripts/`, com aprovação presa ao **hash do conteúdo** (editou → pede de novo).
- Câmera e microfone têm botões e comandos de voz para desligar; ao desligar a câmera o dispositivo é **liberado**.
- Nada de áudio/imagem sai do computador. IA externa (`ai.provider: openai_compatible`) só envia texto e exige consentimento.
- Identificação de voz é opcional, exige consentimento e guarda só uma impressão numérica local (`data/voiceprint.json`).
- Todas as ações vão para `logs/actions.log` (JSON por linha).

## Compatibilidade

Prioridade: **Linux Mint (Cinnamon, X11)**. `jarvis check` mostra o que está disponível.

- **X11**: cursor via pyautogui (ou xdotool), janelas via wmctrl/xdotool/xprop. Suporte completo.
- **i3 (X11)**: detectado automaticamente (`jarvis check` mostra "Controle de janelas: i3") e controlado por `i3-msg`.
  Como o i3 é em mosaico, os gestos mudam de significado: maximizar = tela cheia; restaurar = sai da tela cheia;
  minimizar = envia ao *scratchpad* (volte com `$mod+minus`/`scratchpad show`); alternar janela = foco esquerda/direita;
  trocar de área = `workspace next/prev`; "mostrar área de trabalho" não existe no i3. Dica: o i3 segue o mouse
  (`focus_follows_mouse`), então o cursor controlado por gestos também muda o foco; para evitar, use
  `focus_follows_mouse no` no `~/.config/i3/config`. Para a janela do JARVIS ficar flutuante:
  `for_window [title="J.A.R.V.I.S"] floating enable`.
- **Wayland**: precisa de `ydotool` + `ydotoold` (acesso a /dev/uinput); janelas por atalhos (melhor esforço).
  O menu de aplicativos e a voz funcionam normalmente.
- Aplicativos são descobertos pelos arquivos `.desktop` (apt, Flatpak, Snap, ~/.local) — sem caminhos fixos.
  Funções como "navegador", "editor de código", "terminal" usam `apps.preferred` em `data/config.json`.

## Configuração (`data/config.json`, só o que mudar)

```json
{ "assistant": {"honorific": "senhor"},
  "voice": {"tts_volume": 0.9, "barge_in": false, "wake_words": ["jarvis", "jarbas"]},
  "vision": {"camera_index": 1, "process_fps": 20, "pinch_close": 0.30},
  "ai": {"model": "llama3.2:3b"} }
```

## Arquitetura

```
main.py            CLI (run, check, test-camera, test-voice, test-tts, ask, download-models)
config.py          configuração (dataclasses + JSON)
core/              assistant (orquestrador), command_handler (executor), actions, gesture_controller,
                   permissions (+auditoria, confirmações), memory, context, events (barramento), downloader
voice/             audio_manager, speech_recognition (Vosk), wake_word, text_to_speech, speaker_id
vision/            camera, hand_tracking (MediaPipe Tasks), gesture_recognition (lógica pura),
                   gesture_config, engine (thread)
automation/        applications, windows, mouse, keyboard, system, compat
ai/                intent_parser (regras + roteador LLM), model, ollama_client
interface/         window (Tkinter), dashboard, animations
tests/             69 testes (unittest)
```

Interpretação (`ai/`) e execução (`core/command_handler.py`) são separadas: o parser/IA produz `Intent`,
o `CommandHandler` valida argumentos, aplica o nível de risco e executa.

## Testes

```bash
python -m unittest discover -s tests -v
```

## Problemas comuns

- **Gestos errados / pinça não detecta**: `jarvis test-camera`, observe `pinca=` e `dedos=`, ajuste `pinch_close`/`pinch_open`. Boa luz e fundo simples ajudam muito.
- **Cursor treme**: reduza `vision.pointer_max_alpha` ou aumente `pointer_min_alpha` para mais/menos filtro.
- **Palavra "JARVIS" não reconhecida**: o modelo pequeno às vezes ouve outra coisa; veja o texto em `jarvis test-voice` e adicione em `voice.wake_words`. O modelo grande do Vosk melhora a precisão.
- **JARVIS se interrompe sozinho**: eco da caixa de som; use fones ou `voice.barge_in: false`.
- **Câmera não abre**: grupo `video` (`sudo usermod -aG video $USER`), `vision.camera_index`, outro app usando a câmera.
- **Voz robótica**: `./install.sh --piper` (ou `jarvis download-models --piper`).
