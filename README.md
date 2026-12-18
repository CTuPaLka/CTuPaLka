# CTuPaLka · Frontend & macOS

I build web interfaces with **TypeScript, React and Next.js** and desktop tools with **Swift**. My web projects range from publishing workflows to interactive boards. On the Mac, I build tools that help me switch between writing code in English and typing in Russian.

## [FlipKey](https://github.com/CTuPaLka/FlipKey) · A keyboard shortcut for bilingual typing

I wanted to fix a word typed in the wrong keyboard layout without autocorrect changing my variable names. FlipKey runs in the macOS menu bar and waits for a shortcut.

| What I type | What I press | What I get |
| --- | --- | --- |
| `Ghbdtn` | Ctrl + Esc | `Привет` and Russian input |
| `йцqw` | Ctrl + Esc | `qwйц` and Russian input |
| `руддщ` | Ctrl + Esc | `hello` and English input |

The tricky part was distinguishing a second press from a correction after more typing. FlipKey tracks the previous edit boundary so it can convert just the newly typed characters.

[Read the implementation](https://github.com/CTuPaLka/FlipKey/blob/main/FlipKey.swift) · [Build it locally](https://github.com/CTuPaLka/FlipKey#установка-из-исходников)

## Selected web projects

| Project | What to look at | Stack |
| --- | --- | --- |
| [Startup directory](https://github.com/CTuPaLka/next15_app-startups) | How submission, startup detail and author pages connect to a content backend | Next.js, TypeScript, Sanity, NextAuth |
| [Chess](https://github.com/CTuPaLka/chess-ulbi) | How the [board, cells and individual pieces](https://github.com/CTuPaLka/chess-ulbi/tree/HEAD/src/models) are modelled separately from React components | React, TypeScript |
| [Market dashboard](https://github.com/CTuPaLka/learning-project) | A learning project exploring coin details, charts and portfolio views | React, TanStack Query, Zustand, Chart.js |

## Tools I work with

**Web** · TypeScript, JavaScript, React, Next.js, Tailwind CSS  
**Data and forms** · TanStack Query, Sanity, React Hook Form, Zod  
**macOS** · Swift, AppKit, Accessibility, Core Graphics
