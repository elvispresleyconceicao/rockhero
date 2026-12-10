# Rock Hero

Jogo de rock estrelando o guitarrista da foto do Elvis — sorriso largo, punho erguido, guitarra elétrica preta, pulseiras de couro com tachas, camiseta cinza.

## Fase 1 — Esquenta, Palco!

Fase inicial fácil: atravesse o palco, pegue 8 notas, desvie ou pule nos amplificadores, use o solo de guitarra e chegue ao Amplificador Gigante.
Teclado e botões de toque no celular.

## Fases diárias

Fases 2 a 8, uma por dia às 8h, de 11 a 17 de dezembro de 2026, cada uma com 3 novas reviravoltas.
Fase 2, escolhida pelo Elvis: Turnê Noturna — fase à noite, notas valem o dobro, mas morcegos roubam pontos.

## Como jogar no navegador

Abra `www/index.html` no navegador, ou rode `npm run dev` para servir a pasta `www`.

## Como gerar o .exe (Windows) e o .apk (Android)

O jeito certo aqui é o GitHub Actions:

1. Crie um repositório no GitHub (nome: `rockhero`, `elvispresleyconceicao/rockhero`) e envie todo este projeto.
2. A cada push na branch `main`, o workflow `.github/workflows/build.yml` roda:
   - Windows: instala Node, instala dependências, empacota com Electron Builder e publica o `.exe` como artefato da execução.
   - Android: instala Node e Java 17, sincroniza o Capacitor, compila com Gradle e publica o `.apk` (debug) como artefato da execução.
3. Baixe o `.exe` e o `.apk` na aba Actions da execução, em Artifacts.

## Estrutura

- `www/index.html` — o jogo completo (exportado do artefato web)
- `electron/main.js` — janela do Electron para Windows
- `capacitor.config.json` — configuração do Capacitor para Android
- `.github/workflows/build.yml` — builds de .exe e .apk
- `assets/heroi-rock.webp` — arte do herói
