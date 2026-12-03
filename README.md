# Snake da Dayane

A cobrinha das palavras, em homenagem à professora de Português Dayane.

A cobra anda numa lousa e precisa comer as letras na ordem certa para escrever a palavra mostrada na faixa de caderno. Quando a palavra fica completa, a lousa apaga as letras e tudo explode.

## Regras

- Coma as letras na ordem da palavra. O corpo da cobra vai mostrando o que já foi escrito.
- Há letras parecidas para confundir (A e Ã, E e F, O e Q, C e Ç...).
- Letra errada ou batida na parede ou no próprio corpo: perde uma maçã. São 3 maçãs.
- Palavra completa: as letras explodem uma a uma, aparece o significado da palavra e a cobra fica um pouco maior e mais rápida.
- A palavra DAYANE aparece como palavra especial, com festa própria e bônus de 500 pontos.

**Itens que aparecem na lousa**

| Item | Efeito |
|---|---|
| estrela dourada | pontos em dobro por 10 segundos |
| apagador | a cobra encolhe |
| maçã | ganha uma vida (só aparece se faltar alguma) |

## Pontuação

- Letra certa: 10 pontos, multiplicado pelo combo (letras certas seguidas e rápidas) e pela estrela.
- Palavra completa: 50 × número de letras.
- DAYANE: 500.
- O recorde fica salvo no aparelho.

## Controles

**Celular:** deslize o dedo em qualquer lugar da tela para virar (dá para fazer várias curvas sem tirar o dedo) ou use as setas na tela. As setas podem ser escondidas no menu de pausa.

**Computador:** setas ou WASD para mover, espaço ou P para pausar, M para o som, ENTER para começar.

O menu de pausa (❚❚) tem: som, vibração, setas na tela e recomeçar. O jogo pausa sozinho se você sair do app.

## Palavras e significados

As palavras e os significados ficam na lista `WORDS`, no começo do `<script>` do `index.html`. Para incluir uma palavra, adicione uma linha no formato:

```js
['PALAVRA','significado curto'],
```

Palavras com até 11 letras. As mais longas aparecem conforme o jogo avança.

## Publicar no GitHub Pages

1. Crie um repositório e envie todos os arquivos: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
2. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. O jogo fica em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

Para instalar no celular: no Android, menu ⋮ → *Instalar app*; no iPhone, Compartilhar → *Adicionar à Tela de Início*. Instalado, abre em tela cheia e funciona sem internet.

Ao publicar uma versão nova, troque `snake-dayane-v1` em `sw.js` (por exemplo para `snake-dayane-v2`) para os celulares baixarem a atualização.

## Créditos

- Música original, gerada no navegador com Web Audio API.
- Fontes: Cabin Sketch, Kalam e Patrick Hand (Google Fonts).
