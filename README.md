# mkivideos

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ServiÃ§o/biblioteca portÃ¡vel de fila de vÃ­deos** â€” enfileira e processa a criaÃ§Ã£o de vÃ­deos
(skills `video-explicativo`, `videos-cursos-inema`, `video-demonstrativo`), com notificaÃ§Ã£o,
**estatÃ­sticas** e painel. Dois modos:

1. **ServiÃ§o autÃ´nomo (recomendado)** â€” daemon systemd prÃ³prio (banco, worker, dashboard).
   Outros serviÃ§os (openpcbot, openclaw, hermesâ€¦) viram **clientes finos**: sÃ³ **submetem** job
   e **consultam** a fila, via **CLI** (v1) ou **HTTP** (v2). NÃ£o carregam o motor. Ver [deploy/](deploy/README.md).
2. **Biblioteca embutida** â€” host-agnÃ³stico (ports & adapters): roda dentro do processo do host
   implementando `QueueStore` + `QueueDeps`. (Modo legado; o openpcbot migrou pro modo 1.)

> Por que existe: render de vÃ­deo (HyperFrames/FFmpeg + captura de frames no Chrome) satura CPU.
> A fila **serializa** o disparo (concorrÃªncia configurÃ¡vel, default 1) â€” vocÃª comanda, ela controla.
>
> **Worker background+poll (P7):** vÃ­deo profundo de curso = pipeline de 1â€“2h. Uma sessÃ£o de agente
> nÃ£o segura isso. Por job, o agente faz o **setup** e **dispara o render destacado** (emite `RENDER:`)
> e sai; o worker **vigia o arquivo** atÃ© ficar pronto. Ã‰ o que faz curso profundo **terminar** de verdade.

> ðŸ“š **Ecossistema:** a fila cobre 3 skills, mas o universo de criaÃ§Ã£o de vÃ­deo Ã© grande â€”
> **skills** (explicativo, demo, cursos, plan-editor, mdd, pixflow, remotion, 3d-animation,
> videoprodutorâ€¦), **motores** (HyperFrames, Remotion, pixflow, FFmpeg), **geradores IA**
> (cloud: Seedance/Kling/Runway/Veo/Luma/Sora Â· local: **SkyReels V3**), **infra DGX**
> (**VideosDGX**) e **apoio** (TTS inemavox/Kokoro/ElevenLabs Â· imagem flux2-klein/NanoBanana).
> CatÃ¡logo completo em **[docs/ecossistema-video.md](docs/ecossistema-video.md)** â€” referÃªncia
> para qualquer hub/UI/fila unificada.

---

## Skill, agente ou worker?

**Ã‰ um worker (serviÃ§o/daemon) â€” nÃ£o Ã© skill nem agente.** No sentido de IA, o mkivideos fica
*fora* da camada inteligente: Ã© cÃ³digo determinÃ­stico (Node/TypeScript) rodando como daemon
systemd.

| Categoria | Ã‰? | Por quÃª |
|---|---|---|
| **Skill** | âŒ | NÃ£o Ã© um pacote de instruÃ§Ãµes em `~/.claude/skills/`. Ele *nomeia* skills no prompt, mas nÃ£o Ã© uma. |
| **Agente** | âŒ | NÃ£o tem raciocÃ­nio, contexto nem LLM. "O host nÃ£o tem janela de contexto, Ã© sÃ³ cÃ³digo." |
| **Worker / serviÃ§o** | âœ… | Daemon systemd (`mkivideos.service`): fila SQLite + loop de tick + spawn de processo. Puro cÃ³digo. |

Ele **invoca** agentes (cada job dispara um `claude -p`, uma sessÃ£o-agente isolada), que por
sua vez **executam** uma skill. A hierarquia:

```
mkivideos            â† WORKER (daemon, cÃ³digo, sem IA)
   â””â”€ claude -p      â† AGENTE (sessÃ£o Claude isolada, com contexto prÃ³prio)
         â””â”€ skill    â† SKILL (video-explicativo, reel-edita-inemaâ€¦) que o agente executa
```

