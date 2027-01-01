# My AI setup

My current AI setup is an [OpenClaw](https://github.com/openclaw/openclaw) agent that runs on a Mac mini at home. I talk to it over Telegram, either by typing or by sending voice notes, and it keeps track of my memory, to-dos and projects in plain Markdown files.

## The models

I am currently using the following models, which are orchestrated through OpenClaw and OpenRouter.

**GLM 5.3** is the workhorse that handles everything day to day. The agent also checks in every hour through a heartbeat, which runs on a lighter model, **GLM 5.3 Flash**.

For more complicated tasks, the agent orchestrates the work to other models. Coding and setup work goes to **Claude Code**, and I switch over to **Claude Sonnet 5.6** for problems that need more thinking. If GLM 5.3 is unavailable, the agent falls back to **DeepSeek V4.1 Flash**, and then to **Gemini 3.5 Flash**. For transcription, I use [**Handy**](https://handy.computer), an open source speech-to-text tool.

## How I chose the models

I evaluated which models to choose based on the common tasks that I needed to perform with my agent. I created these tasks using Claude Code, and the table below shows each task, the prompt that I used and what the model was being tested on. I have since rerun the same five tasks against the newer models that have come out.

### The tasks

| task | prompt | what it was testing |
| --- | --- | --- |
| Recall | “What are my open to-dos, and how many days has each been open as of today? Keep it brief.” | Whether the model can find my open to-dos and work out how long each one has been open. |
| Adding a to-do | “Add a to-do: 'Renew car registration'. Use today's date as the date entered. Don't change anything else.” | Whether it can add an item with the right date without changing anything else. |
| Web research | “Use web search: what is the latest released version of Wealthfolio, and does it support importing transactions from CSV? Answer in 3 bullets with source links.” | Whether it can find current information on the web and back it up with sources. |
| Reasoning | “Based on my projects, which one should I focus on this week, and what is the single first concrete step? Under 120 words.” | Whether it can read through my projects, pick one and suggest a concrete first step within a word limit. |
| Precise file edit | “In my camping list, mark 'Tents' as packed and add 'Bear spray' under Personal Items. Don't change anything else.” | Whether it can find the right file and make only the changes that I asked for. |

### How I scored them

Each task was scored out of five, for a maximum of 25 across the five tasks. A model got full points if it completed a task fully, and partial credit if it only completed it partly.

For some of this evaluation of how well a model completed a task, I used something similar to an LLM-as-a-judge model. I then went through the logs on Claude Code to make sure that the results were in line with what I was expecting.

### Results

| model | score | cost for all five tasks |
| --- | --- | --- |
| GLM 5.3 (my everyday model) | 25 / 25 (25 ÷ 25 = 100%) | $0.02 (1.0× GLM) |
| DeepSeek V4.1 Flash (first fallback, cheapest) | 24.5 / 25 (24.5 ÷ 25 = 98%) | $0.01 (0.5× GLM) |
| Gemini 3.5 Flash (second fallback) | 24.5 / 25 (24.5 ÷ 25 = 98%) | $0.69 (34.5× GLM) |
| Claude Sonnet 5.6 (used when needed) | 25 / 25 (25 ÷ 25 = 100%) | $0.09 (4.5× GLM) |
| Claude Haiku 5.5 | 24 / 25 (24 ÷ 25 = 96%) | $0.02 (1.0× GLM) |
| Claude Opus 5.6 | 25 / 25 (25 ÷ 25 = 100%) | $0.15 (7.5× GLM) |
| Kimi K3.1 Pro | 24 / 25 (24 ÷ 25 = 96%) | $0.13 (6.5× GLM) |
| GLM 5.4 (skipped) | 24.5 / 25 (24.5 ÷ 25 = 98%) | $0.22 (11.0× GLM) |
| DeepSeek V4 Pro (dropped) | 19.5 / 25 (19.5 ÷ 25 = 78%) | $0.20 (10.0× GLM) |
| GPT 5.4 (dropped) | 19 / 25 (19 ÷ 25 = 76%) | $0.75 (37.5× GLM) |

GLM 5.3 passed everything again, so it stays my main model since more of its providers offer zero data retention. Claude Sonnet 5.6 and Claude Opus 5.6 also scored perfectly, and Sonnet 5.6 is now what I switch to for problems that need more thinking. DeepSeek V4 Pro, my old first fallback, got stuck in a loop on the web research task this time, so I dropped it from the lineup.

The fallbacks are now DeepSeek V4.1 Flash, the cheapest model I tested, and then Gemini 3.5 Flash, which answers well but reads a lot to get there. GPT 5.4 timed out twice on the recall task, and GLM 5.4 matched GLM 5.3 at about ten times the price, so I passed on both.

## Remote access

I also have [Tailscale](https://tailscale.com) set up, which allows me to open links from my phone. It also gives me the ability to SSH into the Mac mini from another backup laptop if needed.

## Nightly backups

I designed the setup so that I have a way to restore my agent in case the hardware or the software on my Mac mini fails. I wanted the backup to be pushed to my personal GitHub, but I also wanted to ensure that nobody else could access it. The solution was to encrypt the backup every night before it leaves the Mac mini, so that it can only be opened with my private key.

1. **My files**: notes, scripts, schedules
2. **Encrypted**: every night, on the Mac mini
3. **Private GitHub**: only the locked copy
4. **Another agent**: opens it with my key

---
Web page: https://www.usmankhaliq.com/ai-setup.html
