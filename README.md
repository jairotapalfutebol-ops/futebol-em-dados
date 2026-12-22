# Futebol em Dados

Base aberta de clubes e jogadores de futebol em JSON, organizada pela comunidade para estudos, análises e projetos pessoais.

Projeto voluntário e sem fins lucrativos. Não é oficial e não tem ligação com clubes, ligas, federações ou jogadores.

## O que tem aqui

Tudo fica no arquivo `pacote.json`:

| Lista | Conteúdo |
|---|---|
| `nations` | Países |
| `teams` | Clubes: nome, sigla, cidade, estádio, capacidade e cores |
| `players` | Jogadores: nome, país, posições, nascimento, camisa e clube |

Os campos `overall`, `reputation` e `finance` são **estimativas da comunidade**, não dados oficiais.

## Como usar

Baixe o `pacote.json` e abra em qualquer linguagem ou ferramenta que leia JSON.

```js
const dados = JSON.parse(require("fs").readFileSync("pacote.json", "utf8"));
console.log(dados.players.filter((j) => j.club === "clube01"));
```

## Como contribuir

1. Edite o `pacote.json` pelo lápis do GitHub.
2. Abra um pull request dizendo o que mudou e **qual é a fonte**.
3. Espere a conferência automática e a revisão.

Não mude o `id` de clubes e jogadores: ele liga os dados entre as versões.

**Não aceitamos:** escudos, fotos, logos, dados pessoais fora do futebol, nem conteúdo copiado de jogos ou de sites que proíbem cópia.

## Fontes e licença

- Elencos, clubes e estádios: [Wikipédia](https://www.wikipedia.org/) (CC BY-SA 4.0) e [Wikidata](https://www.wikidata.org/) (CC0)
- Posição, valor e contrato: [transfermarkt-datasets](https://github.com/dcaribou/transfermarkt-datasets) (CC0)
- Reforços do meio de 2026 (segunda divisão): [Diário do Nordeste](https://diariodonordeste.verdesmares.com.br/)

O que vier da Wikipédia segue a licença [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt-br), com crédito.

## Correção ou remoção

Achou um erro ou quer que algum dado seja retirado? Abra uma [issue](../../issues).
