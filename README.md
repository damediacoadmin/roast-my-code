# 🔥 roast-my-code

**Your code is bad and you should feel bad. But also, here's how to fix it.**

An [OpenClaw](https://openclaw.com) skill that delivers brutally honest code reviews disguised as entertainment. Think Gordon Ramsay if he reviewed pull requests instead of restaurants.

## What It Does

1. 📥 **Accept code** — paste it, drop a file path, or share a GitHub URL
2. 🔍 **Analyze** — bugs, bad patterns, security holes, style crimes
3. 🔥 **Roast** — deliver feedback that's funny, brutal, and actually helpful
4. 💡 **Improve** — genuine suggestions you can act on
5. 💀 **Score** — from 🔥 (clean) to 💀 (mass casualty event)

## The Roast Score

| Score | Emoji | Meaning |
|-------|-------|---------|
| 1-3 | 🔥 | Clean code, minor nitpicks |
| 4-5 | 🍳 | Medium rare |
| 6-7 | 🗑️ | Needs serious work |
| 8-9 | ☠️ | Call 911 |
| 10 | 💀 | Mass casualty event |

## Sample Output

> ## 🔥 The Roast
>
> You named your variable `data2`. Not `userData`, not `processedRecords` — just `data2`. What happened to `data1`? Did it not survive the code review?
>
> Line 15: `eval(user_input)` — congratulations, you just gave every script kiddie on the internet root access. This isn't a security hole, it's a security canyon.
>
> ## 💡 The Real Talk
>
> 1. **Never `eval()` user input** — use `ast.literal_eval()` or proper parsing
> 2. **Name your variables** like someone else will read this (they will)
>
> ## Roast Score: ☠️ 9/10
>
> *"I've seen better security in a screen door submarine."*

## Install

Drop into your OpenClaw skills directory:

```
skills/public/roast-my-code/
```

## Triggers

- "roast my code"
- "review this code"
- "code review"
- Just paste code and ask for feedback

## Supports

Python · JavaScript · TypeScript · Rust · Go · Java · C/C++ · SQL · and anything else you can throw at it

## Why?

Because code reviews don't have to be boring. And because your `except: pass` deserves to be called out publicly.

---

**Built for [OpenClaw](https://openclaw.com)** · Made with 🔥 and questionable variable names
