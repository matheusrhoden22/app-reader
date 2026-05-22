# Leitor — leitura focada

App web minimalista (single-file HTML) para colar qualquer texto e ler com calma, sem ruído, propaganda ou distração. Feito para ler respostas longas do Claude, artigos, capítulos e afins.

![tema](https://img.shields.io/badge/temas-claro%20%C2%B7%20s%C3%A9pia%20%C2%B7%20escuro-bf6b4d)

## ✨ Recursos

- **Cole e leia** — markdown é reconhecido automaticamente (títulos, negrito, listas, citações, código).
- **Modo tela cheia** e barra de controles que some sozinha para imersão total.
- **3 temas**: claro, sépia e escuro.
- **Tipografia ajustável**: tamanho da fonte, serifa/sem serifa e largura da coluna.
- **Barra de progresso** + tempo estimado de leitura e contagem de palavras.
- **Destaques (highlight) + comentários**: selecione um trecho durante a leitura para marcá-lo em amarelo e, se quiser, comentar.
  - Na leitura aparece **só o marca-texto amarelo**.
  - Na tela inicial aparecem **todos os destaques com seus comentários** — clique para reabrir o texto no trecho exato.
- **Som ambiente** 🎧 — botãozinho no canto toca lo-fi de café ou chuva (YouTube) para ler relaxado, com controle de volume.
- **Salva tudo localmente** (localStorage): texto, preferências e destaques.

## ⌨️ Atalhos (no modo leitura)

| Tecla | Ação |
|-------|------|
| `Ctrl/Cmd + Enter` | Começar a ler |
| `Esc` | Voltar para edição |
| `F` | Tela cheia |
| `T` | Trocar tema |
| `+` / `−` | Aumentar / diminuir fonte |

## 🚀 Como usar

Abra o `index.html` no navegador. É só isso — não precisa de servidor nem build.

## 🛠️ Stack

HTML, CSS e JavaScript puros, em um único arquivo. Fontes: Newsreader, Fraunces, Archivo e JetBrains Mono (Google Fonts). Som ambiente via YouTube IFrame API.
