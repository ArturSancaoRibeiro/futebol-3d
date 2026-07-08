# ⚽ Futebol 3D — Brasil x Argentina

Jogo de futebol 3D no estilo FIFA, em partidas 4x4, construído inteiramente em um único arquivo `index.html` com [Three.js](https://threejs.org/) via CDN. Sem build, sem dependências além do Three.js — é só abrir e jogar.

## 🎮 Jogar agora

**[👉 Jogar direto no navegador](https://artursancaoribeiro.github.io/futebol-3d/)**

(Se o link ainda não estiver funcionando, o GitHub Pages pode levar 1-2 minutos para publicar após a ativação.)

## 🏆 Como funciona

- **Times**: Brasil (Amarelo/Verde) vs Argentina (Branco/Azul), 4 jogadores por time (incluindo goleiro).
- **Vitória**: o primeiro time a fazer 3 gols, ou quem estiver na frente ao fim de 3 minutos.

## 🕹️ Controles

| Tecla | Ação |
|---|---|
| `W A S D` / Setas | Mover (relativo à câmera) |
| `Shift` | Correr (gasta stamina) |
| `Espaço` | Chutar (parábola forte em direção ao gol) |
| `E` | Passe rasteiro para o companheiro mais próximo |
| `Q` | Assumir o defensor mais próximo da bola |

## ✨ Destaques técnicos

- Física própria de bola (gravidade, atrito, sub-stepping anti-tunneling) sem bibliotecas externas de física.
- Sistema de posse: a bola gruda no pé de quem a controla e só se solta ao chutar, passar ou ser roubada.
- Colisão sólida entre a bola, os jogadores e a estrutura do gol (traves, rede lateral, de fundo e teto) — sem "gols fantasmas".
- Goleiros com tempo de reação, erro humano e leve predição de trajetória para chutes fortes.
- IA balanceada: companheiros de time apoiam e pressionam, mas não finalizam — o gol depende só de você.
- Jogadores com rosto e número da camisa gerados via `CanvasTexture` (sem texturas externas).
- Câmera em terceira pessoa com interpolação suave, sempre relativa à visão do jogador.
- HUD (placar, cronômetro, stamina) 100% em HTML/CSS sobreposto ao `<canvas>`.

## 📂 Código-fonte

O código do jogo (`index.html`) vive na branch [`source`](https://github.com/ArturSancaoRibeiro/futebol-3d/tree/source) — é ela que o GitHub Pages publica. A branch `main` contém só este README.

## 🚀 Rodando localmente

```bash
git clone --branch source https://github.com/ArturSancaoRibeiro/futebol-3d.git
cd futebol-3d
python -m http.server 8000
```

E abrir `http://localhost:8000` no navegador. (Abrir o `index.html` direto pelo `file://` também funciona na maioria dos navegadores, já que não há chamadas de rede além do CDN do Three.js.)

## 🛠️ Tecnologias

- [Three.js](https://threejs.org/) (via CDN, r128)
- JavaScript vanilla (sem frameworks, sem bundler)
- HTML/CSS puro para a interface
