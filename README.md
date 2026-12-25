# Dojo Fenix — Sensei Genesio 🥋🔥 (iPhone / PWA)

Versão para iPhone do jogo de luta **Dojo Fenix**, feita de presente para o Sensei Genesio.
Você é o faixa preta do dojo e precisa vencer os 5 desafiantes do salão — na parede, a
placa **"Dojo Fenix / Sensei Genesio"** acompanha cada round. É o mesmo jogo do Android
(mesmos lutadores, kimono e faixa preta, controles, fases, arte e sons), rodando no Safari.

## Como jogar no iPhone

1. Abra o link do jogo no **Safari** e vire o iPhone deitado (paisagem).
2. Para tela cheia e ícone próprio: toque em **Compartilhar ⬆ → Adicionar à Tela de Início**.
   Depois é só abrir pelo ícone **Dojo Fenix**, como um aplicativo.
3. Depois da primeira abertura o jogo funciona **offline** (sem internet, sem anúncios,
   sem compras e sem coleta de dados). O progresso e o total de vitórias ficam salvos
   no próprio aparelho.

## Controles

- **◀ ▶** (canto esquerdo): mover o lutador.
- **PULAR** (direita): pula, ótimo para passar por cima de chutes.
- **ABAIXAR** (direita): abaixa e **defende** — o dano recebido cai 80%.
- **SOCO** (direita): rápido e curto — 6 de dano.
- **CHUTE** (direita): mais forte e com mais alcance, porém mais lento — 11 de dano.
- **II** pausa; **SOM/MUDO** liga e desliga os sons.

Os botões aceitam vários dedos ao mesmo tempo: dá para andar e socar, ou abaixar
defendendo enquanto o adversário ataca. No computador também funciona com teclado:
setas ou A/D/W/S, J/Z soco, K/X chute, P pausa, M som.

## Como funciona

- **5 desafiantes** em sequência, com dificuldade crescente: Rafa (faixa branca),
  Bia (amarela), Caio (verde), Marina (marrom) e o chefão **Mestre Sombra** (faixa preta).
- Cada luta é **melhor de 3 rounds**, com **60 segundos** por round. Se o tempo acabar,
  vence o round quem tiver mais vida.
- Vencer desbloqueia o próximo desafiante — o progresso fica salvo no aparelho.
- Ao vencer todos, tela de campeão em homenagem ao **Sensei Genesio** e ao **Dojo Fenix**. Oss!

## Dicas

- Chute de longe, soco de perto.
- Quando o adversário atacar, segure **ABAIXAR** para defender e contra-ataque com soco.
- Contra o Mestre Sombra, alterne soco e chute e não fique parado: ele defende golpes repetidos.

## Detalhes técnicos

- PWA em HTML5/Canvas puro, sem bibliotecas: `index.html`, `manifest.webmanifest`,
  `sw.js` (offline) e ícones próprios do jogo em `icons/`.
- Sons gerados no aparelho (WebAudio) depois do primeiro toque; nada é baixado de terceiros.
