# Taste

Ask an AI to design you a "clean, modern" website and you know what you'll get. The same page everyone else got.

It isn't really the AI's fault. "Clean" and "modern" can mean anything, so it guesses.

Taste is a guide that takes the guessing out. It tells your AI how big a headline should be, how wide text should run and when to open a modal. And it makes your AI learn about your product before it draws anything.

I started it because I was tired of designing every new project from scratch.

> [!NOTE]
> This is an early draft. I'm testing the rules one by one, so some of them will change.

## Set it up once

This way, every AI tool you use knows about Taste, in every project. It works through [Samebook](https://github.com/grtsnx/samebook), a small free tool I made that shares your rules between AI tools.

1. Install [Bun](https://bun.sh), the free tool that runs Samebook. Skip this if you have it.
2. Open your Terminal, the app where you type commands, and install Samebook:

   ```bash
   bun install -g github:grtsnx/samebook
   ```

3. Connect it to the AI tools on your computer:

   ```bash
   samebook connect all
   ```

4. Add Taste:

   ```bash
   samebook connect taste
   ```

   You'll see `Connected Taste` and its version number.
5. Start a new chat in Claude Code, Codex, Cursor or Gemini, and say what you want to design:

   ```text
   I want to design a website for my product. Here's what it does: ...
   ```

Your AI should talk to you first. It'll ask about your product, then suggest a direction and the actual words for your pages. It only starts designing once you say yes.

If it can draw in a design tool like [pen.dev](https://pen.dev) or Figma, you'll see the design before any code gets written.

### Getting new versions

You don't have to do anything. Samebook checks for a new version each time you start a chat. To see which one you have, run `samebook guides`.

Changed your mind? `samebook disconnect taste` removes it.

## Or just use the file

Don't want to install anything? Download [`TASTE.md`](TASTE.md), put it in your project folder and paste this into your AI tool:

```text
Read TASTE.md and follow it. I want to design a website for my product.
```

You'll need to download it again when there's a new version.

## What's in the guide

It starts with your product. Then it works up from small things to big ones: spacing, text, colour and buttons first, then sections, whole pages and app screens. Motion and 3D come last.

One idea runs through all of it: **keep everything quiet except one thing.**

Think of a calm page with one element people remember the next day. The guide helps your AI find that one thing in what your product does.

A lot of the numbers came from measuring sites I love, like Bachs, Calendly and Cencori. The rest are still my best suggestions.

## Make it yours

This is my taste, and yours will be different. [Fork this repo](https://github.com/grtsnx/taste/fork), change the numbers in `TASTE.md` and delete what you don't agree with. It's only text, so you can't break anything.

Then connect your copy instead of mine:

```bash
samebook disconnect taste
samebook connect your-name/taste
```

When you change a rule later, raise the `version` in `guide.json` too. That's how Samebook knows there's something new.

## Writing docs too?

[`WRITING.md`](WRITING.md) does the same job for words. It helps your AI write docs and READMEs that sound like a person wrote them.

## Got stuck, or disagree with a rule?

[Open an issue](https://github.com/grtsnx/taste/issues) and tell me what you were designing and what happened.

Made by [Abolade Greatness](https://grtsnx.com)
