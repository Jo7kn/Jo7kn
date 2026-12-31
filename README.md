<div align="center">

<img src="./header.svg" alt="Jo7kn. Build systems. Not excuses." width="100%" />

<br/><br/>

<a href="https://shieldplay.it"><img src="https://img.shields.io/badge/ShieldPlay-shieldplay.it-00FF9C?style=for-the-badge&labelColor=0d1117" alt="ShieldPlay" /></a>
<a href="https://deskmate.it"><img src="https://img.shields.io/badge/Deskmate-deskmate.it-00FF9C?style=for-the-badge&labelColor=0d1117" alt="Deskmate" /></a>
<a href="https://www.youtube.com/@mlpx14"><img src="https://img.shields.io/badge/YouTube-MLPX14-00FF9C?style=for-the-badge&logo=youtube&logoColor=white&labelColor=0d1117" alt="YouTube MLPX14" /></a>

</div>

## About me

I'm a developer from Italy who likes **logic, systems and automation**. I want to know how things work inside, then build something with it that people can use.

- **Building now:** ShieldPlay, an anti-cheat for Minecraft servers, and Deskmate, AI customer support for small businesses
- **Getting better at:** C/C++, low-level programming and backend architecture
- **How I work:** I build with AI tools like Claude, and I test and ship the result

## Projects

