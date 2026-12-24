# 📅 ARA 4080 · Planificador · Feriados y fechas especiales

[![CI](https://github.com/allyxzs/ara4080/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4080/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara4080/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara4080/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara4080/)

## Acerca de
Agente de celebración local-first y trilingüe para **Feriados y fechas especiales** en el rol de **Planificador**. Planifica tareas, plazos, presupuesto y cuenta regresiva.

- 📅 Calendario de fechas
- 📅 Lista de tarjetas
- 📅 Plan del feriado
- 📅 Nota de la tradición

## Captura
![ARA 4080 screenshot](docs/screenshot.png)

## Demostración
![ARA 4080 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas, sin rastreo y sin envío de invitaciones reales. Los nombres de invitados nunca salen del dispositivo. Es una herramienta educativa de planificación, no un servicio de reservas ni mensajería.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara4080.cr` with specs in `spec/ara4080_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
