# Cronista de Passarelas e Desfiles · ARA 4892

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4892/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4892/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Passarelas e Desfiles logo">

**Cronista de passarelas e desfiles com linha do tempo, marcos, anotações e retrospectiva.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Cronista de passarelas e desfiles com linha do tempo, marcos, anotações e retrospectiva. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Escreva o diário de ateliê enquanto está quente: o que vestiu bem, o que repuxou e a nota que você agradecerá na próxima prova.
- Desfile é cronometragem com roupa: ensaie trocas rápidas nos bastidores, numere cada look e deixe o kit de reparo onde a camareira alcança no escuro.
- Progresso é informação, não pressão: uma semana de costura mais lenta é dado para o plano, e o descanso de mãos e olhos vem antes da pressa para a prova.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seu guarda-roupa, suas medidas corporais ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:48920> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Memórias a registrar (planos de desfile)** = `40.0`
- **Já registradas** = `10.0`
- **Registradas por semana** = `3.0`
- **Semanas da retrospectiva** = `9.0`

Saídas:

- **Falta registrar**: `30.0`
- **Necessário por semana**: `3.33`
- **Projeção de registradas**: `37.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4892 demo
Runways & Shows Chronicler
{"agent": "ara4892", "name": "Runways & Shows Chronicler", "inputs": [40.0, 10.0, 3.0, 9.0], "result": [30.0, 3.33, 37.0, 25.0]}
$ ./bin/ara4892 calculate 40.0 10.0 3.0 9.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4892","port":48920}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seu guarda-roupa e suas medidas corporais nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho, e medidas corporais ficam só neste aparelho. Respeite direitos autorais de moldes e desenhos; use moldes comerciais sob a licença deles. Desfile é cronometragem com roupa: ensaie trocas rápidas nos bastidores, numere cada look e deixe o kit de reparo onde a camareira alcança no escuro.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (48xx · Moda, Têxtil & Vestuário).
