# Taste

Taste is a design guide for your AI. It helps Claude, Codex, Cursor and others design websites and apps that fit your product, and don't look like everyone else's.

- It asks about your product before it draws anything.
- It gives your AI real numbers for spacing, text, colour and buttons.
- It keeps the page calm, with one thing people remember.

> [!NOTE]
> This is an early draft. I'm testing the rules one by one, so some of them will change.

## Set it up once

You'll type these in your Terminal, the app where you run commands. Taste comes through [Samebook](https://github.com/grtsnx/samebook), a small free tool I made that shares your rules with all your AI tools.

1. Install [Bun](https://bun.sh), the free tool that runs Samebook. Skip this if you have it.
2. Install Samebook:

   ```bash
   bun install -g github:grtsnx/samebook
   ```

3. Connect it to your AI tools:

   ```bash
   samebook connect all
   ```

4. Add Taste:

   ```bash
   samebook connect taste
   ```

5. Restart any AI tool you had open.

## Check that your AI has it

Start a new chat and type:

```text
samebook check
```

Your AI should say that Samebook is connected and list Taste. If it doesn't, type the same thing in your Terminal to see what's wrong.

## Design something

Tell your AI what you're making. A rough idea, a document or a link is fine:

```text
I want to design a website for my product. Here's what it does: ...
```

Here's what should happen:

1. It asks about your product.
2. It suggests a direction and the actual words for your pages.
3. You change what you don't like.
4. Once you say yes, it chooses the idea that fits your product best and draws the full page.
5. It designs the rest to match.

If your AI can draw in a tool like [pen.dev](https://pen.dev) or Figma, you'll see the design before any code gets written.

## Make it yours

This is my taste, and yours will be different. Just tell your AI what to change:

- *"Change this in Taste for me: phone headlines should be 34px."*
- *"I don't like rounded corners. Remember that for Taste."*
- *"What have I changed in Taste?"*

Your changes are saved in your own Samebook. They always win over the guide, and a new version won't wipe them out.

## Get new versions

- **You don't have to do anything.** Samebook looks for a new version each time you start a chat.
- **To see your version:** `samebook guides`
- **To remove Taste:** `samebook disconnect taste`

## Don't want to install anything?

1. Download [`TASTE.md`](TASTE.md) and put it in your project folder.
2. Paste this into your AI tool:

   ```text
   Read TASTE.md and follow it. I want to design a website for my product.
   ```

You'll need to download it again when there's a new version.

## What's in here

- [`TASTE.md`](TASTE.md): the design guide. It goes from small things like spacing up to whole pages, then motion and 3D.
- [`WRITING.md`](WRITING.md): how to write docs that sound like a person wrote them.

A lot of the numbers came from measuring sites I love, like Bachs, Calendly and Cencori. The rest are my best suggestions so far.

## Got stuck, or disagree with a rule?

[Open an issue](https://github.com/grtsnx/taste/issues) and tell me what you were designing and what happened.

Made by [Abolade Greatness](https://grtsnx.com)