| Project | What it is | Status | Link |
|:--|:--|:--|:--|
| [**ShieldPlay**](#shieldplay) | Real-time anti-cheat platform for Minecraft servers | 🟢 Live | [Website](https://shieldplay.it) |
| [**Deskmate**](#deskmate) | AI customer support for small businesses | 🟡 Waitlist open | [Website](https://deskmate.it) |
| [**NeuroPDF**](#neuropdf) | AI toolbox for chatting with PDFs, writing, code and more | 🔵 Public code | [Code](https://github.com/Jo7kn/PDF-AI) |
| [**MLPX14 Studio**](#mlpx14-studio) | Animated videos drawn by code and published every day | 🟢 Running | [YouTube](https://www.youtube.com/@mlpx14) |
| [**Live Chat Clipper**](#live-chat-clipper) | Turns Twitch and Kick chat spikes into vertical clips | 🟢 Working | Private |
| [**Marea**](#marea) | Walk through an invented seaside tower in the browser | 🔵 Demo | Private |
| [**Fire Station Simulator**](#fire-station-simulator) | Firefighter game on Roblox | 🔵 In development | Private |
| [**Trend Finder**](#trend-finder) | AI agent that looks for resale opportunities | ⚪ Prototype | Private |
| [**CreaShop**](#creashop) | Full-stack store for digital services | ⚪ Prototype | Private |
| [**NeuroX Chat**](#neurox-chat) | Private AI chat that runs on a local model | ⚪ Prototype | [Code](https://github.com/Jo7kn/dev-playground/tree/HEAD/NeuroX%20Chat%20App) |

### ShieldPlay

**Real-time protection. Evidence-first detection.** ShieldPlay shows server staff *why* a player was flagged before they act.

- Checks movement, combat, reach, velocity and packets, and correlates several signals before logging a violation
- Live cloud dashboard for players, violations and server health, across multiple servers
- Lightweight server agent, with Discord and webhook alerts and an API
- Works with Paper, Purpur, Spigot and Bukkit, from Minecraft 1.8 to the latest release

`Java` `Node.js` `TypeScript` `PostgreSQL` `Docker` · **[shieldplay.it](https://shieldplay.it)**

### Deskmate

An assistant that answers customers using only the business's own documents, FAQs and web pages. When it doesn't know, or the case is urgent, it hands the chat to a person.

- One inbox for website chat, WhatsApp and Instagram
- Semantic search over each business's content, with replies in six languages
- WhatsApp Cloud API integration with signed webhooks and human handoff
- Data isolated per business and stored in the EU

`TypeScript` `Supabase` `PostgreSQL` `Edge Functions` `Claude API` · **[deskmate.it](https://deskmate.it)**

### NeuroPDF

A web app with ten AI tools in one place. It started as a way to chat with PDFs and grew into a full toolbox.

- Ask questions about a document and pull out dates and deadlines
- Tools for writing, email, code, images, contracts, data, study, translation and file conversion
- Accounts, team workspaces, plans and an admin panel

`Next.js` `TypeScript` `Supabase` `Stripe` `NVIDIA NIM` `React Three Fiber` · **[View the code](https://github.com/Jo7kn/PDF-AI)**

### MLPX14 Studio

An automated studio for short animated videos. Every frame is drawn by code, then voiced, captioned, rendered and published to YouTube, TikTok and Instagram.

- Custom **"Tempo Ciano"** style: 2D cartoon characters in low-poly 3D worlds
- Original series ***Il telefono contro...***, starring Drin, a red telephone
- Scheduled jobs that write, render and publish new episodes daily

`JavaScript` `Three.js` `Python` `FFmpeg` `Text-to-speech` · **[Watch on YouTube](https://www.youtube.com/@mlpx14)**

### Live Chat Clipper

A Python tool that uses chat as a hype sensor. When a Twitch or Kick chat explodes, it cuts that moment from the live video and edits it into a clip ready to post.

- Counts *different people* chatting against the channel's normal rhythm, so one spammer can't trigger a clip
- Keeps a rolling video buffer, so the clip starts before the chat reacts
- Exports 1080x1920 split-screen video with automatic subtitles

`Python` `asyncio` `WebSockets` `Streamlink` `FFmpeg` `faster-whisper`

### Marea

A demo site for an invented 30-floor tower by the sea. Pick a floor, enter from the balcony and look around in 360 degrees.

- Living room, bedroom and bathroom, connected by doors you walk through
- A slider that moves the whole scene from sunset to night
- Tower and rooms modelled and rendered from Python scripts in Blender

`JavaScript` `Shaders` `Blender` `Python`

### Fire Station Simulator

A Roblox game about running a fire station: drive the engine, connect the hose and put out fires around the city.

- 65 playable buildings that can catch fire
- Drivable vehicles, with extinguishers, hoses and rescue gear
- Custom interface and interaction prompts for keyboard, touch and gamepad

`Luau` `Roblox Studio`

### Trend Finder

An agent that collects market listings every 15 minutes, analyzes them with AI and marks each product as buy, watch or ignore.

- Product analyzer, opportunity dashboard with realtime updates, and alerts
- API with authentication, validation, rate limiting and usage limits per plan

`React` `Node.js` `Express` `Supabase` `OpenAI API` `Docker`

### CreaShop

A store for websites, bots and digital products, with a catalog, cart, checkout, customer accounts and an admin panel.

- Prices are recalculated on the server, and orders are confirmed by Stripe webhooks
- Passwordless login and row-level security on the database

`Next.js` `TypeScript` `Supabase` `Stripe` `Tailwind CSS`

### NeuroX Chat

A chat app that talks to a language model on your own computer, so conversations stay private.

- Multiple sessions with search, automatic titles, export and themes
- FastAPI backend with streaming, retries and a response cache

`React` `TypeScript` `Python` `FastAPI` `Ollama` · **[View the code](https://github.com/Jo7kn/dev-playground/tree/HEAD/NeuroX%20Chat%20App)**

<details>
<summary><b>More things I build</b></summary>

<br/>

- **[eBay Price Tracker](https://github.com/Jo7kn/dev-playground/tree/HEAD/Web%20Scrapping):** saves price history and shows it in a Streamlit dashboard
- **[Company website](https://github.com/Jo7kn/dev-playground/tree/HEAD/Site%20Company):** responsive business site in React and Tailwind CSS
- **Discord bots:** slash commands, tickets, shops and orders, roles, permissions and logging
- **Monster vs Survivors:** a multiplayer survival game on Roblox, set in an airport
- **Machine learning:** data analysis, preprocessing and small models in Python
- **Arduino and embedded:** sensors, microcontrollers and low-level logic
- **Unity:** learning, with a focus on systems and mechanics over graphics

</details>

## Tech stack

| Area | Tools |
|:--|:--|
| **Languages** | ![C](https://img.shields.io/badge/C-0d1117?style=flat-square&logo=c&logoColor=00FF9C) ![C++](https://img.shields.io/badge/C%2B%2B-0d1117?style=flat-square&logo=cplusplus&logoColor=00FF9C) ![Python](https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=00FF9C) ![Java](https://img.shields.io/badge/Java-0d1117?style=flat-square&logo=openjdk&logoColor=00FF9C) ![JavaScript](https://img.shields.io/badge/JavaScript-0d1117?style=flat-square&logo=javascript&logoColor=00FF9C) ![TypeScript](https://img.shields.io/badge/TypeScript-0d1117?style=flat-square&logo=typescript&logoColor=00FF9C) ![Luau](https://img.shields.io/badge/Luau-0d1117?style=flat-square&logo=lua&logoColor=00FF9C) |
| **Backend and web** | ![Node.js](https://img.shields.io/badge/Node.js-0d1117?style=flat-square&logo=nodedotjs&logoColor=00FF9C) ![Next.js](https://img.shields.io/badge/Next.js-0d1117?style=flat-square&logo=nextdotjs&logoColor=00FF9C) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0d1117?style=flat-square&logo=postgresql&logoColor=00FF9C) ![Supabase](https://img.shields.io/badge/Supabase-0d1117?style=flat-square&logo=supabase&logoColor=00FF9C) ![Stripe](https://img.shields.io/badge/Stripe-0d1117?style=flat-square&logo=stripe&logoColor=00FF9C) ![Docker](https://img.shields.io/badge/Docker-0d1117?style=flat-square&logo=docker&logoColor=00FF9C) ![React](https://img.shields.io/badge/React-0d1117?style=flat-square&logo=react&logoColor=00FF9C) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0d1117?style=flat-square&logo=tailwindcss&logoColor=00FF9C) ![FastAPI](https://img.shields.io/badge/FastAPI-0d1117?style=flat-square&logo=fastapi&logoColor=00FF9C) |
| **Bots and automation** | ![Discord.js](https://img.shields.io/badge/Discord.js-0d1117?style=flat-square&logo=discord&logoColor=00FF9C) ![FFmpeg](https://img.shields.io/badge/FFmpeg-0d1117?style=flat-square&logo=ffmpeg&logoColor=00FF9C) ![Three.js](https://img.shields.io/badge/Three.js-0d1117?style=flat-square&logo=threedotjs&logoColor=00FF9C) ![Claude](https://img.shields.io/badge/Claude-0d1117?style=flat-square&logo=claude&logoColor=00FF9C) ![Ollama](https://img.shields.io/badge/Ollama-0d1117?style=flat-square&logo=ollama&logoColor=00FF9C) |
| **Machine learning** | ![NumPy](https://img.shields.io/badge/NumPy-0d1117?style=flat-square&logo=numpy&logoColor=00FF9C) ![Pandas](https://img.shields.io/badge/Pandas-0d1117?style=flat-square&logo=pandas&logoColor=00FF9C) ![scikit-learn](https://img.shields.io/badge/scikit--learn-0d1117?style=flat-square&logo=scikitlearn&logoColor=00FF9C) |
| **Games and hardware** | ![Roblox Studio](https://img.shields.io/badge/Roblox%20Studio-0d1117?style=flat-square&logo=robloxstudio&logoColor=00FF9C) ![Unity](https://img.shields.io/badge/Unity-0d1117?style=flat-square&logo=unity&logoColor=00FF9C) ![Arduino](https://img.shields.io/badge/Arduino-0d1117?style=flat-square&logo=arduino&logoColor=00FF9C) ![Blender](https://img.shields.io/badge/Blender-0d1117?style=flat-square&logo=blender&logoColor=00FF9C) |
| **Tools** | ![Git](https://img.shields.io/badge/Git-0d1117?style=flat-square&logo=git&logoColor=00FF9C) ![Linux](https://img.shields.io/badge/Linux-0d1117?style=flat-square&logo=linux&logoColor=00FF9C) |

## GitHub activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Jo7kn&show_icons=true&hide_border=true&bg_color=0d1117&title_color=00FF9C&icon_color=00FF9C&text_color=f0f6fc" height="165" alt="GitHub stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jo7kn&layout=compact&hide_border=true&bg_color=0d1117&title_color=00FF9C&text_color=f0f6fc" height="165" alt="Most used languages" />

<img src="https://streak-stats.demolab.com?user=Jo7kn&hide_border=true&background=0d1117&ring=00FF9C&fire=00FF9C&currStreakLabel=00FF9C&sideLabels=f0f6fc&currStreakNum=f0f6fc&sideNums=f0f6fc&dates=8b949e" alt="GitHub streak" />

</div>

## Goals

- [x] Put a real product online
- [ ] Open Deskmate to its first customers
- [ ] Release Fire Station Simulator
- [ ] Publish high-quality open-source Discord bots
- [ ] Get strong in C/C++ and low-level programming
- [ ] Build machine learning and hardware projects that solve a real problem

<div align="center">

<br/>

<img src="https://komarev.com/ghpvc/?username=Jo7kn&color=00FF9C&style=flat-square" alt="Profile views" />

</div>
