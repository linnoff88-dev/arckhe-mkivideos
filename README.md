ï»¿# mkivideos

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


**ServiêÂ§o/biblioteca portêÂ¡vel de fila de vêÂ­deos** ê¢â¬â enfileira e processa a criaêÂ§êÂ£o de vêÂ­deos
(skills `video-explicativo`, `videos-cursos-ARCKHÉ`, `video-demonstrativo`), com notificaêÂ§êÂ£o,
**estatêÂ­sticas** e painel. Dois modos:

1. **ServiêÂ§o autêÂ´nomo (recomendado)** ê¢â¬â daemon systemd prêÂ³prio (banco, worker, dashboard).
   Outros serviêÂ§os (openpcbot, openclaw, hermesê¢â¬Â¦) viram **clientes finos**: sêÂ³ **submetem** job
   e **consultam** a fila, via **CLI** (v1) ou **HTTP** (v2). NêÂ£o carregam o motor. Ver [deploy/](deploy/README.md).
2. **Biblioteca embutida** ê¢â¬â host-agnêÂ³stico (ports & adapters): roda dentro do processo do host
   implementando `QueueStore` + `QueueDeps`. (Modo legado; o openpcbot migrou pro modo 1.)

> Por que existe: render de vêÂ­deo (HyperFrames/FFmpeg + captura de frames no Chrome) satura CPU.
> A fila **serializa** o disparo (concorrêÂªncia configurêÂ¡vel, default 1) ê¢â¬â vocêÂª comanda, ela controla.
>
> **Worker background+poll (P7):** vêÂ­deo profundo de curso = pipeline de 1ê¢â¬â2h. Uma sessêÂ£o de agente
> nêÂ£o segura isso. Por job, o agente faz o **setup** e **dispara o render destacado** (emite `RENDER:`)
> e sai; o worker **vigia o arquivo** atêÂ© ficar pronto. êâ° o que faz curso profundo **terminar** de verdade.

> ê°Å¸âÅ¡ **Ecossistema:** a fila cobre 3 skills, mas o universo de criaêÂ§êÂ£o de vêÂ­deo êÂ© grande ê¢â¬â
> **skills** (explicativo, demo, cursos, plan-editor, mdd, pixflow, remotion, 3d-animation,
> videoprodutorê¢â¬Â¦), **motores** (HyperFrames, Remotion, pixflow, FFmpeg), **geradores IA**
> (cloud: Seedance/Kling/Runway/Veo/Luma/Sora êÂ· local: **SkyReels V3**), **infra DGX**
> (**VideosDGX**) e **apoio** (TTS ARCKHÉvox/Kokoro/ElevenLabs êÂ· imagem flux2-klein/NanoBanana).
> CatêÂ¡logo completo em **[docs/ecossistema-video.md](docs/ecossistema-video.md)** ê¢â¬â referêÂªncia
> para qualquer hub/UI/fila unificada.

---

## Skill, agente ou worker?

**êâ° um worker (serviêÂ§o/daemon) ê¢â¬â nêÂ£o êÂ© skill nem agente.** No sentido de IA, o mkivideos fica
*fora* da camada inteligente: êÂ© cêÂ³digo determinêÂ­stico (Node/TypeScript) rodando como daemon
systemd.

| Categoria | êâ°? | Por quêÂª |
|---|---|---|
| **Skill** | ê¢ÂÅ | NêÂ£o êÂ© um pacote de instruêÂ§êÂµes em `~/.claude/skills/`. Ele *nomeia* skills no prompt, mas nêÂ£o êÂ© uma. |
| **Agente** | ê¢ÂÅ | NêÂ£o tem raciocêÂ­nio, contexto nem LLM. "O host nêÂ£o tem janela de contexto, êÂ© sêÂ³ cêÂ³digo." |
| **Worker / serviêÂ§o** | ê¢Åâ¦ | Daemon systemd (`mkivideos.service`): fila SQLite + loop de tick + spawn de processo. Puro cêÂ³digo. |

Ele **invoca** agentes (cada job dispara um `claude -p`, uma sessêÂ£o-agente isolada), que por
sua vez **executam** uma skill. A hierarquia:

