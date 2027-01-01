# Game Launcher

Launcher estilo console (PS5) para Windows. Junta numa tela só os jogos da sua pasta de jogos, da Steam e da Epic, e se controla inteiro pelo DualSense (ou teclado/mouse).

- Biblioteca com capas, ficha e tempo de jogo (catálogo do IGDB)
- Steam e Epic: jogos instalados e os da sua conta que não estão instalados
- Emuladores: PS3 (RPCS3), PS2 (PCSX2) e retrô (RetroArch) a partir de uma pasta de ROMs
- Busca de torrents pelo Telegram, download direto no qBittorrent pra pasta certa, com progresso no app
- Repacks (setup.exe): instala e depois apaga o instalador
- Overlay por cima do jogo (botão PS) pra voltar ao launcher ou fechar o jogo
- Conquistas (via Achievement Watcher Next)
- Sincronização opcional entre PCs (configurações, histórico e saves) por um servidor seu
- Suspender, reiniciar e desligar o PC pelo controle
- Atualiza sozinho

---

## 1. Instalar

1. Baixe o **`Game-Launcher-Setup-x.y.z.exe`** da [última release](https://github.com/andreluizsgf/game-launcher-releases/releases/latest).
2. Rode o instalador. O Windows pode avisar "O Windows protegeu o computador" (o app não é assinado): **Mais informações → Executar assim mesmo**.
3. Pronto. O app abre e passa a se atualizar sozinho: quando sai versão nova ele baixa em segundo plano e instala ao reiniciar (ou em **Configurações → Versão → verificar agora**).

> Existe também o `Game-Launcher-Portable-x.y.z.exe`, que roda sem instalar — mas **não se atualiza sozinho**. Prefira o instalador.

## 2. Primeira configuração

Tudo fica em **Configurações** (tecla `O` ou botão **OPTIONS**). Só o primeiro passo é obrigatório; o resto liga funções extras.

### Pasta de jogos (obrigatório)

**Configurações → Pasta de jogos** e escolha a pasta onde ficam seus jogos, ex.: `D:\Games`.

Cada subpasta direta é um jogo:

```
D:\Games\
  Hades\                 → "Hades"
  The Witcher 3\         → "The Witcher 3"
  Control [FitGirl]\     → repack: aparece com "Instalar"
```

O executável é achado sozinho (até 4 níveis de pasta). Jogos novos aparecem ao abrir o app, ao terminar um download ou em **Reescanear biblioteca**.

### Capas e fichas — IGDB (recomendado)

Sem isso os jogos aparecem só com as iniciais e a aba **Loja** fica vazia.

1. Entre em [dev.twitch.tv/console](https://dev.twitch.tv/console) com uma conta Twitch (precisa ter 2FA ligado).
2. **Register Your Application**: nome qualquer, OAuth Redirect URL `http://localhost`, categoria *Application Integration*, tipo *Confidential*.
3. Abra o app criado → copie o **Client ID** e gere um **Client Secret**.
4. No launcher: **IGDB Client ID** e **IGDB Client Secret** (dá pra colar com `Ctrl+V`).

Depois, no detalhe de cada jogo, **Identificar jogo** liga ele à ficha certa (capa, resumo, gêneros).

### Steam e Epic

- **Jogos instalados**: já vêm ligados. Dá pra desligar em **Biblioteca Steam** / **Biblioteca Epic Games**.
- **Jogos da conta que não estão instalados**:
  - **Epic**: **Conta Epic Games → Entrar** abre a página de login da própria Epic (use teclado/mouse; a senha não passa pelo app). Sem entrar, só aparece o que o launcher da Epic tem em cache — geralmente só parte da biblioteca.
  - **Steam**: precisa de uma Web API key. Gere em [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey) (domínio: `localhost`) e cole em **Steam Web API key**. A conta usada é a última que entrou na Steam neste PC.

  Eles aparecem na prateleira **Na biblioteca** com o botão **Instalar na Steam/Epic**.

### Emuladores (opcional)

PS3 pelo **RPCS3**, PS2 pelo **PCSX2** e retrô (NES, SNES, N64, GB/GBC/GBA, DS, Mega Drive, Master System, Game Gear, PS1, PSP, Dreamcast, PC Engine, Arcade) pelo **RetroArch**.

1. Crie uma pasta de ROMs com **uma subpasta por console** e aponte em **Configurações → Pasta de ROMs**:
   ```
   D:\Roms\
     ps3\     → pastas de jogo (com PS3_GAME\ ou USRDIR\) ou .iso
     ps2\     → .iso, .chd, .cso…
     psx\     → .chd, .cue, .m3u…
     snes\    → .sfc, .smc, .zip
     gba\, n64\, megadrive\, nes\, psp\, nds\, dreamcast\, arcade\…
   ```
   Nomes aceitos também: `PS1`, `Mega Drive`, `Genesis`, `Super Nintendo`, `Game Boy Advance`… Uma pasta por jogo dentro do console também funciona.
2. Os emuladores são achados sozinhos nos lugares comuns (Arquivos de Programas, `C:\RetroArch-Win64`, ou uma pasta `Emuladores` ao lado da pasta de ROMs). Se não, aponte o `.exe` em **Configurações → RetroArch / PCSX2 / RPCS3**.
3. **RetroArch**: baixe os cores em *Online Updater → Core Downloader* (ex.: Snes9x, mGBA, Genesis Plus GX, SwanStation, Mupen64Plus-Next). O app avisa qual falta.
4. **RPCS3**: instale o firmware do PS3 nele uma vez. Jogos instalados dentro do RPCS3 (PSN/pkg) aparecem sozinhos.

No RetroArch o launcher já liga o driver de controle SDL2 (DualSense funciona por Bluetooth e cabo) e o analógico como direcional nos consoles sem analógico. O **clique do touchpad** faz o papel do **Select** nos jogos, e o **Create** fica só pros atalhos. Segurando **Create**: **R1** salva estado, **L1** carrega, **R2** acelera (liga/desliga), **←/→** troca o slot, **Options** abre o menu do RetroArch. O botão **PS** durante o jogo abre o menu com *Salvar estado / Carregar estado / Acelerar / Fechar jogo*.

No PCSX2 o launcher liga o SDL com o modo aprimorado do DualSense e, se as portas 1 e 2 ainda não tiverem controle mapeado, mapeia o primeiro e o segundo controle sozinho (um mapeamento feito à mão é mantido). No segundo controle o Select continua no Create/View; os atalhos são só do controle 1. O touchpad como Select e os mesmos atalhos com **Create** (R1 salva, L1 carrega, R2 acelera, ←/→ slot) e o menu do **PS** funcionam no PCSX2.

Os jogos ficam na prateleira **Emuladores**, com capa e ficha do IGDB do console certo. Jogar abre o emulador direto no jogo em tela cheia; tempo de jogo, overlay (botão PS) e "Fechar jogo" funcionam igual. Multi-disco: use um `.m3u` (aparece como um jogo só).

### Downloads — qBittorrent

1. Instale o [qBittorrent](https://www.qbittorrent.org/download).
2. No qBittorrent: **Ferramentas → Opções → Interface Web**:
   - marque **Interface Web (Controle remoto)** (porta padrão `8080`);
   - marque **Ignorar autenticação para clientes no localhost** — ou anote usuário e senha.
3. No launcher, se você não marcou o "ignorar autenticação": **qBittorrent usuário** e **qBittorrent senha**. A linha **qBittorrent Interface Web** mostra se conectou.
4. Se o launcher não achar o qBittorrent sozinho, aponte o `.exe` em **qBittorrent**.

Com isso os torrents vão direto pra `<pasta de jogos>\<nome do jogo>` e o jogo entra na biblioteca quando termina. A aba **Downloads** (R1) mostra todos os downloads da pasta de jogos com progresso, velocidade e tempo restante: **✕** pausa ou retoma e **□** duas vezes cancela (o torrent sai do qBittorrent e a pasta vai pra Lixeira, a não ser que você já tenha jogado ou instalado algo nela). Sem a Interface Web o app ainda abre o qBittorrent, mas sem progresso.

### Busca de torrents — Telegram (opcional)

Manda o nome do jogo pra um bot/canal do Telegram e mostra as respostas (links, torrents, comandos `/download…`) dentro do app.

1. Em [my.telegram.org](https://my.telegram.org) → **API development tools**, crie um app e copie **api_id** e **api_hash**.
2. No launcher: **Telegram API ID**, **Telegram API Hash**, **Telegram canal / bot** (`@usuario` ou link `t.me/...`).
3. **Telegram mensagem**: o texto enviado, `{title}` vira o nome do jogo (ex.: `/search {title}`).
4. **Telegram conta → Entrar**: telefone com DDI (`+55…`), depois o código que chega no Telegram (e a senha de 2 etapas, se tiver).

No detalhe de um jogo, botão **Telegram**. A mensagem só é enviada quando você aperta.

**Jogos de PS2:** em **Telegram canal PS2**, informe o segundo chat (`@usuario`, link `t.me/...` ou o nome exato da
conversa, ex.: `PS2 Torrent Library`). Na busca (**Adicionar jogo**), troque de **PC** para **PS2** com **L1/R1**: os
resultados vêm do catálogo de PS2 do IGDB. No detalhe de um jogo de PS2, o botão **Telegram** pergunta nesse chat, e o
torrent baixa direto na subpasta de PS2 da pasta de ROMs. Quando o download termina, a ROM ocupa o lugar do jogo na lista.

### Conquistas (opcional)

Instale o [Achievement Watcher Next](https://github.com/Shirowwww/Achievement-Watcher-Next) e deixe ele escanear seus jogos. O launcher lê o que ele encontrou e mostra **Conquistas · x/y** no detalhe do jogo. Nada a configurar.

### Sincronizar com outro PC (opcional)

Mantém iguais em todos os seus PCs as configurações, a lista de jogos, o tempo de jogo e os saves que você escolher.
Precisa de um computador seu ligado em casa como servidor. Sem isso o launcher funciona normalmente, só que cada PC
fica com os próprios dados.

**1. No computador que vai ser o servidor**, copie a pasta [`server/`](https://github.com/andreluizsgf/game-launcher/tree/main/server) do repositório do launcher e, dentro dela:

```bash
docker compose up -d --build
```

Sem Docker, com o Node 22 instalado: `node server.mjs`, ou `pm2 start server.mjs --name game-launcher-sync` se você usa
o PM2 (os dados ficam em `server/data`). O servidor usa a porta **7420**; libere-a no firewall dessa máquina para a rede local.

**2. Em cada PC com o launcher**, **Configurações → Sincronização**:

- **Endereço:** o IP do servidor, ex.: `192.168.0.10`.
- **Senha:** no primeiro PC você cria uma (8 caracteres ou mais). Nos outros, use a mesma. Tudo é cifrado com ela
  antes de sair do PC, então **não dá pra recuperar**: se esquecer, apague os dados do servidor e comece de novo (o que
  está nos PCs continua lá).

Conecte logo depois de ligar o servidor: o primeiro PC que conecta é quem define a senha.

O que vai e o que fica:

| Sincroniza | Fica em cada PC |
|---|---|
| Lista de jogos, fichas e tempo de jogo (soma dos PCs) | Jogos instalados e suas pastas |
| Chaves do IGDB, da Steam e do Telegram; canais e mensagem | Login do Telegram e da Epic |
| Bibliotecas Steam/Epic ligadas, pausar no menu do PS | Emuladores, qBittorrent, tela cheia, abrir com o Windows |
| Controle de Xbox e janela sem borda de cada jogo | |

**Saves** são ligados jogo a jogo: nos detalhes do jogo (△), **Compartilhar save** e escolha a pasta do save. Repita no
outro PC, com a pasta de lá.

- Ao abrir o jogo pelo launcher, o save mais novo é baixado; ao fechar, é enviado.
- Se você jogou nos dois sem sincronizar, o launcher pede pra escolher um antes de abrir o jogo. O outro continua em
  **Save compartilhado**, na lista de versões (as 10 últimas).
- Escolha só a pasta do save daquele jogo: ela é **trocada inteira** quando um save é baixado. A anterior fica
  guardada em `%APPDATA%\game-launcher\save-backups`.
- Jogos da Steam e da Epic com save na nuvem não precisam disso. No PCSX2, o memory card guarda os saves de todos os
  jogos: compartilhar um leva todos.

Fora de casa, use uma VPN como o [Tailscale](https://tailscale.com) no servidor e nos PCs, com o endereço do Tailscale.
Não abra a porta 7420 na internet.

### Abrir junto com o Windows

**Abrir ao ligar o PC** → o launcher abre em tela cheia no login. **Tela cheia** liga/desliga a tela cheia normal.

## 3. Controle

DualSense por **USB ou Bluetooth** (pareie pelo Windows: segure **PS + Create** até piscar → *Adicionar dispositivo Bluetooth*). Pode conectar com o app já aberto. Outros controles funcionam pelo modo padrão de gamepad.

| Ação | DualSense | Teclado |
|---|---|---|
| Mover | Direcional / analógico | Setas |
| Selecionar | ✕ | `Enter` |
| Voltar | ○ | `Esc` |
| Detalhes do jogo | △ | `T` |
| Adicionar jogo (busca) | □ | `S` |
| Configurações | OPTIONS | `O` |
| Trocar aba (Jogos / Loja / Downloads) | L1 / R1 | `Q` / `E` |
| Trocar prateleira (Instalados / Emuladores / Na biblioteca…) | L2 / R2 | `Shift+Tab` / `Tab` |
| Voltar pro topo da lista | ○ | `Esc` |
| Overlay / menu de energia | PS | `Ctrl+Shift+G` (durante o jogo) |

O botão **PS**: com um jogo aberto, mostra o launcher por cima e **pausa o jogo** enquanto o menu está aberto (dá pra voltar ao jogo ou fechá-lo; a pausa pode ser desligada em Configurações → *Pausar o jogo no menu do PS*, útil em jogos online, que podem desconectar); na tela inicial, abre o menu de energia (suspender, reiniciar, desligar, fechar o app); em outras telas, volta pro início.

### Jogos que só aceitam controle de Xbox

Alguns jogos de PC (ex.: Hi-Fi Rush) ignoram o DualSense e só aceitam controle de Xbox. O launcher pode fazer o
DualSense aparecer como um controle de Xbox para esses jogos, sem precisar do DS4Windows.

1. Instale uma vez o driver **ViGEmBus**: baixe o instalador `ViGEmBus_…_x64_x86_arm64.exe` em
   <https://github.com/nefarius/ViGEmBus/releases> e rode (pede administrador). Se o DS4Windows já foi instalado
   alguma vez, o driver provavelmente já está aí.
2. Nos detalhes do jogo (△), ligue **Controle de Xbox**. Vale a partir do próximo lançamento, ou na hora se o jogo
   já estiver aberto.

Com isso ligado, o jogo vê um controle de Xbox enquanto está aberto. O botão **PS** continua abrindo o menu do
launcher, e com o menu aberto o controle virtual fica parado. Ligue só nos jogos que precisam: num jogo que aceita
os dois controles, o input chegaria em dobro. Ainda não há vibração.

### Janela sem borda

Jogos em tela cheia exclusiva minimizam quando o menu do PS abre por cima, e alguns perdem o modo de vídeo na
volta. Jogos sem opção "sem borda" (borderless) própria podem rodar assim pelo launcher:

1. Nas opções de vídeo do jogo, escolha **modo janela** (com a resolução do monitor, pra não ficar esticado).
2. Nos detalhes do jogo (△), ligue **Janela sem borda**. Vale na hora se o jogo estiver aberto.

O launcher tira a barra de título e a borda da janela do jogo e a estica pra cobrir o monitor; se o jogo recriar a
janela (trocar resolução), ele refaz em até 2 segundos. Janelas pequenas (abaixo de 640×360, como telas de
configuração) não são mexidas. Desligar deixa a janela como está até o jogo reabrir.

## 4. Problemas comuns

| Sintoma | O que fazer |
|---|---|
| Jogo não aparece | Ele precisa estar numa subpasta direta da pasta de jogos. **Reescanear biblioteca**. |
| "Sem executável" | O exe está a mais de 4 pastas de profundidade, ou o nome parece de instalador/redist. |
| Download não aparece no app | Confira a Interface Web do qBittorrent (porta, usuário/senha). **qBittorrent Interface Web** em Configurações diz se conectou. |
| Repack instalou em outro lugar | Reinstale escolhendo `<pasta do jogo>\Jogo`, ou mova a pasta instalada pra dentro da pasta de jogos. |
| Controle conectado mas não mexe | Aperte qualquer botão; se continuar, desconecte e conecte de novo (o app procura o controle a cada 3 s). |
| "Instale o ViGEmBus…" ao abrir um jogo | O **Controle de Xbox** está ligado nesse jogo e o driver não foi encontrado: veja *Jogos que só aceitam controle de Xbox*. |
| ROM não aparece | A subpasta precisa ter o nome do console (`ps2`, `snes`, `gba`…) e a extensão ser de ROM daquele console. |
| Jogo da Steam/Epic não volta pro launcher ao fechar | Espere ~10 s; o app confere os processos a cada 5 s. |
| "Servidor fora do ar" na sincronização | Confira se o servidor está ligado e se o firewall dele libera a porta 7420. O launcher continua funcionando e envia tudo quando ele voltar. |
| Não aparece atualização | **Configurações → Versão → verificar agora** mostra o erro, se houver. |
