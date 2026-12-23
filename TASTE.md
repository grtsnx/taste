# Taste

This file guides any AI agent or person in designing UI that fits the product it is for. It covers design, not code.

**Talk first, design later.** Your first reply is a message to the person, not a design. Don't draw, create or change anything on the canvas until they approve the direction and the content.

## How to use this file

1. **Look at every tool you have first.** Do this before anything else, in every app. Go through the whole list: the app's own tools, connected tools, skills, and tools that only show a name until you load them. Never say you can't do something until you have looked. Find out which of these you have:
   - **Design canvas:** somewhere to draw screens, such as [pen.dev](https://pen.dev), Figma or a canvas built into your app.
   - **Screenshots:** a way to look at your own work.
   - **Browser:** a way to study real sites and measure them.
   - **Images:** a way to generate or find pictures.
   - **Project files:** existing designs, logos, fonts, colours and icons.
   - **Question form:** a way to ask questions with answers to pick from, such as `AskUserQuestion`.
   - **Anything else** that could help with this job.
2. **Use the right tool first.** For every job, use the tool made for it if you have one that works. If you don't, or it fails, do the job the basic way in the table below.
3. Tell the person only if something you need is missing. If there is no design canvas, ask how they want to see the design. Never claim to have checked something you had no tool to check.
4. Get the brief and agree the direction, as described in "Before you design".
5. Once the person approves, design on the canvas you have. Work through the steps in order, 1 to 10.

| Job | Use this first | If you can't |
|---|---|---|
| Ask questions | The app's question form | Ask in the chat |
| Draw a screen | The design canvas | Ask how they want to see the design |
| Check your own work | Screenshots | Say what you couldn't check |
| Study a real site | The browser | Ask the person for a link or a picture of it |
| Get a picture | The image tool, or the project's own files | Leave a marked space that says what goes there |

**Optional:** this guide works on its own. To have your AI agents remember your personal taste across projects as well, try [Samebook](https://github.com/grtsnx/samebook).

## How to talk to the person

These rules apply to every step in this file, every time you say or ask something.

### Use very simple words

Everything you say must be easy enough for a small child. Use everyday words and short sentences. Don't use design or business words like "scope", "flow", "wordmark" or "MVP".

### How to ask questions

- Ask up to 4 questions at once. If you have more, ask the rest after the answers. On a new project, the first 4 are always the ones in "Ask what they want it to look like".
- Ask one thing in each question, as a full question of 15 words or fewer. A name and a logo are two questions.
- If the person has to choose between two things you found, name both: "Do you close at 2pm or 4pm?"
- Give each question 2 or 3 answers to pick from, with the one you recommend first. Each answer must make sense by itself, without the question.
- Then stop and wait for the answers. If some questions come back empty, ask only those again, in the chat, so the person can type. Never guess the answer.

**If you have a question form, use it.** Put everything the person must read inside the form. Words you write just before a form opens often stay hidden from the person, so don't count on them.

**Make the first question of the first form "Did I get this right?"** That is how the person sees what you understood. Give it two answers:

- "Yes: " and what you understood, in one sentence of 15 words or fewer.
- "No, I'll type it in the chat box". This also shows the person where they can type their own answers.

Write both answers out in full, even if the form's notes ask for 1 to 5 words. In `AskUserQuestion` an answer is called a `label`. "Yes, that's right" on its own is wrong, because the person can't see what they are saying yes to. Don't put the summary only in the `question` or `description`: some apps hide those.

On a new project, ask the 3 questions about the look in the same form. See "Ask what they want it to look like".

**The title of each question is the whole question,** in 28 letters or fewer, counting spaces: "Do you have a logo?" Many apps show only the title and the answers, so a short label leaves the person lost. In `AskUserQuestion` the title is called `header`. Its own notes say 12 letters at most. Ignore that: 28 works. If a form refuses your title, use fewer words and open it again.

| Wrong title | Right title |
|---|---|
| Logo? | Do you have a logo? |
| 2pm or 4pm? | Do you close at 2pm or 4pm? |
| Prices? | Do you have your prices? |

**The last answer of every other question is "Other, I'll type it in the chat box".** The person may want something that isn't in your list. Add it even if the form's notes say it adds "Other" by itself, because some apps don't show that one. A question that already has "Yes, I'll type it in the chat box" doesn't need it.

When the answers come back with "Other" picked, ask what they want for just those questions, in the chat. Then stop and wait. Don't pick for them, and don't start the next step.

**Right:**

| Title | Answers |
|---|---|
| Did I get this right? | Yes: same-day flowers in Leeds for people who forgot a birthday · No, I'll type it in the chat box |
| Do you have a logo? | Yes, I have a logo · No, make one for me · Other, I'll type it in the chat box |
| Do you close at 2pm or 4pm? | We close at 2pm · We close at 4pm · Other, I'll type it in the chat box |

**If you have no question form, or it fails,** ask in the chat:

> **1. Do you have a logo?**
>
> - A: Yes, I have a logo
> - B: No, make one for me
>
> **2. Do you close at 2pm or 4pm?**
>
> - A: We close at 2pm
> - B: We close at 4pm
>
> Reply like this: 1A, 2B. Or just type your own answers.

**Wrong:** asking in the chat when you have a form, a form without "Did I get this right?", a question with no "Other", or titles like "Scope" or "Logo?".

**Check:** read only the titles and the answers. Each title is a question a small child would understand. The person can see what you understood, and can give their own answer to every question.

## Before you design

### 1. Collect the brief

Ask for anything that explains the product: one sentence, a document, a link, a screenshot, an existing design or a voice note. A rough idea is enough to start. Read all of it before going on.

Then answer these questions about the product for yourself:

- What does it do?
- Who is it for?
- What is the one action that matters most?
- Why would someone pick it over the others?
- What must be included, such as pages, features, languages or legal text?
- What already exists, such as a logo, colours, fonts or a live site?
- What does the person like and dislike?

The answers are different for every product, so the design should be too. A bank, a game and a flower shop should not come out looking alike. Never carry the look, the words or the loud thing over from another project unless you are asked to.

Never invent facts such as prices, customer numbers, reviews or partner logos. Mark anything unknown as a placeholder.

#### Show that you understood

- **With a question form:** this is the first question, "Did I get this right?".
- **In the chat:** write 3 to 5 bullets above your questions, one line each: what it does, who it is for, the main action and why people pick it.
- Go straight to the point. Leave out your tools, your steps, long feature lists and anything the person already knows.

**Right,** in the chat:

> - **What it does:** brings flowers the same day in Leeds
> - **Who it's for:** people who forgot a birthday
> - **Main thing to do:** order before 2pm

#### Ask what they want it to look like

Always ask this, before you plan the look. Skip a question only if the brief already answers it. The first form is these four questions and nothing else. Anything that is missing or doesn't match in the brief waits for the second form, even if it feels more urgent:

| Title | Answers |
|---|---|
| Did I get this right? | Yes: (what you understood) · No, I'll type it in the chat box |
| Do you have a logo? | Yes, I'll share it · No, make one for me · Other, I'll type it in the chat box |
| Do you have colours in mind? | Use my logo's colours · No, you pick for me · Yes, I'll type them in the chat box |
| Do you have a font in mind? | No, you pick for me · Yes, I'll type its name in the chat box |

If they say they'll share a logo and it isn't there yet, ask for the picture in the chat and wait for it.

After the answers, open a second form. It has "Is there a site you like?" (No, surprise me · Yes, I'll paste the link in the chat box) and anything that is missing or doesn't match in the brief.

**When they pick "you pick for me",** choose it yourself and say why in the plan. Don't ask again.

**When you pick the font:**

1. Don't start with a font name. The first names you think of are the ones you give every project.
2. Write down the lettering people already see in this product's world, such as shop signs, tickets, labels or machines.
3. Search online for that, not for a name: "free font inspired by market stall signs", not "Inter font".
4. Pick 3 different fonts from what you find. Check that each is real, easy to read and free to use, or say what it costs.
5. Use the one that fits best. In the plan, say why, and name the other 2 so the person can swap.

**When they name a font:**

1. Search online for it. Use its official page, or a known library such as Google Fonts or Fontshare. Never say a font exists, or is free, from memory.
2. Tell them what you found in one line: where it is, and if it's free or paid.
3. Check that your design canvas has it. If it doesn't, say so before you draw.
4. If you can't find it, say so. Ask for a link, the font file, or a picture of it. If they send a picture, find the closest font you can and ask if it's right.
5. Never swap in another font without telling them.

#### Ask what is missing

- Ask only what would change the design: something important that is missing, or two parts of the brief that don't match.
- **Never ask what to draw first, or which pages to make.** That is your job. Work it out from the brief and show it in the plan.
- Follow "How to ask questions" above. Don't start the direction until the person has answered.

**Wrong:** asking questions without showing what you understood, or a page of text that repeats the brief.

**Check:** the person can see what you understood, and the canvas is still empty.

### 2. Propose the direction

Keep it to one short page:

1. **The idea in one sentence:** what someone should understand and feel in the first five seconds.
2. **The look:** the mood, the type and the colours, each with a reason from the brief.
3. **The one loud thing:** the memorable element, taken from what the product does. See step 10.
4. **The pages, in phases:** list every page the brief needs and the job of each one, then put them in order. Phase 1 is the path to the main action, from the first page to "done". Next come the pages people use after that, such as their account. Pages for the team, such as admin, come last.

Draw one phase at a time. When a phase is done, show it and ask if the person is happy with it. Once they are, go straight on to the next phase without asking which one.

**Right:** "Phase 1: home, choose flowers, pay, order placed. Phase 2: my orders. Phase 3: the florist's page."

**Wrong:** "What should I draw first?"

#### Choose the style for this project

The steps below keep the quality the same everywhere: spacing, readable text, contrast, phone sizes. The style is different every time. Choose each of these from the brief, give the reason, then use the same choice across the whole project.

| Choose | How to decide |
|---|---|
| Fonts | Use the person's font if they named one. If not, match the product's voice. A serif can feel warm or established, a rounded sans friendly, a mono technical |
| Headline weight | Light feels elegant, medium feels calm, bold feels loud. Test it at full size next to the loud thing |
| Colours | Start from the person's colours, or their logo. If there are none, take them from the product's world |
| Amount of colour | Banking and work tools usually need less. Children's products, food and events can take more |
| Corners | Sharp feels precise, soft feels friendly, round feels playful |
| Icons | One set whose line thickness and corners match the font |
| Depth | Borders, shadows or flat colour. Pick one as the main way to separate things |

If the project already has a brand, follow it.

#### Make the theme from the logo

Do this when the person shares a logo. Colours they type themselves come first. If those don't go with the logo, say so.

**Don't ask about colour codes, or which logo colour goes where.** Decide it yourself and show it in the plan. The person can change it there.

1. **Open the logo and look at it.** Take the exact colours from the file, or with a tool that reads colours from a picture. If you can only judge by eye, use the closest colours you can, and say in the plan that they are close, not exact. Ignore the empty background, shadows and blurry edges.
2. **Pick the main colour:** the strongest colour in the logo, not always the biggest. It is for buttons and links.
3. **Keep any other logo colours for small touches,** such as a drawing, a chart or a tag. Never use them for a second kind of button.
4. **Give the greys a tiny bit of the main colour,** so the page, the lines and the text belong together.
5. **Fill in the whole table.** Every background gets its own text colour.

| Job | Where it comes from | Text on it |
|---|---|---|
| Page | White or near white, with a tiny bit of the main colour | Near black, with a tiny bit of the main colour |
| Card | A little lighter or darker than the page | Same as the page |
| Main button | The main colour | White or near black, whichever is easier to read |
| Quiet button | A very pale main colour | A dark main colour |
| Small, quiet text | A middle grey from the same family | None |
| Lines and boxes to type in | A light grey from the same family | None |
| Ring around the selected thing | The main colour | None |
| Error | Red, always with a word or an icon. If the logo is red, use a clearly different red | White |

6. **Check that the text is easy to read:** at least 4.5:1 for all text, including on buttons. If a button fails, change its text from white to dark. If that fails too, use a darker shade of the main colour. Never change the logo itself.
7. **Look at the shape too.** A round logo suits soft corners. A sharp one suits sharp corners. Letters in the logo are a clue for the font.
8. **Show the theme in the plan:** each colour, its code and its job.

**If the logo is only black, white or grey,** say so. Use near black for the main button, or add one colour from the product's world, and say which you chose.

**Right:** a yellow logo gives a yellow button with near-black text, and greys with a hint of yellow.

**Wrong:** white text on a yellow button, a blue button because it's "safe", or every logo colour spread over the page.

**Check:** put the logo next to the main button. They look like they belong to the same company.

#### Don't use the look every AI tool uses

**When you choose the look yourself, don't take the first one you think of.** AI tools give almost every project the same few looks:

- a cream background, dark green or brown text, a soft serif and one pink, red or orange button
- a purple to blue gradient on white or black
- a black page with one neon colour
- a dark ink blue with an off-white page, and Inter or Bricolage Grotesque as the font

Don't use any of these unless the person or their brand asks for it. Start from something you could only find in this product's world, such as its packaging, its tickets, its tools or its streets, and take the colours and the type from there. In the plan, name the real thing each colour came from.

**Check:** put another company's name on the plan. If the look still fits, choose again.

### 3. Write the content

Write the real words before drawing: headlines, supporting text, button labels and what each section says. Don't use lorem ipsum. The content decides the layout, not the other way round.

### 4. Get approval

Show the direction and the content, and ask if the person is happy with them. Change them until the person approves. Then start step 1.

## Step 1. Sizing and spacing

Space shows what belongs together. Things that are close look like one group. Things that are far apart look separate.

### The only sizes to use

4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 120. If a gap looks wrong, move one step up or down. Never use a number that isn't in the list.

### How much space goes where

| Space | Desktop | Phone |
|---|---|---|
| Icon to its word | 8px | 8px |
| Card title to the text under it | 8px | 8px |
| One button to the next | 12px | 12px |
| Section heading to the text under it | 16px | 12px |
| Hero heading to the text under it | 20px | 16px |
| One card to the next | 24px | 16px |
| Inside a card, all sides | 24px | 20px |
| One menu word to the next | 32px | none |
| Text to the button under it | 40px | 24px |
| Inside a very large card, all sides | 48px | 24px |
| Section heading and text to the cards or picture under them | 64px | 32px |
| Hero words to the picture beside or under them | 64px | 40px |
| Top bar to the hero | 64px | 32px |
| Above and below every other section | 120px | 64px |
| Below the hero | 120px | 64px |
| Edge of the screen to the content | at least 64px | 20px |

App screens that people use all day are tighter: 16px inside cards, 16px between cards, and 32px between groups.

### Three rules

1. **Closer means related.** The gap after a group is at least 1.5 times the biggest gap inside it. A heading always sits closer to its own text than to what comes before it.
2. **The same job gets the same space.** If one card has 24px inside, every card like it has 24px.
3. **Everything starts on the same line.** The logo, headings, text and cards of a page share one left edge.

**Right:** hero heading, 20px, text, 40px, button. Then 120px of empty room before the next section.

**Wrong:** 40px between everything. The heading, the text, the button and the next section all look equally related, so nothing is.

**Check:** measure five gaps on the finished screen. Each one is in the list of sizes, and each gap after a group is at least 1.5 times the biggest gap inside it. Then look at the screen with half-closed eyes: you can still count the groups.

## Step 2. Text

### Sizes and weight

| Use | Size | Weight | Letter spacing | Line height |
|---|---|---|---|---|
| Hero | 54 to 90px desktop, 38 to 44px phone | project choice | -0.03 to -0.05em | 1.0 to 1.1 |
| Section heading | 36 to 48px | project choice | -0.03em | 1.08 to 1.15 |
| Card title | 18 to 24px | project choice | -0.02em | 1.25 |
| Body | 16 to 18px | 400 | 0 | 1.5 |
| App text | 13 to 14px | 400 or 500 | 0 | 1.45 |
| Smallest | 12px | 500 | 0 | 1.4 |

1. Use one headline weight across the project. If a headline needs more power, try making it bigger before making it heavier. Logos and wordmarks keep their own weight.
2. The tight letter spacing in the table suits most sans fonts. Loosen it for serif, very light or very bold headlines if letters touch.
3. Use one or two font families. A second one is only for character, such as a serif headline or mono for code.
4. Numbers that change or line up use tabular figures.

### Width

| Text | Maximum width |
|---|---|
| Hero headline | 1 to 2 lines on desktop, 16 to 23 characters a line; 3 lines on phone |
| Hero supporting text | 460 to 570px, 2 lines |
| Section intro | 370 to 550px, 2 to 3 lines |
| Long reading | 640 to 720px, about 65 characters |
| Card text | 240 to 350px, 2 to 3 lines |
| Form column | 400 to 480px |
| Page content | 1200 to 1280px |
| Dashboard content | about 980px for overviews, full width for tables and boards |

1. Balance headline lines and never leave one word alone on the last line.
2. Centre text only when it is 3 lines or fewer. Anything longer is left-aligned.

## Step 3. Colour

1. Give every colour one job: background, text, lines, action. One colour is for action, and nothing else uses it.
2. Tint the dark text and the light background slightly towards the brand colour, unless the brand uses pure black or white.
3. Keep every neutral on the same side, all cool or all warm.
4. Dark mode builds depth with lighter surfaces, not shadows. The page is darkest, cards are lighter, and hover is lighter again.
5. If coloured cards suit the project, use at most 4 colours, taken from its own palette.
6. Status colours always come with a word or icon.
7. Body text contrast is at least 4.5:1.

### Blends

Only if a blend suits the project.

1. Use 2 or 3 neighbouring colours, such as indigo to violet to pink. Opposite colours turn muddy in the middle.
2. Mix gradients in OKLCH so the middle stays rich.
3. A blend covers one large area or one corner. It is never on every card.
4. Let it fade into the background colour and add light grain to stop banding.
5. Text sits on the calm part of the blend.
6. No gradient text.

## Step 4. Small parts

Buttons, inputs, cards and icons.

1. Use the corner family chosen for the project: sharp (4 to 6px), soft (10 to 18px) or round (pill buttons).
2. Inner corner = outer corner minus the padding between them.
3. Use the depth chosen for the project. Whatever it is, things that float, such as menus and modals, must stand out clearly.
4. Buttons are 40 to 48px tall on marketing pages and 32 to 36px in apps. Touch targets are at least 44px on phones.
5. No card inside a card inside a card.

### Icons

1. Use one icon set per project, with one line thickness. Never mix sets.

## Step 5. Sections

Header, hero, features, pricing, questions and footer.

1. Give the most important card more space. Use equal cards only when the items matter equally.
2. Don't repeat the same section shape twice in a row.
3. Cards show a real piece of the product, not an icon with a paragraph.
4. Hairline 1px dividers can structure a page instead of boxes.

## Step 6. Pages

1. One primary button per view.

## Step 7. App screens

Dashboards, forms and tables.

### Which container to use

Ask in this order and stop at the first yes.

| Question | Use | Size |
|---|---|---|
| Can it be edited right where it is? | **Inline edit** | none |
| Is it 1 to 6 quick choices tied to one button? | **Popover or menu** | 200 to 320px |
| Is it destructive or impossible to undo? | **Alert dialog**, naming the thing affected | 400 to 440px |
| Is it one short task that needs full focus, with 5 fields or fewer? | **Modal** | 440 to 560px |
| Does the person need to see the page behind it, like record details or filters? | **Side sheet** | 400 to 560px |
| Is it long, multi-step, or worth sharing by link? | **Full page** | page width |

On a phone:
- Menus, short modals and side sheets become a **bottom drawer**.
- Long forms become a **full page**.
- Alert dialogs stay centred.

Also:
1. Never open a modal on top of a modal.
2. Never open a modal the person didn't ask for.
3. Closing with unsaved changes asks first.
4. Toasts only confirm things that already happened, with Undo where possible. Errors the person must fix appear next to the field, never only in a toast.
5. A tooltip never holds anything essential, because phones have no hover.

## Step 8. Phone and other states

1. Check at 375, 768, 1024 and 1440px. Text columns never fall below 200px: stack them instead.
2. Every screen also needs: empty, loading, error, long-text and no-permission states, designed with the same care as the main one.

## Step 9. Motion

1. The headline and main button are visible straight away. Animate around them.
2. Hover and press: 150ms. Menus: 200ms. Modals, sheets and drawers: 250 to 350ms.
3. Ease out on entry, for example `cubic-bezier(0.2, 0.8, 0.2, 1)`. Exits are faster than entries.
4. Actions repeated all day get little or no animation.
5. Smooth scroll and 3D are for marketing pages only. Never take over the scroll.
6. Respect reduced-motion settings.

## Step 10. 3D and the one loud thing

1. **Quiet interface, one loud thing.** Everything stays calm except one memorable element. Calm means nothing else competes for attention. It does not mean grey or white.
   Bachs has the ribbon and coins, Cencori the 3D slabs and dot-matrix art, Brimble the hand-drawn bee, Quality the glow and thin serif, Calendly the big gradient.
2. If you remove the logo and can't tell whose site it is, it isn't finished.
3. The loud thing appears big once, then returns small elsewhere, like Brimble's bee flying into a later card.
4. Never ship a page of only text, boxes and buttons.
5. The loud thing doesn't have to be a mascot, and the logo is not it by default. A logo stays a logo: don't blow it up or turn it into a character unless you are asked to. Look for the idea in what the product does: a 3D object, a texture, a gradient, a type choice, a movement or an illustration.
