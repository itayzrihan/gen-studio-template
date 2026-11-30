# Gen Studio template

A folder layout for preparing a video series for **Gen Studio** in [POCUT](https://pocut.vxu.me), with the help of your own AI agent (Claude Code, Codex or another).

## How to use it

1. Give your AI agent this repository and what you have: the story or script, notes, images.
   > Clone https://github.com/itayzrihan/gen-studio-template, read AGENTS.md, and prepare my series in a new branch.
2. The agent clones it and creates a **branch for every new series**, so `main` stays a clean template.
3. It works on your computer. It pushes only if you ask, and only to your own repository.
4. It fills `series.json`, the character sheets, places, objects and one folder per episode.
5. Import the result in POCUT: **Gen Studio → Import a series folder** (the folder or a ZIP of it). Agents connected through the POCUT MCP can import it directly.

The full instructions for agents are in [AGENTS.md](AGENTS.md). A filled example: [series.example.json](series.example.json) and [episodes/01-example](episodes/01-example).

## בעברית

תבנית להכנת סדרת סרטונים ל־Gen Studio ב־POCUT בעזרת סוכן ה־AI שלך. נותנים לסוכן את הכתובת של המאגר הזה ואת החומרים (סיפור, תסריט, תמונות). הסוכן משכפל את התבנית, פותח ענף חדש לכל סדרה כדי שהתבנית תישאר נקייה, עובד על המחשב שלך ולא דוחף לשום מקום אלא אם ביקשת, ורק למאגר שלך. בסוף מייבאים את התיקייה (או ZIP שלה) ב־Gen Studio דרך "Import a series folder".
