# Planejador de Cultura na Cidade · ARA 6036

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6036/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6036/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Cultura na Cidade logo">

**Agenda cultural da cidade por semana.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Agenda cultural da cidade por semana. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Prazo vira número semanal: tarefas da cidade restantes divididas pelas semanas do plano. Ajuste o ritmo à semana que você realmente tem, nunca pule o compromisso do qual o resto depende.
- Cultura se esconde à vista: museus, teatros, bibliotecas e ingressos gratuitos enchem a semana se a agenda for sua.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo. Para decisões de saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60360> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Eventos culturais planejadas** = `74.0`
- **Já feito** = `18.5`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `8.0`

Saídas:

- **Falta fazer**: `55.5`
- **Necessário por semana**: `6.94`
- **Projeção no prazo**: `26.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara6036 demo
Culture in the City Planner
{"agent": "ara6036", "name": "Culture in the City Planner", "inputs": [74.0, 18.5, 1.0, 8.0], "result": [55.5, 6.94, 26.5, 25.0]}
$ ./bin/ara6036 calculate 74.0 18.5 1.0 8.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara6036","port":60360}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Cultura se esconde à vista: museus, teatros, bibliotecas e ingressos gratuitos enchem a semana se a agenda for sua.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
