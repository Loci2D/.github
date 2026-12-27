# Loci2D

> **Um servidor multiplayer 2D autoritativo e determinístico escrito em Rust — escreva as regras do jogo em Lua e traga sua própria engine.**
>
> *Read this in [English](https://github.com/Loci2D)*

<p>
  <a href="https://github.com/Loci2D/loci2d/blob/main/docs/guides/quickstart.md"><strong>Quickstart (15 min)</strong></a> ·
  <a href="https://github.com/Loci2D/loci2d/blob/main/docs/README.md">Documentação</a> ·
  <a href="https://github.com/Loci2D/loci2d/blob/main/docs/guides/lua-scripting-api.md">API Lua</a> ·
  <a href="https://github.com/Loci2D/sdk-love2d">SDK Love2D</a> ·
  <a href="https://github.com/Loci2D/loci-arena">Loci Arena</a>
</p>

---

O **Loci2D** torna o desenvolvimento de jogos multiplayer 2D acessível sem abrir mão de autoridade e determinismo. Os clientes enviam *intenções* via UDP/Protobuf (mover, usar habilidade), enquanto o servidor em Rust controla a simulação, a física e o estado do mundo — com as regras do seu jogo escritas em scripts Lua em sandbox.

### Por que Loci2D?

- **Traga sua própria engine** — Protocolo aberto Protobuf sobre UDP (`game_packets.proto`). Use um SDK oficial para pular o netcode, ou conecte Godot, Love2D, Python ou seu próprio cliente.
- **Regras em Lua, não em Rust** — Defina vida, times, habilidades e condições de vitória em Lua sem mexer nem recompilar o núcleo do servidor.
- **Determinístico por design** — Simulação em ponto fixo que permite replays idênticos bit a bit e partidas autoritativas justas.
- **Suporte a múltiplas salas** — Rode uma sala por padrão ou várias salas isoladas na mesma porta UDP (`--multi-room`).

---

## Ecossistema

| Repositório | Papel | Stack | Descrição |
| --- | --- | --- | --- |
| **[loci2d](https://github.com/Loci2D/loci2d)** | Engine Core | Rust · Lua | Servidor multiplayer 2D autoritativo e determinístico com protocolo Protobuf aberto. |
| **[sdk-love2d](https://github.com/Loci2D/sdk-love2d)** | SDK de Cliente | Lua · LÖVE | SDK oficial para Love2D com transporte UDP, Protobuf, predição e interpolação de snapshots. |
| **[loci-arena](https://github.com/Loci2D/loci-arena)** | Primeiro Jogo | Lua · LÖVE | Primeira implementação real de arena multiplayer feita com `loci2d` e `sdk-love2d` *(protótipo em playtest)*. |

---

## Como começar

1. **Suba o servidor** — Siga o [Quickstart de 15 minutos](https://github.com/Loci2D/loci2d/blob/main/docs/guides/quickstart.md) com Docker ou Cargo.
2. **Conecte um cliente** — Use o [`sdk-love2d`](https://github.com/Loci2D/sdk-love2d) para integrar com Love2D sem escrever netcode, ou implemente seu cliente a partir de [`proto/game_packets.proto`](https://github.com/Loci2D/loci2d/blob/main/proto/game_packets.proto).
3. **Veja um jogo real** — Explore o [`loci-arena`](https://github.com/Loci2D/loci-arena) para ver scripts Lua no servidor, sistemas de personagem e cliente rodando juntos.

---

### Para quem é?

Estudantes criando seu primeiro jogo multiplayer, equipes de game jam em que cada pessoa prefere sua própria engine e devs indie prototipando jogos 2D baseados em sessão (arenas, brawlers, co-op, party games) sem meses de infraestrutura de rede.
