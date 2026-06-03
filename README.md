# 🐍 Snake Game (JavaScript Vanilla)

Um jogo clássico da cobrinha recriado do zero utilizando **HTML5 Canvas**, **CSS moderno** e **JavaScript puro (Vanilla JS)**.

Interface responsiva, animações suaves e uma experiência visual moderna — tudo sem frameworks.

---

## 🎮 Demonstração

> Controle a cobrinha, coma a comida 🍎 e tente fazer a maior pontuação possível sem bater nas paredes ou em si mesma.

---

## 🚀 Funcionalidades

* 🎯 Movimento fluido baseado em grid
* ⚡ Game loop com `requestAnimationFrame`
* 🍎 Sistema de geração de comida aleatória
* 📈 Pontuação em tempo real
* 💀 Tela de Game Over com restart
* 🎨 Interface moderna com glassmorphism
* 📱 Responsivo (funciona em diferentes tamanhos de tela)
* 👀 Cobrinha com olhos dinâmicos baseados na direção

---

## 🧠 Tecnologias Utilizadas

* **HTML5 Canvas**
* **CSS3 (Flexbox + Gradients + Blur)**
* **JavaScript ES6+**

---

## 🕹️ Controles

| Tecla | Ação                |
| ----- | ------------------- |
| ⬆️    | Mover para cima     |
| ⬇️    | Mover para baixo    |
| ⬅️    | Mover para esquerda |
| ➡️    | Mover para direita  |

---

## 📂 Estrutura do Projeto

```
snake-game/
│
├── index.html   # Estrutura + estilo + lógica do jogo
└── README.md    # Documentação
```

---

## ⚙️ Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/seu-usuario/snake-game.git
```

2. Abra o arquivo:

```bash
index.html
```

Pronto. O jogo roda direto no navegador 🚀

---

## 🧩 Como Funciona

### 🐍 Lógica da Cobra

A cobra é um array de segmentos:

```js
snake = [
  { x: 10, y: 10 },
  { x: 9, y: 10 },
  { x: 8, y: 10 }
];
```

* A cabeça é o primeiro elemento
* A cada frame, um novo segmento é adicionado na frente
* O último segmento é removido (movimento)

---

### 🍎 Sistema de Comida

* Gerada em posição aleatória
* Nunca aparece em cima da cobra
* Ao comer:

  * A cobra cresce
  * A pontuação aumenta

---

### ⚠️ Colisões

O jogo termina quando:

* A cobra bate na parede
* A cobra colide com o próprio corpo

---

### 🔁 Game Loop

```js
requestAnimationFrame(gameLoop);
```

* Controla FPS
* Atualiza lógica e renderização
* Usa tempo (`timestamp`) para velocidade consistente

---

## 🎨 Destaques Visuais

* Fundo com grid sutil
* Gradiente na cobrinha
* Glow na comida
* Cantos arredondados no canvas
* Overlay com blur no Game Over

---

## 📱 Responsividade

O canvas se adapta automaticamente:

```js
canvas.width = Math.floor(size);
canvas.height = Math.floor(size);
```

Baseado no tamanho da tela do usuário.

---

## 💡 Possíveis Melhorias Futuras

* 🔊 Sons ao comer / morrer
* 🐍 Skins da cobra
* ⚡ Aumento de velocidade progressivo
* 🏆 Sistema de recorde (localStorage)
* 📱 Controles touch para mobile
* 🌐 Deploy online (GitHub Pages)

---

## 🧑‍💻 Autor

Desenvolvido com 💚 usando JavaScript puro.

---

## 📜 Licença

Este projeto é livre para uso e modificação.

---

## ⭐ Se curtir...

Deixa uma estrela no repositório 😄
Isso ajuda muito!

---

