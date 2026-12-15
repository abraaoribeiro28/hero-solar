# Hero Solar

Primeira dobra de site para empresas de energia solar: uma maquete em miniatura solta no céu da manhã, com nuvens em camadas que derivam e seguem o cursor, o nome da marca entrando letra a letra e, na rolagem, a câmera descendo para dentro da nuvem.

Vite sem framework. HTML, CSS e JavaScript puros.

![A casa com painéis solares flutuando entre nuvens, com o nome Zênite ocupando a base da tela](arquivos/conceito/01-hero-desktop.jpg)

---

## O que é

Um template pronto para virar o site de um cliente. A demo é a **Zênite**, uma instaladora fictícia de Goiânia — marca, textos e números são de exemplo e existem para serem trocados.

A página tem duas seções: o hero animado e um bloco de fechamento com a linha de dados. O resto do site entra depois, no mesmo estilo.

O que já vem resolvido:

- **Entrada em camadas** — a tela nasce na névoa, o céu aparece, a ilha sobe e cresce, as nuvens da frente entram, o nome sobe letra a letra por máscara e o HUD conta até os valores finais. Cerca de 4 segundos.
- **Parallax do cursor** — cada camada se desloca no sentido contrário ao mouse, proporcional à profundidade: o céu quase não se mexe, as nuvens da frente se mexem vinte vezes mais.
- **Nuvens derivando** — seis recortes reusados em dezenas de posições, cada um em loop infinito sem emenda e com velocidade própria. Não dá para ver a volta.
- **Saída na rolagem** — as camadas se separam em velocidades diferentes, a ilha some na névoa, um muro de nuvens sobe e fecha a tela em creme, e o fechamento sai de dentro da nuvem. Sem nenhuma linha reta aparecendo em momento algum.
- **HUD vivo** — depois da entrada, o relógio anda em tempo real, a geração oscila e o total do dia soma o que está sendo gerado.
- **Três paletas** por troca de um parâmetro na URL, celular tratado como caso próprio e `prefers-reduced-motion` respeitado.

---

## Requisitos

- **Node.js** 20.19 ou superior (ou 22.12+). Confira com `node --version`.
- npm, que já vem junto com o Node.

---

## Instalação

**1. Baixe o projeto.**

Se você está começando um site de cliente, use o botão **"Use this template"** aqui no GitHub: o repositório novo nasce sem o histórico deste. Para olhar o template em si:

```bash
git clone git@github.com:abraaoribeiro28/hero-solar.git
cd hero-solar
```

**2. Instale as dependências.**

```bash
npm install
```

As versões estão travadas no `package-lock.json`: GSAP 3.15.0, Vite 8.3.3 e as fontes Archivo e IBM Plex Mono.

> O npm pode avisar de vulnerabilidades em dependências internas do Vite — são ferramentas de desenvolvimento, que não vão para o site publicado. **Não rode `npm audit fix --force`:** ele troca a versão do Vite e o projeto deixa de bater com o que foi testado.

**3. Rode o servidor de desenvolvimento.**

```bash
npm run dev
```

Abra **http://localhost:5190** no navegador. A porta é fixa: se estiver ocupada, o comando falha em vez de escolher outra. Para usar outra porta:

```bash
npm run dev -- --port 5191
```

**4. Gere a versão final, quando for publicar.**

```bash
npm run build
```

O resultado sai em `dist/`. Para conferir antes de subir:

```bash
npm run preview
```

---

## Comandos

| comando | o que faz |
|---|---|
| `npm run dev` | servidor de desenvolvimento em http://localhost:5190 |
| `npm run build` | gera o site pronto em `dist/` |
| `npm run preview` | serve o `dist/` para conferência |

---

## Estrutura

```
index.html            o <head> e a ordem das seções
vite.config.js        o plugin que monta as seções no lugar das marcas
src/
  main.js             a ordem de tudo: arma a cena e toca a entrada
  motion/             os oito módulos de movimento
  sections/           um HTML e um CSS por seção (nav, hero, fecho)
  styles/             fontes, cores, base e a folha que junta tudo
public/img/           a ilha e os seis recortes de nuvem
arquivos/             o guia, os prints de conceito e as receitas das imagens
```

A pasta `arquivos/` não entra no site nem no `dist/`: é material de apoio.

---

## Personalizar

**Leia o [`CLAUDE.md`](CLAUDE.md) antes de mexer.** Ele é o guia completo do projeto: arquitetura, design system, regras de movimento, o que muda onde e como conferir. O `AGENTS.md` é o mesmo arquivo, com o nome que o Codex e outros agentes procuram.

O resumo:

| o que trocar | onde | precisa de imagem nova? |
|---|---|---|
| Nome, textos, links | o HTML da seção em `src/sections/` | não |
| Números do HUD e da linha de dados | `hero.html` e `fecho.html` | não |
| Cores | os papéis no `:root` de `src/styles/tokens.css` | não |
| Quantidade e posição das nuvens | os atributos de cada `<img>` em `hero.html` | não |
| Profundidade e ritmo da saída | `data-prof` e `data-saida` em `hero.html` | não |
| A casa flutuando | `public/img/ilha.webp` | **sim** |

A casa com os painéis é uma imagem gerada: nenhuma edição de código troca o prédio dentro dela. Para o imóvel ou o produto do cliente aparecer flutuando, é preciso gerar uma ilha nova seguindo [`arquivos/receitas/LEIA.md`](arquivos/receitas/LEIA.md). Até lá, a casa da demo continua na tela — o que destoa de um cliente que não é de energia solar.

### Paletas

Três prontas, trocáveis pela URL para experimentar:

- `/` — o céu da manhã, padrão
- `/?tema=entardecer` — o céu do fim de tarde
- `/?tema=mata` — a marca em verde

Para adotar uma delas de vez, passe os valores dela para o `:root` do `tokens.css` e **apague o bloco `:root:not([data-tema])`**, que fixa os tons da cena da paleta antiga.

---

## Acessibilidade e celular

- **Movimento reduzido**: com `prefers-reduced-motion` ligado no sistema, a deriva, a flutuação, o parallax, a entrada e a saída não rodam. O hero perde o sticky e aparece inteiro e legível, com o HUD já nos valores finais.
- **Teclado**: foco visível com anel creme em todos os links e botões.
- **Toque**: os hovers só existem com mouse, então nada fica "grudado" no celular. Alvos de toque de no mínimo 44 px.
- **Celular**: composição própria de nuvens, ilha centralizada, parágrafo e botão empilhados, linha de dados em duas colunas. A página nunca rola para o lado.

---

## Publicar

O `npm run build` gera um site estático em `dist/`, que sobe em qualquer hospedagem — Vercel, Netlify, Hostinger, Cloudflare Pages ou um servidor comum.

Os caminhos saem relativos, então o `dist/` funciona também **dentro de uma subpasta** do domínio, não só na raiz.

Para conferir de verdade antes de subir, use um servidor estático qualquer apontado para o `dist/` em vez do `npm run preview`: o preview devolve o `index.html` para qualquer caminho e acaba escondendo arquivo faltando.

---

## Créditos

- Tipografia **Archivo** e **IBM Plex Mono**, pelo [Fontsource](https://fontsource.org), sob licença SIL OFL.
- Animação da entrada e da contagem do HUD com [GSAP](https://gsap.com).
- A ilha e as nuvens são imagens geradas, com fundo transparente, incluídas no repositório.
