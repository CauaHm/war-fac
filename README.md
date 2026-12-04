# Feudo

Jogo de estratégia por turnos em 3D, no estilo War. Conquiste uma ilha de hexágonos contra até 3 casas rivais controladas pela IA. Roda direto no navegador, no computador ou no celular.

## Como jogar online

Depois de ativar o GitHub Pages (instruções abaixo), o jogo fica em:

**https://cauahm.github.io/war-fac/**

### Ativar o GitHub Pages (uma vez só)
1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment → Source**, escolha **GitHub Actions**.
3. Pronto. A cada push na `main`, o site é montado e publicado sozinho (aba **Actions**).

> Alternativa sem Actions: em **Source** escolha **Deploy from a branch**, branch `main`, pasta `/docs`. Nesse caso, rode `node build.mjs` antes de cada commit.

## Regras

| Mecânica | Como funciona |
|---|---|
| **Recrutar** | Todo turno: metade dos seus territórios (mín. 3) + 1 por vila + 2 pelo castelo. |
| **Atacar / mover** | Cada território age uma vez por turno. O jogo mostra a chance de vitória antes de você atacar. |
| **Terreno** | Floresta, colinas e montanhas ajudam quem defende. Praia ajuda quem ataca. |
| **Ouro** | Renda por turno: 1 + vilas + 2 por castelo + 1 a cada 4 territórios. |
| **Mercenários** | 4 de ouro = +3 tropas no recrutamento (até 2 vezes por turno). |
| **Fortes** | Nível 1 custa 3 de ouro, nível 2 custa 5. Cada nível dificulta tomar o território, e ele perde 1 nível quando é conquistado. Os castelos começam com forte nível 1. |
| **Cartas** | Conquistou algo no turno? Ganha uma carta (Infantaria, Cavalaria, Artilharia ou Coringa). Troque 3 iguais ou 3 diferentes por 4, 6, 8, 10, 12, 15, 20… tropas. Com 5 cartas, a troca é obrigatória. |
| **Eventos** | A cada rodada pode cair: Colheita farta, Neblina, Ventos de guerra, Feira do reino ou Peste. |
| **Objetivo secreto** | Cada casa recebe um objetivo: derrubar uma casa específica, controlar X territórios, controlar X territórios com 2+ tropas, ou controlar X vilas. Quem cumprir primeiro (a partir da rodada 5) vence. |
| **Fim de jogo** | Cumprir o objetivo, derrubar todos os castelos rivais ou ter mais terras na rodada 20. O modo "Conquista total" desliga os objetivos. |

## Estrutura do projeto

```
src/
  core.js            áudio, geração da ilha, regras base e IA
  rules.js           mecânicas novas: terreno, ouro, fortes, cartas, objetivos, eventos
  app.js             cena 3D, interface, animações e fluxo de turnos
  three.vendor.js    biblioteca Three.js (não editar)
  style.css          visual da interface
  index.template.html
assets/              imagens geradas pelos prompts (opcionais)
prompts_arte/        um .txt com o prompt do ChatGPT para cada imagem do jogo
tools/simulate.mjs   simulador sem gráficos: roda centenas de partidas IA x IA
build.mjs            monta o site em docs/
```

> O código de `core.js` e `app.js` veio de uma versão compilada do jogo, por isso muitas variáveis têm nomes curtos (`e`, `t`, `ne`…). As partes novas (`rules.js` e os trechos marcados com `FEUDO+`) usam nomes legíveis.

## Desenvolvimento

Precisa só de [Node.js](https://nodejs.org) 18 ou mais novo.

```bash
node build.mjs                 # monta o site em docs/
npx http-server docs -p 8080   # abre em http://localhost:8080
node tools/simulate.mjs 300    # testa as regras com 300 partidas IA x IA
```

`node tools/simulate.mjs <partidas> <rivais> <easy|normal|hard> <small|medium> <objective|conquest>` mostra quem venceu, por qual motivo, em quantas rodadas, e se houve algum erro.

## Arte

Veja `prompts_arte/00_LEIA-ME.txt`. Gere a imagem no ChatGPT, salve em `assets/` com o nome indicado e rode o build (ou faça o push). O jogo troca o desenho provisório pela imagem automaticamente.