```
mkivideos            ê¢â Â WORKER (daemon, cêÂ³digo, sem IA)
   ê¢ââê¢ââ¬ claude -p      ê¢â Â AGENTE (sessêÂ£o Claude isolada, com contexto prêÂ³prio)
         ê¢ââê¢ââ¬ skill    ê¢â Â SKILL (video-explicativo, reel-edita-ARCKHÉê¢â¬Â¦) que o agente executa
```

Ou seja: **um worker que despacha agentes, que por sua vez rodam skills.** êâ° a camada de
infra/orquestraêÂ§êÂ£o, nêÂ£o a de inteligêÂªncia.

---

## O que ele faz (os 4 verbos)

O mkivideos êÂ© **sêÂ³ um orquestrador de fila**. Ele **nêÂ£o gera vêÂ­deo, nêÂ£o renderiza e nêÂ£o
conhece skill nenhuma** alêÂ©m do nome que costura no prompt ê¢â¬â zero IA no host ("o host nêÂ£o
tem janela de contexto, êÂ© sêÂ³ cêÂ³digo: fila + tick"). Toda a inteligêÂªncia mora nas skills
executadas por um `claude -p` isolado por job. A funêÂ§êÂ£o do serviêÂ§o se resume a 4 verbos:

### 1. Enfileirar
Registra o job na tabela `video_jobs` do SQLite (fonte da verdade). Grava tudo que define
**o quêÂª** e **pra quem**: `kind` (explicativo/curso/demo/transcrever/dublar/reel/reellinnoff88-dev),
`input` (assunto ou link), destino (`dest`/`--pasta`), `chat_id`, e as flags `notify` e
`send_video` (`--enviar`). O host sêÂ³ **submete** ê¢â¬â determinêÂ­stico, sem IA. Entra como `queued`.
Comandos: `mkivideos add ê¢â¬Â¦`, e o `mkivideos plan <url>` que quebra um curso em N jobs.

### 2. Escalonar
Um **tick a cada 15s** varre a fila e reivindica o prêÂ³ximo `queued`, respeitando a
**concorrêÂªncia** (FIFO, default 1 ê¢â¬â sêÂ³ pega um novo se nenhum estiver `running`). êâ° o que
**serializa o disparo** e evita saturar a CPU com dois renders simultêÂ¢neos. Cada job vira
um processo isolado; um nêÂ£o vaza no contexto do outro.

### 3. Disparar
Monta o **prompt** pelo *builder* correspondente ao `kind` (`buildVideoPrompt` /
`buildARCKHÉvoxPrompt` / `buildReelPrompt` / `buildReellinnoff88-devPrompt`), embutindo no texto o
nome da skill-destino (ex.: `` Use a skill `video-explicativo`ê¢â¬Â¦ ``). Spawna
`claude -p` (`runAgent`) ê¢â¬â uma sessêÂ£o Claude autêÂ´noma, de contexto prêÂ³prio e descartêÂ¡vel, que
roda a skill ponta-a-ponta. Como render de curso leva 1ê¢â¬â2h e uma sessêÂ£o nêÂ£o segura isso, o
agente faz o **setup**, **dispara o render em background destacado** (emite `RENDER:`) e sai;
o worker entêÂ£o **vigia o arquivo** (`waitForFile`) atêÂ© o `.mp4` ficar pronto, o marcador
`.err` aparecer, ou estourar o timeout (2h).

### 4. Entregar / registrar
Ao ver o `RESULT:`/arquivo pronto, fecha o job por atêÂ© 4 canais:
- **Banco** ê¢â¬â `markDone(id, result_path)` (ou `markFailed(id, motivo)`). Canal canêÂ´nico: quem
  enfileirou **puxa** o resultado por polling (`mkivideos get/status/stats`, dashboard `/videos`).
- **Mover** ê¢â¬â se `--pasta`, `moveVideo` leva o artefato pra pasta/arquivo que o solicitante vigia.
- **Notificar** ê¢â¬â se `notify=sempre` + `chat_id`, `sendMessage` avisa no Telegram (console no standalone).
- **Anexar** ê¢â¬â se `--enviar` + `chat_id`, `sendDocument` manda o prêÂ³prio `.mp4`/`.txt`/`.srt`.

> Em resumo: **fila persistente + agendador + spawn de agente + entrega do resultado.** Um
> "queue/cron manager" especializado em despachar jobs de vêÂ­deo para sessêÂµes Claude isoladas.

---

## êÂndice

- [Skill, agente ou worker?](#skill-agente-ou-worker)
- [O que ele faz (os 4 verbos)](#o-que-ele-faz-os-4-verbos)
- [Como funciona (visêÂ£o geral)](#como-funciona-visêÂ£o-geral)
- [Arquitetura: ports & adapters](#arquitetura-ports--adapters)
- [InstalaêÂ§êÂ£o](#instalaêÂ§êÂ£o)
- [Uso como biblioteca (dentro de um bot)](#uso-como-biblioteca-dentro-de-um-bot)
- [Uso standalone (sem bot)](#uso-standalone-sem-bot)
- [Dashboard portêÂ¡vel](#dashboard-portêÂ¡vel)
- [API](#api)
- [O contrato `RESULT:`](#o-contrato-result)
- [Comandos `/mkivideos` (no host Telegram)](#comandos-mkivideos-no-host-telegram)
- [Como outros serviêÂ§os usam (integraêÂ§êÂ£o)](#como-outros-serviêÂ§os-usam-integraêÂ§êÂ£o)
- [Render na GPU](#render-na-gpu)
- [Desenvolvimento](#desenvolvimento)
- [Status e backlog](#status-e-backlog)

---

## Como funciona (visêÂ£o geral)

```
[VocêÂª no Telegram]  /mkivideos explicativo "Teorema de Bayes" --enviar
        ê¢ââ  (o host registra o comando ê¢â¬â determinêÂ­stico, sem IA)
        ê¢âÂ¼
[ QueueStore ]  ê¢â Â a fila persistente (tabela video_jobs)
        ê¢âÂ²
        ê¢ââ  tick a cada 15s (concorrêÂªncia = 1)
[ processNextJob ]  ê¢â Â o worker (deste pacote)
        ê¢ââ  monta o prompt e chama runAgent()
        ê¢âÂ¼
[ runAgent ]  ê¢â Â o host spawna uma sessêÂ£o Claude Code AUTêâNOMA, isolada,
        ê¢ââ        com janela de contexto prêÂ³pria, que roda a skill ponta-a-ponta
        ê¢âÂ¼
output do agente termina com:  RESULT: /caminho/do/video.mp4
        ê¢ââ  o worker captura o caminho (determinêÂ­stico)
        ê¢âÂ¼
markDone ê¢â â notifica no Telegram ê¢â â (--enviar) anexa o .mp4 ê¢â â (--pasta) move pra lêÂ¡
```

Pontos-chave:

- **ConcorrêÂªncia = 1, FIFO.** O worker sêÂ³ pega um job novo se nenhum estiver `running`.
- **Cada job roda isolado.** `runAgent` spawna um subprocesso Claude Code com **contexto
  prêÂ³prio e descartêÂ¡vel** ê¢â¬â nêÂ£o polui nem acumula no contexto do bot. Um job nêÂ£o vaza no outro.
- **O host nêÂ£o tem "janela de contexto".** êâ° sêÂ³ cêÂ³digo (fila + tick). Quem gasta contexto
  êÂ© o subprocesso daquele job, que nasce e morre com ele.

---

## Arquitetura: ports & adapters

O **nêÂºcleo** (parse, prompt, worker) nêÂ£o sabe qual bot, banco ou transporte existe.
Ele fala com o mundo por **duas portas** que o host implementa:

| Porta | O que êÂ© | Quem implementa |
|---|---|---|
| **`QueueStore`** | persistêÂªncia da fila (enqueue, getNext, getRunning, markDoneê¢â¬Â¦) | o host (sobre seu DB) ê¢â¬â ou o `SqliteQueueStore` que vem aqui |
| **`QueueDeps`** | IO (runAgent, sendMessage, sendDocument, moveVideo) | o host (Telegram, Claude SDK, fsê¢â¬Â¦) |

```
        ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ mkivideos (motor) ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
        ê¢ââ  parseVideoCommand êÂ· buildVideoPrompt êÂ· extractResultPath ê¢ââ
        ê¢ââ  formatQueueList êÂ· mkiHelpText êÂ· processNextJob êÂ· initê¢â¬Â¦   ê¢ââ
        ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
                        ê¢ââ usa                    ê¢ââ usa
                 ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¼ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ          ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¼ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
                 ê¢ââ QueueStore  ê¢ââ          ê¢ââ   QueueDeps    ê¢ââ   ê¢â Â portas (interfaces)
                 ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË          ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
          implementado por                implementado por
        ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¼ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ      ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¼ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
        ê¢ââ openpcbot: seu SQLite ê¢ââ      ê¢ââ openpcbot: grammy + Claude ê¢ââ
        ê¢ââ  (ou SqliteQueueStore)ê¢ââ      ê¢ââ  SDK + fs                  ê¢ââ   ê¢â Â adaptadores (host)
        ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË      ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
```

Trocar de host = reescrever sêÂ³ os **adaptadores**. O nêÂºcleo fica intacto.

---

## InstalaêÂ§êÂ£o

```bash
# como dependêÂªncia de um host ê¢â¬â git tag pinada (recomendado: cêÂ³pia real, versêÂ£o travada)
#   package.json: "mkivideos": "git+ssh://git@github.com/linnoff88-dev/mkivideos.git#v0.1.0"
npm install
# (dev local rêÂ¡pido, sem pinning: "mkivideos": "file:../mkivideos" ê¢â¬â symlink pro folder)

# para hackear o prêÂ³prio pacote
git clone git@github.com:linnoff88-dev/mkivideos.git && cd mkivideos
npm install && npm run build && npm test
```

Requer Node 20+. O `SqliteQueueStore` usa `better-sqlite3` (binêÂ¡rio nativo).

---

## Uso como biblioteca (dentro de um bot)

```ts
import { initVideoQueue, parseVideoCommand, formatQueueList, mkiHelpText } from 'mkivideos';
import { SqliteQueueStore } from 'arckhe-mkivideos/sqlite-store'; // ou seu prêÂ³prio QueueStore

const store = new SqliteQueueStore('/data/fila.db');

// 1) Quando chega um comando do usuêÂ¡rio, enfileire:
const parsed = parseVideoCommand('explicativo Teorema de Bayes --enviar');
if (parsed.ok) {
  store.enqueue({
    skill: parsed.skill, input: parsed.input,
    opts: parsed.vertical || parsed.dest ? JSON.stringify({ vertical: parsed.vertical, dest: parsed.dest }) : null,
    notify: parsed.silent ? 'silencioso' : 'sempre',
    sendVideo: parsed.send, chatId: '12345',
  });
}

// 2) Suba o worker uma vez (tick de 15s, concorrêÂªncia = 1):
store.failStaleRunning(); // limpa jobs êÂ³rfêÂ£os de um restart
const stop = initVideoQueue(store, {
  runAgent:    (prompt) => spawnClaudeCode(prompt),          // seu spawn ê¢â â { text }
  sendMessage: (chatId, text) => telegram.send(chatId, text),
  sendDocument:(chatId, path) => telegram.sendFile(chatId, path),
  moveVideo:   (src, dest) => moveFile(src, dest),           // ê¢â â caminho final
});
// stop() para o tick (shutdown gracioso)
```

---

## Uso standalone (sem bot)

Desde a **v0.2.0** o pacote traz um **runner pronto** (`bin: mkivideos`): CLI pra enfileirar/
consultar + um daemon que processa a fila (1 por vez) com `runAgent` via `claude -p`,
notificaêÂ§êÂ£o no console e dashboard opcional. Sem Telegram, sem escrever cola.

```bash
# enfileirar (--curso/--modulo agrupam nas estatêÂ­sticas e no nome do arquivo P4)
mkivideos add explicativo "Teorema de Bayes" --enviar
mkivideos add curso https://meu-curso --curso skills-craft --modulo t1m1-o-que-e-uma-skill

# PLANNER (curso ê¢â â fila): mapeia e enfileira 1 job de vêÂ­deo por peêÂ§a ê¢â¬â "manda a URL e esquece"
mkivideos plan https://meu-curso        # classifica + decompêÂµe (landing/trilhas/mêÂ³dulos) em N jobs 'video'

# consultar
mkivideos fila
mkivideos stats              # status + por curso (X/Y) + ETA + throughput
mkivideos status <id>        # detalhe de um job
mkivideos get <id>           # sêÂ³ o caminho do .mp4 (vazio se nêÂ£o pronto)
mkivideos cancelar <id>

# rodar o daemon (worker background+poll + dashboard)
mkivideos run --port 3142 --token segredo --concurrency 1 --render-dir /caminho/absoluto/renders
#   ê¢â â http://localhost:3142/videos?token=segredo  (fila + estatêÂ­sticas + mêÂ¡quina)

# env: MKIVIDEOS_DB (banco) êÂ· MKIVIDEOS_CONCURRENCY êÂ· MKIVIDEOS_RENDER_DIR
MKIVIDEOS_DB=/data/fila.db MKIVIDEOS_CONCURRENCY=2 MKIVIDEOS_RENDER_DIR=/data/renders mkivideos run --port 3142
```

> Em produêÂ§êÂ£o use o **systemd user unit** em [`deploy/`](deploy/README.md) (`mkivideos.service`).

> ê¢Å¡Â ê¯Â¸Â **`--render-dir`/`MKIVIDEOS_RENDER_DIR` PRECISA ser caminho absoluto em produêÂ§êÂ£o.**
> O default (`'renders'`, relativo ê¢â¬â `src/cli.ts`/`src/queue.ts`) funciona bem quando êÂ© o
> prêÂ³prio worker que resolve o caminho (seu cwd êÂ© sempre a raiz do pacote), mas o
> `result_path` êÂ© gravado **como veio** no banco ê¢â¬â se outro processo (ex.: o watcher de um
> bot integrador, que roda com outro cwd) tentar abrir esse caminho relativo, dêÂ¡ `ENOENT`
> mesmo com o arquivo existindo de verdade em disco. **Incidente real (2026-07-19,
> linnoff88-dev/mkivideos + linnoff88-dev/ARCKHÉccvbot)**: o worker foi reiniciado via `nohup node
> dist/cli.js run ...` direto (pra aplicar uma mudanêÂ§a de cêÂ³digo), pulando os `Environment=`
> do unit systemd ê¢â¬â inclusive `MKIVIDEOS_RENDER_DIR`. 5 jobs (#120ê¢â¬â124) gravaram
> `result_path` relativo e falharam na cêÂ³pia pro destino (`yt-pub-livesN`) feita pelo
> `ARCKHÉccvbot`, mesmo com os `.mp4` intactos em `renders/`. **LiêÂ§êÂ£o: nunca suba o worker
> com `nohup`/`node dist/cli.js` direto em produêÂ§êÂ£o ê¢â¬â sempre `systemctl --user
> restart mkivideos.service` (ou o unit equivalente), mesmo sêÂ³ pra pegar um build novo.**

PrêÂ©-requisitos na mêÂ¡quina: `claude` CLI **logado**, as 3 skills de vêÂ­deo em `~/.claude/skills/`,
e a stack de render (HyperFrames/FFmpeg/Chrome/TTS/GPU). Sem bin (via lib), monte os deps
vocêÂª mesmo ê¢â¬â veja [Uso como biblioteca](#uso-como-biblioteca-dentro-de-um-bot).

---

## Dashboard portêÂ¡vel

Desde a **v0.2.0** o painel êÂ© parte do pacote (`arckhe-mkivideos/dashboard`) ê¢â¬â qualquer host ganha:

```ts
import { createDashboardServer, getVideoDashboardHtml } from 'arckhe-mkivideos/dashboard';

// (a) servidor standalone sem dependêÂªncias (node:http):
createDashboardServer(store, { port: 3141, token: 'segredo' });
//   GET /videos êÂ· GET /api/video-jobs êÂ· POST /api/video-jobs/:id/cancel

// (b) ou pegue sêÂ³ o HTML e plugue na sua prêÂ³pria rota (Hono/Express/ê¢â¬Â¦):
app.get('/videos', (c) => c.html(getVideoDashboardHtml(MEU_TOKEN)));
```

Mostra os jobs (status colorido), atualiza a cada 5s, cancela os que estêÂ£o na fila.
O `mkivideos run --port` jêÂ¡ sobe esse painel.

---

## API

Exports principais (`import { ê¢â¬Â¦ } from 'mkivideos'`):

| SêÂ­mbolo | Tipo | O que faz |
|---|---|---|
| `parseVideoCommand(raw)` | `ParsedCommand` | texto do comando ê¢â â `{skill,input,vertical,send,silent,dest}` ou `{ok:false,error}` |
| `buildVideoPrompt({skill,input,vertical}, outPath?)` | `string` | prompt autêÂ´nomo. Sem `outPath`: sêÂ­ncrono (`RESULT:`). Com `outPath`: background+poll (`RENDER:`) |
| `extractResultPath(text)` | `string\|null` | captura o `.mp4` da êÂºltima linha `RESULT:` (modo sêÂ­ncrono) |
| `extractRenderTarget(text)` | `string\|null` | captura o alvo da êÂºltima linha `RENDER:` (modo background+poll) |
| `buildOutputName(job)` | `string` | nome de saêÂ­da P4: `<curso>-<modulo>-<16\|9>.mp4` (usa course/module/opts) |
| `slugify(s)` | `string` | slug seguro pra nome de arquivo |
| `formatQueueList(jobs)` | `string` | render da fila ativa para `/mkivideos fila` |
| `mkiHelpText()` | `string` | texto de ajuda (HTML) |
| `processNextJob(store, deps, opts?)` | `Promise<void>` | processa **1** job (respeita `opts.concurrency`, `opts.background`) |
| `initVideoQueue(store, deps, opts?)` | `() => void` | liga o tick. `opts` = `intervalMs` (number, legado) ou `{concurrency, background, renderDir, pollTimeoutMs, intervalMs}` |

Tipos: `VideoJob` (+ `course`/`module`/`render_target`), `EnqueueInput`, `QueueStore` (+ `runningCount`/`listRunning`/`setRenderTarget`/`stats`), `QueueDeps` (+ `waitForFile?`), `QueueStats`, `WorkerOptions`, `ParsedCommand`.

Store default (`import { SqliteQueueStore } from 'arckhe-mkivideos/sqlite-store'`): implementa
`QueueStore` com `better-sqlite3`. Construtor: `new SqliteQueueStore(path = ':memory:')`.

Dashboard (`import { ê¢â¬Â¦ } from 'arckhe-mkivideos/dashboard'`): `getVideoDashboardHtml(token?)` (a
pêÂ¡gina) e `createDashboardServer(store, {port?, token?})` (servidor HTTP sem deps).

Bin (`mkivideos`): runner standalone ê¢â¬â `add` êÂ· `fila` êÂ· `cancelar <id>` êÂ· `run [--port] [--token]`.

### Flags de comando

| Flag | Efeito |
|---|---|
| `--vertical` | gera 9:16 (Shorts/Reels) em vez do padrêÂ£o da skill |
| `--enviar` | anexa o `.mp4` ao terminar (`sendDocument`) |
| `--silencioso` | nêÂ£o notifica; job sêÂ³ visêÂ­vel no painel |
| `--pasta <caminho>` | move o `.mp4` final pra essa pasta (ou caminho `.mp4` completo) |

---

## O contrato `RESULT:`

êâ° o que mantêÂ©m o worker **desacoplado da skill**. O prompt autêÂ´nomo termina pedindo:

- Sucesso ê¢â â êÂºltima linha **exatamente** `RESULT: <caminho absoluto do .mp4>`
- Falha ê¢â â êÂºltima linha `ERRO: <motivo>`

`extractResultPath` pega a **êÂºltima** linha `RESULT:` (case-insensitive, sêÂ³ `\S+\.mp4`).
Sem `RESULT:`, o worker marca o job como `failed` com o motivo do `ERRO:` (ou genêÂ©rico)
e **libera a fila** ê¢â¬â um job que quebra nunca trava o prêÂ³ximo.

---

## Comandos `/mkivideos` (no host Telegram)

Comando êÂºnico com subcomandos (use `/mkivideos help` para ver tudo):

| Comando | AêÂ§êÂ£o |
|---|---|
| `/mkivideos explicativo <assunto>` | enfileira vêÂ­deo explicativo |
| `/mkivideos curso <link>` | enfileira vêÂ­deo de curso ARCKHÉ |
| `/mkivideos demo <link do app>` | enfileira vêÂ­deo demonstrativo |
| `/mkivideos fila` | mostra a fila (running + queued) |
| `/mkivideos fila cancelar <id>` | cancela um job ainda na fila |
| `/mkivideos help` | ajuda e parêÂ¢metros |

---

## Como outros serviêÂ§os usam (integraêÂ§êÂ£o)

mkivideos roda como **serviêÂ§o autêÂ´nomo** (`mkivideos run`, daemon systemd ê¢â¬â ver [deploy/](deploy/README.md)).
Qualquer outro serviêÂ§o fala com ele de trêÂªs jeitos:

### (A) Cliente CLI ê¢â¬â v1 (recomendado, mesma mêÂ¡quina)

O serviêÂ§o cliente shella o binêÂ¡rio `mkivideos` contra o **banco compartilhado** (`MKIVIDEOS_DB`).
êâ° o padrêÂ£o usado pelo openpcbot ê¢â¬â um wrapper fino `mki.sh` (espelha o `vox.sh` do ARCKHÉvox):

```bash
mki.sh add curso <link> --curso skills-craft --modulo t1m1-o-que-e-uma-skill   # submete
mki.sh fila            # lista running + queued
mki.sh stats           # status + por curso (X/Y) + ETA + throughput
mki.sh status <id>     # detalhe de um job
mki.sh get <id>        # caminho do .mp4 (vazio se nêÂ£o pronto)
mki.sh cancelar <id>
mki.sh ping            # daemon vivo?
```

`add`/consultas funcionam sêÂ³ com o binêÂ¡rio + DB; quem **processa** êÂ© o daemon (`mkivideos run`).

### (B) Cliente HTTP ê¢â¬â v2 (planejado, mêÂ¡quinas diferentes)

O daemon jêÂ¡ expêÂµe o dashboard + JSON read-only:
`GET /api/video-jobs`, `GET /api/stats`, `POST /api/video-jobs/:id/cancel` (na `--port`, com `?token=`).
**Falta** (v2) o `POST /jobs` de escrita pra submeter por HTTP sem CLI. AêÂ­ clientes em outra mêÂ¡quina
(ou sem shell) submetem por rede.

### (C) Biblioteca embutida ê¢â¬â ports & adapters (modo legado)

Pra rodar o motor **dentro** do processo (sem daemon separado), implemente as duas portas e suba o tick:

1. **`QueueStore`** ê¢â¬â sobre o DB do host (ou use `SqliteQueueStore`).
2. **`QueueDeps`** ê¢â¬â `runAgent`, `sendMessage`, `sendDocument`, `moveVideo` (+ `waitForFile` p/ background+poll).
3. Registre o comando chamando `parseVideoCommand` + `store.enqueue`.
4. `initVideoQueue(store, deps, { concurrency, background: true })` no boot (e `store.failStaleRunning()` antes).

O nêÂºcleo nêÂ£o muda ê¢â¬â vocêÂª escreve sêÂ³ as **bordas**.

### Quem migrou: openpcbot (cliente fino)

O [openpcbot](https://github.com/linnoff88-dev/openpcbot) **deixou de importar o motor** (modo C ê¢â â modo A):
removeu `initVideoQueue`/`video-store.ts`/funêÂ§êÂµes de fila e a dependêÂªncia `mkivideos`. O comando
`/mkivideos` e o painel `/videos` agora **chamam o daemon** via `skills/arckhe-mkivideos/mki.sh` (CLI) e
proxy HTTP (`/api/video-jobs` ê¢â â `:3142`). O bot ficou mais leve ê¢â¬â nêÂ£o segura render nem memêÂ³ria da fila.

---

## Render na GPU

`buildVideoPrompt` instrui o agente a renderizar na GPU com fallback pro CPU:

```bash
npx hyperframes render --quality high --gpu --browser-gpu   # timeout 900
# se o .mp4 sair vazio (GPU falhar):
npx hyperframes render --quality high                        # fallback CPU
```

A GPU absorve TTS/rasterizaêÂ§êÂ£o/encode (NVENC); a **captura de frames continua na CPU** ê¢â¬â
por isso a fila (1 por vez) êÂ© o que de fato evita sobrecarga; a GPU sêÂ³ acelera cada job.
LêÂ³gica de referêÂªncia: `videos-explicativos/fep-videos/render-modulo.sh`.

---

## Desenvolvimento

```bash
npm install        # instala deps (compila better-sqlite3)
npm run build      # tsc ê¢â â dist/ (com .d.ts)
npm test           # vitest (nêÂºcleo + store)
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

- ê¢Åâ¦ **v1**: fila `/mkivideos` em produêÂ§êÂ£o no openpcbot (FIFO, 1 por vez, painel, `--pasta`,
  recuperaêÂ§êÂ£o de job êÂ³rfêÂ£o no boot).
- ê¢Åâ¦ **Fase 2** (v0.1.0): motor extraêÂ­do para este pacote; openpcbot importa (git tag pinada).
- ê¢Åâ¦ **v0.2.0**: **runner standalone** (bin `mkivideos`) + **dashboard portêÂ¡vel** (`arckhe-mkivideos/dashboard`).
- ê¢Åâ¦ **v0.3.0 (serviêÂ§o autêÂ´nomo):**
  - **Worker background+poll (P7)** ê¢â¬â agente dispara render destacado (`RENDER:`), worker vigia o arquivo (`waitForFile`).
  - **ConcorrêÂªncia configurêÂ¡vel** (`MKIVIDEOS_CONCURRENCY` / `--concurrency`).
  - **EstatêÂ­sticas** ê¢â¬â `store.stats()`, dashboard com por-curso (X/Y), processandoêâespera, ETA, throughput, mêÂ¡quina; CLI `stats`/`status`/`get`.
  - **Metadados course/module** + naming P4 (`buildOutputName` ê¢â â `<curso>-<modulo>-<16|9>.mp4`); `add --curso/--modulo`.
  - **systemd** `deploy/mkivideos.service`; **openpcbot virou cliente fino** (CLI, sem motor in-process).
- ê¢Åâ¦ **v0.4.0 (planner / decomposiêÂ§êÂ£o):** job `kind: 'plan'` ê¢â¬â o agente classifica o input, escolhe a skill,
  mapeia a estrutura (curso ê¢â â mêÂ³dulos) e **enfileira 1 job `video` por peêÂ§a** (landing/trilhas/mêÂ³dulos),
  cada um linkado por `parent_id`. Resolve o curso autêÂ´nomo sem cair no P7 (1 job = 1 etapa). CLI `mkivideos plan <url>`.
  *Worker e parsing testados; o comportamento do agente planner ao vivo (mapear + emitir `ENQUEUE:`) precisa de validaêÂ§êÂ£o em produêÂ§êÂ£o.*
- ê¢ÂÂ³ **Backlog**:
  - **Transporte HTTP v2** ê¢â¬â `POST /jobs` de escrita (submeter por rede, mêÂ¡quinas diferentes).
  - Notificar o cliente no done (hoje o daemon notifica no console; falta callback/webhook pro Telegram do bot).
  - Trava global de render via lock; prioridade/retry; dropar a tabela `video_jobs` dormente do openpcbot.
  - **Destino do job first-class:** hoje jêÂ¡ existe `--pasta <dir|.mp4>` (move o `.mp4` no fim). Falta: tornar o destino uma opêÂ§êÂ£o de submissêÂ£o de primeira classe (escolher pasta/mover ao enviar o job), um **default por curso** (todos os vêÂ­deos do curso caem na mesma pasta) e expor isso no cliente (`mki.sh`)/painel.

Spec e planos detalhados em [`docs/superpowers/`](docs/superpowers/).

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>