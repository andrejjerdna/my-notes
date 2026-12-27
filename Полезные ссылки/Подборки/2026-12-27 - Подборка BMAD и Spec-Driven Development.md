---
title: "Подборка: BMAD и Spec-Driven Development"
source: "подборка"
type: подборка
topic: "Подборки"
added: 2026-12-27
status: unread
tags:
  - bmad
  - sdd
  - spec-driven-development
  - openspec
  - llm
---

## О чём
Прямо по теме в базе знаний нашлись два видео: выпуск подкаста Podlodka #486 про Spec-Driven Development (SDD, BMAD, OpenSpec, вайб-кодинг) и доклад 2ГИС о внедрении OpenSpec на реальной фиче. Дополнительно подобраны материалы про ИИ-агентов для написания кода, локальные LLM и агентные задачи, которые задают контекст для SDD-подхода. Отдельных статей или заметок с разбором методологии BMAD в базе пока нет.

## Ключевые мысли
1. [Spec-Driven Development: SDD, BMAD, OpenSpec](https://youtu.be/JU13uM2b7WM?si=1BQCdDYuTK609BKE) — Выпуск подкаста Podlodka #486 про Spec-Driven Development SDD, BMAD, OpenSpec и вайб-кодинг, гость — мейнтейнер BMAD Алексей Верховский. Ключевой материал по теме запроса, даёт обзор самого подхода и фреймворка
2. [2ГИС про SDD и OpenSpec: ИИ пишет код за нас](https://youtu.be/XwF8XwmXbW4?si=eQM5yvNp7HtNC-9l) — Доклад Артура Фаизова из 2ГИС о попытке внедрить SDD и фреймворк OpenSpec на реальной фиче. Практический кейс что получилось и где возникли сложности
3. [share.google](https://share.google/tFmsiujAyFQm7wdZA) — Новость про ИИ-программиста Qoder от Alibaba, который создаёт приложения по описанию. Показывает альтернативный «агентный» вектор по сравнению со spec-driven подходом
4. [share.google](https://share.google/ORV5CpHgQXj5kJJr6) — Материал про адаптеры Hugging Face для Qwen3.8-27B под Pi и OpenCode — кодинг-агенты, через которые на практике применяются спецификации и промпты
5. [www.comss.ru](https://www.comss.ru/page.php?id=22391) — Обзор NVIDIA Personal AI Router 1.0.0 с поддержкой llama.cpp и Claude Code. Полезно для организации локального контура работы с кодинг-ассистентами
6. [platform.claude.com](https://platform.claude.com/docs/ru/build-with-claude/prompt-engineering/claude-prompting-best-practices) — Официальные рекомендации Anthropic по промпт-инжинирингу для Claude. Пригодится при составлении спецификаций и инструкций для агентов
7. [share.google](https://share.google/DsNp280gECOCC6u6i) — Заметка про компактную модель LFM3 на 1,7 млрд параметров, обходящую Qwen3.5 9B в агентных задачах. Контекст по выбору моделей для агентных пайплайнов
8. [Одна LLM хорошо, а CHORUS лучше](https://habr.com/ru/companies/sberbank/articles/1120294) — Статья Сбера про фреймворк CHORUS — ансамбль LLM и маршрутизация запросов. Может быть полезно, если спецификации обрабатываются несколькими моделями
9. [share.google](https://share.google/clMASTzopl0o2OMoF) — Разбор локальных LLM («всё, что вы хотели знать про локальные LLM»). Полезно для запуска кодинг-агентов и SDD-инструментов на собственных мощностях