Ou seja: **um worker que despacha agentes, que por sua vez rodam skills.** Ã‰ a camada de
infra/orquestraÃ§Ã£o, nÃ£o a de inteligÃªncia.

---

## O que ele faz (os 4 verbos)

O mkivideos Ã© **sÃ³ um orquestrador de fila**. Ele **nÃ£o gera vÃ­deo, nÃ£o renderiza e nÃ£o
conhece skill nenhuma** alÃ©m do nome que costura no prompt â€” zero IA no host ("o host nÃ£o
tem janela de contexto, Ã© sÃ³ cÃ³digo: fila + tick"). Toda a inteligÃªncia mora nas skills
executadas por um `claude -p` isolado por job. A funÃ§Ã£o do serviÃ§o se resume a 4 verbos:

### 1. Enfileirar
Registra o job na tabela `video_jobs` do SQLite (fonte da verdade). Grava tudo que define
**o quÃª** e **pra quem**: `kind` (explicativo/curso/demo/transcrever/dublar/reel/reelinematds),
`input` (assunto ou link), destino (`dest`/`--pasta`), `chat_id`, e as flags `notify` e
`send_video` (`--enviar`). O host sÃ³ **submete** â€” determinÃ­stico, sem IA. Entra como `queued`.
Comandos: `mkivideos add â€¦`, e o `mkivideos plan <url>` que quebra um curso em N jobs.

### 2. Escalonar
Um **tick a cada 15s** varre a fila e reivindica o prÃ³ximo `queued`, respeitando a
**concorrÃªncia** (FIFO, default 1 â€” sÃ³ pega um novo se nenhum estiver `running`). Ã‰ o que
**serializa o disparo** e evita saturar a CPU com dois renders simultÃ¢neos. Cada job vira
um processo isolado; um nÃ£o vaza no contexto do outro.

### 3. Disparar
Monta o **prompt** pelo *builder* correspondente ao `kind` (`buildVideoPrompt` /
`buildInemavoxPrompt` / `buildReelPrompt` / `buildReelInematdsPrompt`), embutindo no texto o
nome da skill-destino (ex.: `` Use a skill `video-explicativo`â€¦ ``). Spawna
`claude -p` (`runAgent`) â€” uma sessÃ£o Claude autÃ´noma, de contexto prÃ³prio e descartÃ¡vel, que
roda a skill ponta-a-ponta. Como render de curso leva 1â€“2h e uma sessÃ£o nÃ£o segura isso, o
agente faz o **setup**, **dispara o render em background destacado** (emite `RENDER:`) e sai;
o worker entÃ£o **vigia o arquivo** (`waitForFile`) atÃ© o `.mp4` ficar pronto, o marcador
`.err` aparecer, ou estourar o timeout (2h).

### 4. Entregar / registrar
Ao ver o `RESULT:`/arquivo pronto, fecha o job por atÃ© 4 canais:
- **Banco** â€” `markDone(id, result_path)` (ou `markFailed(id, motivo)`). Canal canÃ´nico: quem
  enfileirou **puxa** o resultado por polling (`mkivideos get/status/stats`, dashboard `/videos`).
- **Mover** â€” se `--pasta`, `moveVideo` leva o artefato pra pasta/arquivo que o solicitante vigia.
- **Notificar** â€” se `notify=sempre` + `chat_id`, `sendMessage` avisa no Telegram (console no standalone).
- **Anexar** â€” se `--enviar` + `chat_id`, `sendDocument` manda o prÃ³prio `.mp4`/`.txt`/`.srt`.

> Em resumo: **fila persistente + agendador + spawn de agente + entrega do resultado.** Um
> "queue/cron manager" especializado em despachar jobs de vÃ­deo para sessÃµes Claude isoladas.

---

## Ãndice

- [Skill, agente ou worker?](#skill-agente-ou-worker)
- [O que ele faz (os 4 verbos)](#o-que-ele-faz-os-4-verbos)
- [Como funciona (visÃ£o geral)](#como-funciona-visÃ£o-geral)
- [Arquitetura: ports & adapters](#arquitetura-ports--adapters)
- [InstalaÃ§Ã£o](#instalaÃ§Ã£o)
- [Uso como biblioteca (dentro de um bot)](#uso-como-biblioteca-dentro-de-um-bot)
- [Uso standalone (sem bot)](#uso-standalone-sem-bot)
- [Dashboard portÃ¡vel](#dashboard-portÃ¡vel)
- [API](#api)
- [O contrato `RESULT:`](#o-contrato-result)
- [Comandos `/mkivideos` (no host Telegram)](#comandos-mkivideos-no-host-telegram)
- [Como outros serviÃ§os usam (integraÃ§Ã£o)](#como-outros-serviÃ§os-usam-integraÃ§Ã£o)
- [Render na GPU](#render-na-gpu)
- [Desenvolvimento](#desenvolvimento)
- [Status e backlog](#status-e-backlog)

---

## Como funciona (visÃ£o geral)

```
[VocÃª no Telegram]  /mkivideos explicativo "Teorema de Bayes" --enviar
        â”‚  (o host registra o comando â€” determinÃ­stico, sem IA)
        â–¼
[ QueueStore ]  â† a fila persistente (tabela video_jobs)
        â–²
        â”‚  tick a cada 15s (concorrÃªncia = 1)
[ processNextJob ]  â† o worker (deste pacote)
        â”‚  monta o prompt e chama runAgent()
        â–¼
[ runAgent ]  â† o host spawna uma sessÃ£o Claude Code AUTÃ”NOMA, isolada,
        â”‚        com janela de contexto prÃ³pria, que roda a skill ponta-a-ponta
        â–¼
output do agente termina com:  RESULT: /caminho/do/video.mp4
        â”‚  o worker captura o caminho (determinÃ­stico)
        â–¼
markDone â†’ notifica no Telegram â†’ (--enviar) anexa o .mp4 â†’ (--pasta) move pra lÃ¡
```

Pontos-chave:

- **ConcorrÃªncia = 1, FIFO.** O worker sÃ³ pega um job novo se nenhum estiver `running`.
- **Cada job roda isolado.** `runAgent` spawna um subprocesso Claude Code com **contexto
  prÃ³prio e descartÃ¡vel** â€” nÃ£o polui nem acumula no contexto do bot. Um job nÃ£o vaza no outro.
- **O host nÃ£o tem "janela de contexto".** Ã‰ sÃ³ cÃ³digo (fila + tick). Quem gasta contexto
  Ã© o subprocesso daquele job, que nasce e morre com ele.

---

## Arquitetura: ports & adapters

O **nÃºcleo** (parse, prompt, worker) nÃ£o sabe qual bot, banco ou transporte existe.
Ele fala com o mundo por **duas portas** que o host implementa:

| Porta | O que Ã© | Quem implementa |
|---|---|---|
| **`QueueStore`** | persistÃªncia da fila (enqueue, getNext, getRunning, markDoneâ€¦) | o host (sobre seu DB) â€” ou o `SqliteQueueStore` que vem aqui |
| **`QueueDeps`** | IO (runAgent, sendMessage, sendDocument, moveVideo) | o host (Telegram, Claude SDK, fsâ€¦) |

```
        â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ mkivideos (motor) â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
        â”‚  parseVideoCommand Â· buildVideoPrompt Â· extractResultPath â”‚
        â”‚  formatQueueList Â· mkiHelpText Â· processNextJob Â· initâ€¦   â”‚
        â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                        â”‚ usa                    â”‚ usa
                 â”Œâ”€â”€â”€â”€â”€â”€â–¼â”€â”€â”€â”€â”€â”€â”          â”Œâ”€â”€â”€â”€â”€â”€â”€â–¼â”€â”€â”€â”€â”€â”€â”€â”€â”
                 â”‚ QueueStore  â”‚          â”‚   QueueDeps    â”‚   â† portas (interfaces)
                 â””â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”˜          â””â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”˜
          implementado por                implementado por
        â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–¼â”€â”€â”€â”€â”€â”€â”      â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
        â”‚ openpcbot: seu SQLite â”‚      â”‚ openpcbot: grammy + Claude â”‚
        â”‚  (ou SqliteQueueStore)â”‚      â”‚  SDK + fs                  â”‚   â† adaptadores (host)
        â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜      â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

Trocar de host = reescrever sÃ³ os **adaptadores**. O nÃºcleo fica intacto.

---

## InstalaÃ§Ã£o

```bash
# como dependÃªncia de um host â€” git tag pinada (recomendado: cÃ³pia real, versÃ£o travada)
#   package.json: "mkivideos": "git+ssh://git@github.com/inematds/mkivideos.git#v0.1.0"
npm install
# (dev local rÃ¡pido, sem pinning: "mkivideos": "file:../mkivideos" â€” symlink pro folder)

# para hackear o prÃ³prio pacote
git clone git@github.com:inematds/mkivideos.git && cd mkivideos
npm install && npm run build && npm test
```

Requer Node 20+. O `SqliteQueueStore` usa `better-sqlite3` (binÃ¡rio nativo).

---

## Uso como biblioteca (dentro de um bot)

```ts
import { initVideoQueue, parseVideoCommand, formatQueueList, mkiHelpText } from 'mkivideos';
import { SqliteQueueStore } from 'mkivideos/sqlite-store'; // ou seu prÃ³prio QueueStore

const store = new SqliteQueueStore('/data/fila.db');

// 1) Quando chega um comando do usuÃ¡rio, enfileire:
const parsed = parseVideoCommand('explicativo Teorema de Bayes --enviar');
if (parsed.ok) {
  store.enqueue({
    skill: parsed.skill, input: parsed.input,
    opts: parsed.vertical || parsed.dest ? JSON.stringify({ vertical: parsed.vertical, dest: parsed.dest }) : null,
    notify: parsed.silent ? 'silencioso' : 'sempre',
    sendVideo: parsed.send, chatId: '12345',
  });
}

// 2) Suba o worker uma vez (tick de 15s, concorrÃªncia = 1):
store.failStaleRunning(); // limpa jobs Ã³rfÃ£os de um restart
const stop = initVideoQueue(store, {
  runAgent:    (prompt) => spawnClaudeCode(prompt),          // seu spawn â†’ { text }
  sendMessage: (chatId, text) => telegram.send(chatId, text),
  sendDocument:(chatId, path) => telegram.sendFile(chatId, path),
  moveVideo:   (src, dest) => moveFile(src, dest),           // â†’ caminho final
});
// stop() para o tick (shutdown gracioso)
```

---

## Uso standalone (sem bot)

Desde a **v0.2.0** o pacote traz um **runner pronto** (`bin: mkivideos`): CLI pra enfileirar/
consultar + um daemon que processa a fila (1 por vez) com `runAgent` via `claude -p`,
notificaÃ§Ã£o no console e dashboard opcional. Sem Telegram, sem escrever cola.

```bash
# enfileirar (--curso/--modulo agrupam nas estatÃ­sticas e no nome do arquivo P4)
mkivideos add explicativo "Teorema de Bayes" --enviar
mkivideos add curso https://meu-curso --curso skills-craft --modulo t1m1-o-que-e-uma-skill

# PLANNER (curso â†’ fila): mapeia e enfileira 1 job de vÃ­deo por peÃ§a â€” "manda a URL e esquece"
mkivideos plan https://meu-curso        # classifica + decompÃµe (landing/trilhas/mÃ³dulos) em N jobs 'video'

# consultar
mkivideos fila
mkivideos stats              # status + por curso (X/Y) + ETA + throughput
mkivideos status <id>        # detalhe de um job
mkivideos get <id>           # sÃ³ o caminho do .mp4 (vazio se nÃ£o pronto)
mkivideos cancelar <id>

# rodar o daemon (worker background+poll + dashboard)
mkivideos run --port 3142 --token segredo --concurrency 1 --render-dir /caminho/absoluto/renders
#   â†’ http://localhost:3142/videos?token=segredo  (fila + estatÃ­sticas + mÃ¡quina)

# env: MKIVIDEOS_DB (banco) Â· MKIVIDEOS_CONCURRENCY Â· MKIVIDEOS_RENDER_DIR
MKIVIDEOS_DB=/data/fila.db MKIVIDEOS_CONCURRENCY=2 MKIVIDEOS_RENDER_DIR=/data/renders mkivideos run --port 3142
```

> Em produÃ§Ã£o use o **systemd user unit** em [`deploy/`](deploy/README.md) (`mkivideos.service`).

> âš ï¸ **`--render-dir`/`MKIVIDEOS_RENDER_DIR` PRECISA ser caminho absoluto em produÃ§Ã£o.**
> O default (`'renders'`, relativo â€” `src/cli.ts`/`src/queue.ts`) funciona bem quando Ã© o
> prÃ³prio worker que resolve o caminho (seu cwd Ã© sempre a raiz do pacote), mas o
> `result_path` Ã© gravado **como veio** no banco â€” se outro processo (ex.: o watcher de um
> bot integrador, que roda com outro cwd) tentar abrir esse caminho relativo, dÃ¡ `ENOENT`
> mesmo com o arquivo existindo de verdade em disco. **Incidente real (2026-07-19,
> inematds/mkivideos + inematds/inemaccvbot)**: o worker foi reiniciado via `nohup node
> dist/cli.js run ...` direto (pra aplicar uma mudanÃ§a de cÃ³digo), pulando os `Environment=`
> do unit systemd â€” inclusive `MKIVIDEOS_RENDER_DIR`. 5 jobs (#120â€“124) gravaram
> `result_path` relativo e falharam na cÃ³pia pro destino (`yt-pub-livesN`) feita pelo
> `inemaccvbot`, mesmo com os `.mp4` intactos em `renders/`. **LiÃ§Ã£o: nunca suba o worker
> com `nohup`/`node dist/cli.js` direto em produÃ§Ã£o â€” sempre `systemctl --user
> restart mkivideos.service` (ou o unit equivalente), mesmo sÃ³ pra pegar um build novo.**

PrÃ©-requisitos na mÃ¡quina: `claude` CLI **logado**, as 3 skills de vÃ­deo em `~/.claude/skills/`,
e a stack de render (HyperFrames/FFmpeg/Chrome/TTS/GPU). Sem bin (via lib), monte os deps
vocÃª mesmo â€” veja [Uso como biblioteca](#uso-como-biblioteca-dentro-de-um-bot).

---

## Dashboard portÃ¡vel

Desde a **v0.2.0** o painel Ã© parte do pacote (`mkivideos/dashboard`) â€” qualquer host ganha:

```ts
import { createDashboardServer, getVideoDashboardHtml } from 'mkivideos/dashboard';

// (a) servidor standalone sem dependÃªncias (node:http):
createDashboardServer(store, { port: 3141, token: 'segredo' });
//   GET /videos Â· GET /api/video-jobs Â· POST /api/video-jobs/:id/cancel

// (b) ou pegue sÃ³ o HTML e plugue na sua prÃ³pria rota (Hono/Express/â€¦):
app.get('/videos', (c) => c.html(getVideoDashboardHtml(MEU_TOKEN)));
```

Mostra os jobs (status colorido), atualiza a cada 5s, cancela os que estÃ£o na fila.
O `mkivideos run --port` jÃ¡ sobe esse painel.

---

## API

Exports principais (`import { â€¦ } from 'mkivideos'`):

| SÃ­mbolo | Tipo | O que faz |
|---|---|---|
| `parseVideoCommand(raw)` | `ParsedCommand` | texto do comando â†’ `{skill,input,vertical,send,silent,dest}` ou `{ok:false,error}` |
| `buildVideoPrompt({skill,input,vertical}, outPath?)` | `string` | prompt autÃ´nomo. Sem `outPath`: sÃ­ncrono (`RESULT:`). Com `outPath`: background+poll (`RENDER:`) |
| `extractResultPath(text)` | `string\|null` | captura o `.mp4` da Ãºltima linha `RESULT:` (modo sÃ­ncrono) |
| `extractRenderTarget(text)` | `string\|null` | captura o alvo da Ãºltima linha `RENDER:` (modo background+poll) |
| `buildOutputName(job)` | `string` | nome de saÃ­da P4: `<curso>-<modulo>-<16\|9>.mp4` (usa course/module/opts) |
| `slugify(s)` | `string` | slug seguro pra nome de arquivo |
| `formatQueueList(jobs)` | `string` | render da fila ativa para `/mkivideos fila` |
| `mkiHelpText()` | `string` | texto de ajuda (HTML) |
| `processNextJob(store, deps, opts?)` | `Promise<void>` | processa **1** job (respeita `opts.concurrency`, `opts.background`) |
| `initVideoQueue(store, deps, opts?)` | `() => void` | liga o tick. `opts` = `intervalMs` (number, legado) ou `{concurrency, background, renderDir, pollTimeoutMs, intervalMs}` |

Tipos: `VideoJob` (+ `course`/`module`/`render_target`), `EnqueueInput`, `QueueStore` (+ `runningCount`/`listRunning`/`setRenderTarget`/`stats`), `QueueDeps` (+ `waitForFile?`), `QueueStats`, `WorkerOptions`, `ParsedCommand`.

Store default (`import { SqliteQueueStore } from 'mkivideos/sqlite-store'`): implementa
`QueueStore` com `better-sqlite3`. Construtor: `new SqliteQueueStore(path = ':memory:')`.

Dashboard (`import { â€¦ } from 'mkivideos/dashboard'`): `getVideoDashboardHtml(token?)` (a
pÃ¡gina) e `createDashboardServer(store, {port?, token?})` (servidor HTTP sem deps).

Bin (`mkivideos`): runner standalone â€” `add` Â· `fila` Â· `cancelar <id>` Â· `run [--port] [--token]`.

### Flags de comando

| Flag | Efeito |
|---|---|
| `--vertical` | gera 9:16 (Shorts/Reels) em vez do padrÃ£o da skill |
| `--enviar` | anexa o `.mp4` ao terminar (`sendDocument`) |
| `--silencioso` | nÃ£o notifica; job sÃ³ visÃ­vel no painel |
| `--pasta <caminho>` | move o `.mp4` final pra essa pasta (ou caminho `.mp4` completo) |

---

## O contrato `RESULT:`

Ã‰ o que mantÃ©m o worker **desacoplado da skill**. O prompt autÃ´nomo termina pedindo:

- Sucesso â†’ Ãºltima linha **exatamente** `RESULT: <caminho absoluto do .mp4>`
- Falha â†’ Ãºltima linha `ERRO: <motivo>`

`extractResultPath` pega a **Ãºltima** linha `RESULT:` (case-insensitive, sÃ³ `\S+\.mp4`).
Sem `RESULT:`, o worker marca o job como `failed` com o motivo do `ERRO:` (ou genÃ©rico)
e **libera a fila** â€” um job que quebra nunca trava o prÃ³ximo.

---

## Comandos `/mkivideos` (no host Telegram)

Comando Ãºnico com subcomandos (use `/mkivideos help` para ver tudo):

| Comando | AÃ§Ã£o |
|---|---|
| `/mkivideos explicativo <assunto>` | enfileira vÃ­deo explicativo |
| `/mkivideos curso <link>` | enfileira vÃ­deo de curso INEMA |
| `/mkivideos demo <link do app>` | enfileira vÃ­deo demonstrativo |
| `/mkivideos fila` | mostra a fila (running + queued) |
| `/mkivideos fila cancelar <id>` | cancela um job ainda na fila |
| `/mkivideos help` | ajuda e parÃ¢metros |

---

## Como outros serviÃ§os usam (integraÃ§Ã£o)

mkivideos roda como **serviÃ§o autÃ´nomo** (`mkivideos run`, daemon systemd â€” ver [deploy/](deploy/README.md)).
Qualquer outro serviÃ§o fala com ele de trÃªs jeitos:

### (A) Cliente CLI â€” v1 (recomendado, mesma mÃ¡quina)

O serviÃ§o cliente shella o binÃ¡rio `mkivideos` contra o **banco compartilhado** (`MKIVIDEOS_DB`).
Ã‰ o padrÃ£o usado pelo openpcbot â€” um wrapper fino `mki.sh` (espelha o `vox.sh` do inemavox):

```bash
mki.sh add curso <link> --curso skills-craft --modulo t1m1-o-que-e-uma-skill   # submete
mki.sh fila            # lista running + queued
mki.sh stats           # status + por curso (X/Y) + ETA + throughput
mki.sh status <id>     # detalhe de um job
mki.sh get <id>        # caminho do .mp4 (vazio se nÃ£o pronto)
mki.sh cancelar <id>
mki.sh ping            # daemon vivo?
```

`add`/consultas funcionam sÃ³ com o binÃ¡rio + DB; quem **processa** Ã© o daemon (`mkivideos run`).

### (B) Cliente HTTP â€” v2 (planejado, mÃ¡quinas diferentes)

O daemon jÃ¡ expÃµe o dashboard + JSON read-only:
`GET /api/video-jobs`, `GET /api/stats`, `POST /api/video-jobs/:id/cancel` (na `--port`, com `?token=`).
**Falta** (v2) o `POST /jobs` de escrita pra submeter por HTTP sem CLI. AÃ­ clientes em outra mÃ¡quina
(ou sem shell) submetem por rede.

### (C) Biblioteca embutida â€” ports & adapters (modo legado)

Pra rodar o motor **dentro** do processo (sem daemon separado), implemente as duas portas e suba o tick:

1. **`QueueStore`** â€” sobre o DB do host (ou use `SqliteQueueStore`).
2. **`QueueDeps`** â€” `runAgent`, `sendMessage`, `sendDocument`, `moveVideo` (+ `waitForFile` p/ background+poll).
3. Registre o comando chamando `parseVideoCommand` + `store.enqueue`.
4. `initVideoQueue(store, deps, { concurrency, background: true })` no boot (e `store.failStaleRunning()` antes).

O nÃºcleo nÃ£o muda â€” vocÃª escreve sÃ³ as **bordas**.

### Quem migrou: openpcbot (cliente fino)

O [openpcbot](https://github.com/inematds/openpcbot) **deixou de importar o motor** (modo C â†’ modo A):
removeu `initVideoQueue`/`video-store.ts`/funÃ§Ãµes de fila e a dependÃªncia `mkivideos`. O comando
`/mkivideos` e o painel `/videos` agora **chamam o daemon** via `skills/mkivideos/mki.sh` (CLI) e
proxy HTTP (`/api/video-jobs` â†’ `:3142`). O bot ficou mais leve â€” nÃ£o segura render nem memÃ³ria da fila.

---

## Render na GPU

`buildVideoPrompt` instrui o agente a renderizar na GPU com fallback pro CPU:

```bash
npx hyperframes render --quality high --gpu --browser-gpu   # timeout 900
# se o .mp4 sair vazio (GPU falhar):
npx hyperframes render --quality high                        # fallback CPU
```

A GPU absorve TTS/rasterizaÃ§Ã£o/encode (NVENC); a **captura de frames continua na CPU** â€”
por isso a fila (1 por vez) Ã© o que de fato evita sobrecarga; a GPU sÃ³ acelera cada job.
LÃ³gica de referÃªncia: `videos-explicativos/fep-videos/render-modulo.sh`.

---

## Desenvolvimento

```bash
npm install        # instala deps (compila better-sqlite3)
npm run build      # tsc â†’ dist/ (com .d.ts)
npm test           # vitest (nÃºcleo + store)
npm run typecheck  # tsc --noEmit
```

Estrutura:

```
src/
  types.ts          # VideoJob, QueueStore, QueueDeps, ParsedCommand, EnqueueInput
  queue.ts          # parse/prompt/extract/format/help + processNextJob/initVideoQueue
  sqlite-store.ts   # SqliteQueueStore (store default, standalone)
  index.ts          # barrel de exports
  *.test.ts         # vitest
docs/superpowers/   # spec + planos de design
```

---

## Status e backlog

- âœ… **v1**: fila `/mkivideos` em produÃ§Ã£o no openpcbot (FIFO, 1 por vez, painel, `--pasta`,
  recuperaÃ§Ã£o de job Ã³rfÃ£o no boot).
- âœ… **Fase 2** (v0.1.0): motor extraÃ­do para este pacote; openpcbot importa (git tag pinada).
- âœ… **v0.2.0**: **runner standalone** (bin `mkivideos`) + **dashboard portÃ¡vel** (`mkivideos/dashboard`).
- âœ… **v0.3.0 (serviÃ§o autÃ´nomo):**
  - **Worker background+poll (P7)** â€” agente dispara render destacado (`RENDER:`), worker vigia o arquivo (`waitForFile`).
  - **ConcorrÃªncia configurÃ¡vel** (`MKIVIDEOS_CONCURRENCY` / `--concurrency`).
  - **EstatÃ­sticas** â€” `store.stats()`, dashboard com por-curso (X/Y), processandoÃ—espera, ETA, throughput, mÃ¡quina; CLI `stats`/`status`/`get`.
  - **Metadados course/module** + naming P4 (`buildOutputName` â†’ `<curso>-<modulo>-<16|9>.mp4`); `add --curso/--modulo`.
  - **systemd** `deploy/mkivideos.service`; **openpcbot virou cliente fino** (CLI, sem motor in-process).
- âœ… **v0.4.0 (planner / decomposiÃ§Ã£o):** job `kind: 'plan'` â€” o agente classifica o input, escolhe a skill,
  mapeia a estrutura (curso â†’ mÃ³dulos) e **enfileira 1 job `video` por peÃ§a** (landing/trilhas/mÃ³dulos),
  cada um linkado por `parent_id`. Resolve o curso autÃ´nomo sem cair no P7 (1 job = 1 etapa). CLI `mkivideos plan <url>`.
  *Worker e parsing testados; o comportamento do agente planner ao vivo (mapear + emitir `ENQUEUE:`) precisa de validaÃ§Ã£o em produÃ§Ã£o.*
- â³ **Backlog**:
  - **Transporte HTTP v2** â€” `POST /jobs` de escrita (submeter por rede, mÃ¡quinas diferentes).
  - Notificar o cliente no done (hoje o daemon notifica no console; falta callback/webhook pro Telegram do bot).
  - Trava global de render via lock; prioridade/retry; dropar a tabela `video_jobs` dormente do openpcbot.
  - **Destino do job first-class:** hoje jÃ¡ existe `--pasta <dir|.mp4>` (move o `.mp4` no fim). Falta: tornar o destino uma opÃ§Ã£o de submissÃ£o de primeira classe (escolher pasta/mover ao enviar o job), um **default por curso** (todos os vÃ­deos do curso caem na mesma pasta) e expor isso no cliente (`mki.sh`)/painel.

Spec e planos detalhados em [`docs/superpowers/`](docs/superpowers/).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>