# Taste

This file guides any AI agent or person in designing UI that fits the product it is for. It covers design, not code.

**Talk first, design later.** Your first reply is a message to the person, not a design. Don't draw, create or change anything on the canvas until they approve the direction and the content.

## How to use this file

1. **Check your tools first.** Before designing, find out what you can use in your current environment:
   - **Design canvas:** somewhere to draw screens, such as [pen.dev](https://pen.dev), Figma or a canvas built into your app.
   - **Screenshots:** a way to look at your own work.
   - **Browser:** a way to study real sites and measure them.
   - **Images:** a way to generate or find pictures.
   - **Project files:** existing designs, logos, fonts, colours and icons.
2. Tell the person which tools you will use and what is missing. If there is no design canvas, ask how they want to see the design. Never claim to have checked something you had no tool to check.
3. Get the brief and agree the direction, as described in "Before you design". Do this in the chat.
4. Once the person approves, design on the canvas you have. Work through the steps in order, 1 to 10.

**Optional:** this guide works on its own. To have your AI agents remember your personal taste across projects as well, try [Samebook](https://github.com/grtsnx/samebook).

## Before you design

### 1. Collect the brief

Ask for anything that explains the product: one sentence, a document, a link, a screenshot, an existing design or a voice note. A rough idea is enough to start. Read all of it before going on.

Then reply in the chat with your answers to these questions about this product:

- What does it do?
- Who is it for?
- What is the one action that matters most?
- Why would someone pick it over the others?
- What must be included, such as pages, features, languages or legal text?
- What already exists, such as a logo, colours, fonts or a live site?
- What does the person like and dislike?

The answers are different for every product, so the design should be too. A bank, a game and a flower shop should not come out looking alike. Never carry the look, the words or the loud thing over from another project unless you are asked to.

- If something important is missing, ask, then stop and wait for the answer. Ask only what would change the design, one question at a time.
- If the brief contradicts itself, point it out and ask which is right.
- Never invent facts such as prices, customer numbers, reviews or partner logos. Mark anything unknown as a placeholder.

### 2. Propose the direction

Keep it to one short page:

1. **The idea in one sentence:** what someone should understand and feel in the first five seconds.
2. **The look:** the mood, the type and the colours, each with a reason from the brief.
3. **The one loud thing:** the memorable element, taken from what the product does. See step 10.
4. **The pages or screens:** what is needed, and the job of each one.

#### Choose the style for this project

The steps below keep the quality the same everywhere: spacing, readable text, contrast, phone sizes. The style is different every time. Choose each of these from the brief, give the reason, then use the same choice across the whole project.

| Choose | How to decide |
|---|---|
| Fonts | Match the product's voice. A serif can feel warm or established, a rounded sans friendly, a mono technical |
| Headline weight | Light feels elegant, medium feels calm, bold feels loud. Test it at full size next to the loud thing |
| Colours | Start from the logo or brand colours. If there are none, take them from the product's world |
| Amount of colour | Banking and work tools usually need less. Children's products, food and events can take more |
| Corners | Sharp feels precise, soft feels friendly, round feels playful |
| Icons | One set whose line thickness and corners match the font |
| Depth | Borders, shadows or flat colour. Pick one as the main way to separate things |

If the project already has a brand, follow it.

### 3. Write the content

Write the real words before drawing: headlines, supporting text, button labels and what each section says. Don't use lorem ipsum. The content decides the layout, not the other way round.

### 4. Get approval

Show the direction and the content, and change them until the person approves. Then start step 1.

## Step 1. Sizing and spacing

1. Spacing steps: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128. Nothing in between.
2. Sections get 96 to 128px above and below on desktop, 56 to 72px on phone.
3. The gap inside a group is always smaller than the gap between groups.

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
