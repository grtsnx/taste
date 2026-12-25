# Taste

This file guides any AI agent or person in designing UI that fits the product it is for. It covers design, not code.

**Talk first, design later.** Your first reply is a message to the person, not a design. Don't draw, create or change anything on the canvas until they approve the direction and the content.

## How to use this file

1. **Look at every tool you have first.** Do this before anything else, in every app. Go through the whole list: the app's own tools, connected tools, skills, and tools that only show a name until you load them. Never say you can't do something until you have looked. Find out which of these you have:
   - **Design canvas:** somewhere to draw screens, such as [pen.dev](https://pen.dev), Figma or a canvas built into your app.
   - **Screenshots:** a way to look at your own work.
   - **Browser:** a way to study real sites and measure them.
   - **Images:** a way to find real photos, such as Unsplash, and a way to make pictures.
   - **Project files:** existing designs, logos, fonts, colours and icons.
   - **Question form:** a way to ask questions with answers to pick from, such as `AskUserQuestion`.
   - **Skills:** instructions other people wrote for one kind of job, such as design research, fonts or colour. See "Use the skills you have" below.
   - **Anything else** that could help with this job.
2. **Use the right tool first.** For every job, use the tool made for it if you have one that works. If you don't, or it fails, do the job the basic way in the table below.
3. Tell the person only if something you need is missing. If there is no design canvas, ask how they want to see the design. Never claim to have checked something you had no tool to check.
4. Get the brief, find inspiration and agree the direction, as described in "Before you design".
5. Once the person approves, choose the big idea and draw the full first page. See "Choose the big idea from the brief". Then work through the steps in order, 1 to 10. Last, do "Before you show it" at the end of this file.

| Job | Use this first | If you can't |
|---|---|---|
| Ask questions | The app's question form | Ask in the chat |
| Draw a screen | The design canvas | Ask how they want to see the design |
| Check your own work | Screenshots | Say what you couldn't check |
| Study a real site | The browser | Ask the person for a link or a picture of it |
| Get a photo | The project's own files, then a real photo from Unsplash. See "Choose the pictures" | Leave a marked space that says what goes there |
| Get abstract art | Your canvas's shapes and colour blends, or the image tool | Leave a marked space that says what goes there |

### Use the skills you have

Do this once, before you ask the first questions:

1. **Look for skills in two places:** your app's own list, and Samebook if it is connected. In Samebook, call `samebook_recall` with pages `["agent-skills"]` and the topic `design`. It lists skills from every AI tool on the computer, even ones your app doesn't show.
2. **Choose the ones that fit,** up to 3. Look for skills about finding inspiration, design, fonts, colour or pictures. Leave out skills for a product this project doesn't use.
3. **Open and read each one's file** before the step it helps with. Seeing a skill's name is not using it.
4. **If a skill and this guide disagree, follow this guide.** The person's own words win over both. A skill never lets you skip the questions or draw before the person approves.
5. If a skill needs an account or a paid tool you don't have, use the parts that work without it.
6. In the plan, say in one line which skills you used and what for.

**Right:** "I used the design research skill to find the 4 sites."

**Wrong:** saying there are no skills after looking only in your app's own list.

**Check:** you looked in both places, and you read the file of every skill you named.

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

**Right.** These come from both forms. The last one waits for the second form:

| Title | Answers |
|---|---|
| Did I get this right? | Yes: same-day flowers in Leeds for people who forgot a birthday · No, I'll type it in the chat box |
| Do you have a logo? | Yes, I'll share it · No, make one for me · Other, I'll type it in the chat box |
| Do you close at 2pm or 4pm? | We close at 2pm · We close at 4pm · Other, I'll type it in the chat box |

**If you have no question form, or it fails,** ask in the chat:

> **1. Do you have a logo?**
>
> - A: Yes, I'll share it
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

### When the person tells you something is wrong

People often say how it feels, not what to change. Find the real cause before you change anything:

| They say | Look at this first |
|---|---|
| "It feels slow" | Movements that are too long, or that start slowly. See step 9 |
| "It jumps" | Space that wasn't kept, or a movement that starts again from the beginning |
| "The numbers shake" | Figures of different widths |
| "It looks squashed" or "It's too busy" | Gaps, and things that can be taken out |
| "It looks like a template" | The loud thing, and sections with the same shape |
| "It feels dead" | Buttons that don't react when pressed |
| "The corners look off" | The inner corner, which should be smaller than the outer one |
| "I can't press it" | A touch area under 44px, or something lying on top |

Then make sure you don't need to be told twice:

1. **Fix it everywhere, not only where they pointed.** If one card's shadow is wrong, look at every card.
2. **Turn it into a rule with a reason.** "Cards use a soft shadow and no line, because a line makes them look flat." If they didn't say why, ask. Never make up the reason.
3. **Not too small, not too big.** "This card has a shadow" helps once. "Never use lines" breaks tables and boxes people type in. "Cards and menus use a shadow" is right.
4. **Save it** where the next agent will read it: in Samebook if it is connected, or in the project's notes.

**Right:** "You said the menu feels slow. It took 400ms, so I made every menu 200ms."

**Wrong:** "I made it smoother."

**Check:** read only the rule you saved. An agent who wasn't here could get it right the first time.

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

### 2. Find inspiration

Do this as soon as the person has answered your questions, and before you plan the look. Don't ask if you may look, and don't stop to say you're about to. Look, then show the whole plan in one go.

Good spacing makes a page neat. Looking at great work first is what makes it feel modern and worth paying for.

1. **Find 4 real sites or apps:**
   - 2 that do the same job as this product. They show what people expect to find.
   - 2 from a different kind of business that are beautifully made. They stop your design from looking like everyone else in its field.
   - If the person named a site they like, it is one of the 4.
2. **Find them online, not in your memory.** The sites you think of first are the ones you give every project. That is why AI tools keep choosing Apple, Stripe, Linear, Nothing and Teenage Engineering. Don't use those unless the person names them.
   - If you have a skill or a connected tool made for design research, start with that.
   - Then open a free gallery: [One Page Love](https://onepagelove.com), [Siteinspire](https://www.siteinspire.com), [Httpster](https://httpster.net), [Minimal Gallery](https://minimal.gallery), [Refero Styles](https://styles.refero.design), or [SaaS Landing Page](https://saaslandingpage.com) for software. Both sites from a different kind of business come from a gallery.
   - Search online for the 2 that do the same job.
   - If a site blocks you, go to the next one. Never try to get around a block.
3. **Open all 4 and look at a picture of each,** at desktop size and at phone size. Scroll past the first screen. Reading the words of a page is not looking at it. A blank page, a loading page, a block message or a page hidden behind a cookie box doesn't count. Wait and look again, or choose another site.
4. **Take one idea from each.** Say exactly what you saw and where you will use it. Look at how the first screen is arranged, how big the headline is next to the text, how pictures are cut and placed, how much colour there is, and what you still remember a minute later.
5. **Mix them.** Take no more than one idea from any one site. Never copy a site's words, pictures, logo, exact colours or whole layout.

The person's own logo, colours and font always win over an idea from another site.

Put what you found in the plan, so the person sees it before you draw. Show the pictures if your app can. If it can't, give the links.

| Site | Where I found it | Sizes I looked at | What I saw | Where I'll use it |
|---|---|---|---|---|
| (name and link) | (gallery or search) | Desktop and phone | The headline sits on top of one huge photo that fills the screen | The home page, with a photo of our own product |

If you only saw one size, or only the first screen, that site doesn't count yet. Go back and look at the rest, or choose another site.

**If you have no design canvas,** still find inspiration and show the whole plan. You only need the canvas once the person says yes. Mention it in one line at the end of the plan.

**If you have no way to look at sites,** say so, and ask the person for a link or a picture of something they like. Never describe a site you didn't open.

**Right:** "The product photo runs off the right edge of the screen, so it feels huge. I'll do that with the bouquet on the home page."

**Wrong:** "Inspired by Apple: clean, modern and premium." It names no real thing, so nobody can draw it.

**Check:** the plan has 4 links you opened, and one exact idea from each. You can say which gallery or search each one came from. Someone who reads an idea could draw it without seeing the site.

#### Study the hard part

Most products have one part that is hard to get right, such as search, booking a time or paying. Before you draw that part, open 4 products that do it well. One of them comes from a different kind of business. These can be the same sites as above.

Look for the same things in each one, so you can compare them:

- what shows before the person does anything
- what shows while it loads, when nothing is found and when it goes wrong
- what the keyboard does, and what a finger does
- what moves, and what stays still
- the exact words on the buttons
- what they left out

| What you find | What to do |
|---|---|
| All of them do it | Do it too. People already know it |
| Half of them do it | Find out why they differ, and follow the ones whose customers are most like yours |
| Only one does it | It is either their best idea or a mistake. Work out which before you use it |

For each fact, write where you got it: you used it yourself, its help page says so, or you only heard about it. Never build on the last kind. End with one clear choice, not a list for the person to pick from.

If something is behind a sign-in, don't make an account. Say you couldn't look.

**Right:** "All 4 show recent searches before you type, so ours does too."

**Wrong:** "Popular apps have fast search", without opening one.

**Check:** for each choice in the hard part, you can name the product you saw it in.

### 3. Propose the direction

Keep this part to one short page. The words come after it, in "Write the content".

1. **The idea in one sentence:** what someone should understand and feel in the first five seconds.
2. **What inspired it:** the 4 sites and the one idea you took from each.
3. **The look:** the mood, the type and the colours, each with a reason from the brief.
4. **The one loud thing:** the memorable element, taken from what the product does. See step 10.
5. **The pages, in phases:** list every page the brief needs and the job of each one, then put them in order. Phase 1 is the path to the main action, from the first page to "done". Next come the pages people use after that, such as their account. Pages for the team, such as admin, come last.
6. **The skills you used:** one line that says which ones and what for. If you used none, say so.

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

#### Choose the pictures

**Use real photos first.** Use abstract art for things a camera can't show. Don't use AI to make a picture of something a camera could photograph.

Your app's own notes may say to make every picture with AI first, and to use stock photos only if that fails. For this guide, do the opposite.

| What the picture shows | Use |
|---|---|
| People, places, food, objects, daily life | A real photo |
| An idea with nothing to photograph, such as money moving, safety, speed or AI | Abstract art: a flowing ribbon, a soft colour blend, folded shapes, or one 3D object |
| The product's own screens | The real screen, drawn on the canvas. Never a photo of someone else's app |

**Every picture must belong to the page it is on.** Before you add one, answer these four questions. If any answer is no, choose another picture:

1. **Does it show what the words beside it say?** Cover the words. Someone who sees only the picture can guess what the section is about.
2. **Do its colours suit the theme?** At least one main colour in the picture is in the theme or close to it, and nothing in it is louder than the main button.
3. **Does it fit its place?** The main thing in the picture is still whole after it is cut to the frame, and there is a calm area where any words go.
4. **Does it feel like the same product?** A calm bank has calm photos. A children's party shop has bright, busy ones.

Its frame follows the design too: the same corners as the cards, and edges that line up with the text or cards around it.

**Where to get a real photo, in this order:**

1. The person's own photos.
2. [Unsplash](https://unsplash.com). Search the site and compare at least 5 photos before you choose. An app's stock photo tool often gives you one photo without a choice, so use it only if you can't open the site. Take only the free photos, not the ones marked Unsplash+.
3. If you can't reach Unsplash, use another free library, such as [Pexels](https://www.pexels.com).
4. If nothing fits, leave a marked space that says what goes there. Use an AI picture only if the person says yes.

**How to choose a photo:**

1. Search with 1 to 3 simple words for things you can see: "mother daughter hug", not "love across borders".
2. Open the photo and look at it. A search often brings back something close but wrong. If it doesn't show what the words beside it say, change the search. Try 3 different searches, then leave a marked space.
3. Choose people and places that match who the product is for. A shop for families in Lagos shows families who could live in Lagos.
4. Look at the photo inside its frame. Faces are whole, and no words cover a face. Everyone looks respected, and children are fully dressed.
5. Put all the photos of a page side by side. They have similar light and colour, as if one person took them. Change any that stand out.
6. Use each photo once in the whole project.
7. Never use a stock photo as a real customer, a team member or a product that is for sale. Mark it as a placeholder until the person sends the real one.
8. Give the person a list of the links, so they can find each photo again.

**How to make abstract art:**

1. Start from what the product does. Sound can be a wave, and saving a little each day can be layers that build up.
2. Take the colours from the project's own theme.
3. Use one kind of abstract art in the whole project. Show it big once, then small in other places.
4. Look at it alone, without the words. If you can't tell what it is meant to be, make it simpler or take it out.
5. Keep it away from the words, or behind them only where it is calm and the text is still easy to read.

In the plan, say which parts get photos, which get abstract art, and why.

**Right:** a school fees app has real photos of parents and children, and a strip of exercise-book paper in the logo's blue that shows the money's trip.

**Wrong:** an AI picture of a smiling family, a glowing robot for "smart", a nice photo of mountains on a page about school fees, or purple blobs that have nothing to do with the product.

**Check:** point at each picture. You can say where the photo came from, or what the abstract art stands for. If you can't, change it.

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

### 4. Write the content

Write the real words before drawing: headlines, supporting text, button labels and what each section says. Don't use lorem ipsum. The content decides the layout, not the other way round.

In the plan, show the words of the first page in full. For every other page, show its heading, its main button and one line about what is on it. Write the rest before you draw that page.

#### Write words that pull people in

1. **Start with what the person feels, then answer it.** Say the worry or the wish in a few words, then what changes. "They're far away" is the feeling. "Your gift won't be" is the answer.
2. **Keep headings short.** The hero heading has 4 to 10 words. Every other heading has 2 to 6.
3. **Talk to one person.** Use "you" and "your". Talk about their life, not about the company.
4. **Use words people say out loud.** Leave out "seamless", "unlock", "elevate", "effortless", "revolutionary", "next-level" and "solutions".
5. **Let the heading pull and the text under it explain.** The text says exactly what the product does, in 1 or 2 short sentences, so nobody has to guess.
6. **Make each heading lead to the next.** Read only the headings, from top to bottom. They tell one small story: what it is, how it works, why to trust it, what to do now.
7. **A button says what happens next:** "Find a gift", not "Submit" or "Learn more".
8. **Write 5 hero headings and use the best one.** The first one you think of is usually the one everybody uses.
9. **Only say what is true.** No made-up numbers, no fake hurry, no promise the product can't keep.

#### No punctuation in headings

This covers the hero heading, section headings, card titles and the headings of pop-ups and empty pages.

- Leave out full stops, commas, question marks, exclamation marks, colons and dashes.
- Keep the apostrophe inside a word, such as "won't". Without it, the word is spelled wrong. Keep marks that are part of a name, a price or a number, such as "24.99".
- If a heading has two parts, put each part on its own line. On a phone too.
- If a heading is hard to understand without its marks, write it again with fewer words.
- Normal text, buttons, form labels and the questions in a list of questions keep their normal marks.

| Wrong | Right |
|---|---|
| They're far away. Your gift won't be. | They're far away (new line) Your gift won't be |
| Who is it for? | Who is it for |
| Fast, safe, simple! | There before the candles go out |

**Right:** "They're far away", then "Your gift won't be" on the next line. Under it: "Pick a gift, and we'll take it to someone you love in another country."

**Wrong:** "Seamless global gifting solutions." It could be any company, nobody talks like that, and it ends with a full stop.

**Check:** read the heading out loud to someone who has never heard of the product. They want to know more, and the next line tells them what it is. Then put another company's name on it. If it still fits, write it again. Last, look at every heading: the only mark left is an apostrophe inside a word, or one that belongs to a name, a price or a number.

### 5. Get approval

Show the direction and the content, and ask if the person is happy with them. Change them until the person approves. Then choose the big idea.

### 6. Choose the big idea from the brief

The first idea is usually the one every site has. So think of 3, then choose the one that fits the brief. Never ask "Which one do you like best?" The brief decides, not a vote.

Do this once, for the first page of a new project. Skip it if the person already gave you a design to follow, or only wants a small change.

1. **Think of 3 different ideas for the first screen.** Each uses the one loud thing from step 10, and a different idea from the 4 sites you opened. Change at least two of these every time: where the words sit, what the biggest thing is, and how the picture or object is used.
2. **Make one of them brave.** It is the one you would normally be too careful to draw. It still follows every step in this guide.
3. **Choose the one that shows what the product does, before anyone reads a word.** Go back to the brief: what it is about, who it is for and how they should feel. If two ideas are both true to the brief, they can be two moments of the same page.
4. **This adds to the rest of this guide.** It never replaces the inspiration, the person's own likes or steps 1 to 10.
5. **Give it real depth.** The loud thing looks like you could pick it up: real material, light from one side and a soft shadow, or a great photo with a clear front and back. Cut-out photos lined up on a flat colour are not enough. If the person likes 3D, use a real 3D object.
6. **Draw the full page,** from the top bar to the bottom, at 1440px and 390px. A first screen alone is not a design. Every section comes from something in the brief.
7. **Make people want to keep going.** Give the page one story that each section moves forward, at least 2 things the person can change and see the result at once, and an ending that finishes what the first screen started. Never use fake countdowns, fake numbers or tricks.
8. **Show the full page and say in one line why the idea fits the brief.** Then ask what to change, not which one they like.

Then draw the rest of phase 1, starting with step 1.

**Right:** for a flower shop that delivers the same day: a closed bud fills the first screen and opens as you scroll. You type a name and pick a ribbon, and both show on the bouquet at once. The page ends with the finished bouquet at a front door.

**Wrong:** three first screens and the question "Which one do you like best?" Also wrong: one great first screen, followed by plain rows of cards.

**Check:** name the line in the brief that each section comes from. Then cover the words on the first screen: the picture alone still says what the product does. Last, point to the 2 things a person can change, and look at the whole page at both sizes.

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

On a tablet, use a size from the list between the two numbers. The same goes for the hero heading.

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
| Section heading | 36 to 48px desktop, 28 to 32px phone | project choice | -0.03em | 1.08 to 1.15 |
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

### Small things that make text look right

1. **Words in ALL CAPITALS get more room between the letters:** 0.04 to 0.08em. Use them only for labels of 1 to 3 words.
2. **In an app, make a word stand out with weight, not italics.** Same size, weight 500 or 600.
3. **Underline links inside a paragraph, and nothing else.** An underline means "press me".
4. **On a phone, the text in a box people type in is at least 16px.** With smaller text, an iPhone zooms in and the page slides about.
5. **Leave room for marks above and below letters,** as in Ọláṣubọ̀mí or Đặng Thị Ngọc Hân. Never cut off the top or the bottom of a line.
6. **Let boxes grow with their words.** Some people make all their text twice as big. A box with a fixed height cuts it off.

**Right:** a small label that says NEW ARRIVALS at 12px, with 0.06em between the letters.

**Wrong:** a blue underlined heading that does nothing when you press it.

**Check:** make the text twice as big. Nothing is cut off and nothing overlaps.

## Step 3. Colour

1. Give every colour one job: background, text, lines, action. One colour is for action, and nothing else uses it.
2. Tint the dark text and the light background slightly towards the brand colour, unless the brand uses pure black or white.
3. Keep every neutral on the same side, all cool or all warm.
4. Dark mode builds depth with lighter surfaces, not shadows. The page is darkest, cards are lighter, and hover is lighter again.
5. If coloured cards suit the project, use at most 4 colours, taken from its own palette.
6. Status colours always come with a word or icon.
7. Body text contrast is at least 4.5:1.
8. Icons that mean something are at least 3:1. If a box people type in only has a light line around it, give it a label above and its own pale background, so it can still be seen.

### Blends

Only if a blend suits the project.

1. Use 2 or 3 neighbouring colours, such as indigo to violet to pink. Opposite colours turn muddy in the middle.
2. Mix gradients in OKLCH so the middle stays rich.
3. A blend covers one large area or one corner. It is never on every card.
4. Let it fade into the background colour and add light grain to stop banding.
5. Text sits on the calm part of the blend.
6. No gradient text.

### See-through surfaces

Only if frosted glass suits the project.

1. Use it only for things that float over the page, such as the top bar, a menu or a drawer. Normal cards stay solid.
2. Make it 60 to 80% solid, with a blur of about 20px behind it.
3. Never put one see-through surface on top of another.
4. Text on it is one weight heavier than normal, and never pale grey.
5. A big surface has a deeper shadow than a small one.
6. Where the page slides under the top bar, use a short soft fade instead of a hard line.
7. Make a solid version for people who turned off see-through effects.

**Right:** a top bar that shows a soft blur of the photo sliding under it, with dark, medium-weight words.

**Wrong:** a glass card on a glass panel over a busy photo.

**Check:** put the brightest and the darkest part of the page behind it. The words are easy to read both times.

## Step 4. Small parts

Buttons, inputs, cards and icons.

1. Use the corner family chosen for the project: sharp (4 to 6px), soft (10 to 18px) or round (pill buttons, with 20 to 28px on cards and pop-ups).
2. Inner corner = outer corner minus the padding between them. If that gives less than 4px, use 4px.
3. Use the depth chosen for the project. Whatever it is, things that float, such as menus and modals, must stand out clearly.
4. Buttons are 40 to 48px tall on marketing pages and 32 to 36px in apps. Touch targets are at least 44px on phones.
5. No card inside a card inside a card.

### Every way a button can look

Draw all six. People notice when a button doesn't answer them.

| When | How it looks |
|---|---|
| Waiting | The normal button |
| A mouse is over it | A slightly darker or lighter colour. Only for a mouse, never on touch |
| Pressed | 97% of its size and a little darker, the moment the finger lands |
| Reached with the keyboard | A 2px ring in the main colour, with a 2px gap around the button |
| Busy | The same size, with words that say what is happening: "Sending" |
| Can't be used yet | Paler, with a few words beside it that say why |

1. **It looks like you can press it.** Buttons look like buttons. Things you can't press never look like buttons.
2. **A small icon can have a big touch area.** A 20px icon still gets 44px to press, and two touch areas never overlap.
3. **Never take away the keyboard ring.** Some people can't use a mouse, and it shows them where they are.

**Right:** "Pay ₦12,500" turns into "Paying" and stays the same width.

**Wrong:** the button goes grey, nothing says why, and people press it again and again.

**Check:** put the six side by side. You can tell them apart, and none of them changes size except the pressed one.

### Icons

1. Use one icon set per project, with one line thickness. Never mix sets.
2. Centre an icon by eye, not only by numbers. A play triangle in a circle needs to move a little to the right to look centred.

## Step 5. Sections

Header, hero, features, pricing, questions and footer.

1. Give the most important card more space. Use equal cards only when the items matter equally.
2. Don't repeat the same section shape twice in a row.
3. Cards show a real piece of the product, not an icon with a paragraph.
4. Hairline 1px dividers can structure a page instead of boxes.

### Balance the layout

1. **Each section has one main thing.** A row of equal cards counts as one thing. It takes up more room than anything else there, about 60% of the width next to 40%.
2. **Balance big with empty.** Put a large picture on one side, and a few words with room around them on the other. Don't fill the empty side.
3. **Change the shape as the page goes down.** For example: words beside a picture, then a row of cards, then one wide picture. Swap sides the next time words sit beside a picture.
4. **Things in one row line up.** Cards in a row have the same height, and their titles start on the same line.
5. **Make people want to keep going.** On the first screen, let the top of the next section show. Give each section one thing worth stopping for, such as a great photo, a real piece of the product or a small movement. Never use tricks, such as fake countdowns, fake "3 people are looking", or hiding the way out.

**Right:** a photo on 60% of the width, with a heading, two lines and a button beside it. The next section is three equal cards.

**Wrong:** five sections in a row that all have a centred heading over three cards.

**Check:** make the page very small, so you can't read it. You can still point to the main thing in each section, and no two sections next to each other have the same shape.

### Carousels

A carousel is a row of cards that moves sideways.

| What you have | Use |
|---|---|
| 5 or more things of the same kind to look through, such as gifts, stories or photos | A carousel |
| 3 or 4 cards that fit side by side on desktop | A normal row on desktop. On a phone, stack them, or use a carousel if stacking makes a very long page |
| Something everyone must see, such as the main message, prices or the main button | Never a carousel. Many people never see the second card |
| Things people need to compare, such as plans | A table or cards side by side |
| Steps that go in order | A list, so all the steps show at once |
| Partner logos | A still row, or a slow strip that takes 30 seconds or more to go round |

1. Never put a carousel in the hero.
2. It moves only when the person moves it. The slow logo strip is the one thing that may move by itself, and it needs a way to pause.
3. Show 40 to 80px of the next card at the edge, so people can see there is more.
4. Each card stops neatly in place, lined up with the left edge of the page.
5. On desktop, add back and next buttons. On a phone, people swipe, and any buttons are at least 44px.
6. Use at most 2 carousels on a page, and never one straight after another.
7. If there are more than 8 cards, show the first 8 and a "See all" link to a full page.

**Right:** 8 gifts in a row, with part of the fifth one showing at the edge, back and next buttons, and "See all gifts".

**Wrong:** a hero with 4 big slides that change every 3 seconds.

**Check:** cover every card except the first. The person can still understand the page and do the main action.

### Videos

Use a video only when movement explains something a picture can't.

| What you want to show | Use |
|---|---|
| How the product works, step by step | A video of 30 to 90 seconds that the person starts |
| One small action, such as dragging a card | A silent loop of 3 to 8 seconds |
| A place, a mood, or how something is made | One silent loop of 5 to 15 seconds, once in the whole site |
| A real customer telling their story | A video that the person starts, with a photo of them first |
| Anything a photo shows just as well | A photo |

1. A video never plays with sound by itself.
2. Every video has a still picture that shows first. The page must look finished with only that picture, because some phones don't play videos by themselves.
3. Anything that moves by itself for more than 5 seconds has a pause button people can see.
4. A video with talking has captions.
5. Don't put words on top of a moving video unless that area stays calm and the text is easy to read the whole time.
6. Play only one video at a time.
7. People who turned on reduced motion see the still picture.
8. Use a real video from the person, or a free one that fits the four questions in "Choose the pictures". If there isn't one, draw the still picture with a play button and say what the video will show. Never pretend a video exists.

In the plan, say where there is a carousel or a video, and why. If there is none, that is fine. Many great pages have neither.

**Right:** a 6-second silent loop of a photo being printed on a mug, next to "Add your own photo".

**Wrong:** a full-screen video of people laughing in an office, behind the headline.

**Check:** replace the video with its still picture. If nothing is lost, use the picture.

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

### People always know where they are

1. **Every screen answers three questions:** where am I, where can I go, and how do I get out.
2. **Name things after what is inside.** "Orders" and "Customers", not "Manage" or "Hub".
3. **Show the common choices first.** Put the rest one press away, behind words that say what is there, such as "Delivery notes".
4. **Put a control next to the thing it changes.** If it needs a sentence to explain it, move it closer first.
5. **The same thing looks the same and sits in the same place on every screen.**

**Right:** a new order asks for a name and an address. "Add a gift note" opens the rest.

**Wrong:** one screen with 22 boxes, and a menu word that says "Tools".

**Check:** open any screen on its own, without coming from another one. A new person can say where they are and how to go back.

### Waiting and messages

1. **Answer at once.** When someone presses a heart, it fills straight away. If saving fails, put it back and say so. Never do this with money: wait until the payment is really done.
2. **Very short waits show nothing.** Under 300ms, a loading sign only flashes. After that, show loading shapes.
3. **Keep the old list on the screen** while a new one loads, a little paler. Don't clear the page each time someone changes a filter.
4. **One job, one message.** "Sending" turns into "Sent" in the same place. It doesn't become a second message.
5. **A small message stays for about 4 seconds.** The clock stops while someone is pointing at it, touching it, or looking at another tab. Show 3 at most. The ones behind sit 14px further back and 5% smaller each, and spread out when someone points at them.
6. **Dates are easy to read.** "Just now", "2 hours ago", "3 days ago". After 7 days, show the real date.

**Right:** "Uploading 3 photos" turns into "3 photos added", with Undo beside it.

**Wrong:** a full-screen spinner after every press.

**Check:** go through one job with a slow connection. At every moment, the screen says what is happening.

### When people make a mistake

1. **Let them undo.** It is kinder than asking "Are you sure?" every time. People stop reading that question.
2. **Ask first only when it can't be undone.** That is what "destructive" means in "Which container to use". The button says what will happen: "Delete 12 photos", not "OK".
3. **To delete something with everything inside it,** such as an account or a whole project, make the button in the alert dialog a hold to delete button. A colour fills the button over 2 seconds. Letting go early empties it at once. Give keyboard users a normal question instead.
4. **Show a mistake when they leave the box,** not while they are still typing and not only at the end.
5. **Say how to fix it.** "Add the part after @", not "Invalid email".
6. **Never throw away what they typed.**

**Right:** a message says "Order removed", with Undo. The order comes back exactly as it was.

**Wrong:** a form that empties itself because one box was wrong.

**Check:** make 3 mistakes on purpose. You can get back from each one without typing anything twice.

## Step 8. Phone and other states

1. Draw every page at 390px and 1440px. If something changes shape in between, also show it at 768px. A page isn't done until its phone size is drawn. Once it is built, check it at 375, 768, 1024 and 1440px. Text columns never fall below 200px, or 300px beside a picture: stack them instead.
2. Every screen also needs: empty, loading, error and no-permission states, designed with the same care as the main one. Then try it with hard, real things. See below.

### How a page changes with the screen

| Part | Desktop, 1024px and up | Tablet, 768 to 1023px | Phone, under 768px |
|---|---|---|---|
| Words beside a picture | Side by side | Side by side, or stacked if the text falls below 300px | Stacked, words first |
| Row of 3 or 4 cards | 3 or 4 in a row | 2 in a row | 1 in a row, or a carousel |
| Carousel | 3 or 4 cards and part of the next | 2 cards and part of the next | 1 card and part of the next |
| Menu | All the words in the top bar | A menu button if the words don't fit | A menu button. The main button stays visible |
| Wide photo | Wide | Wide | Taller, cut again so the main thing stays whole |
| Table | Full table | Full table, or fewer columns | One card for each row |
| Main button | As wide as its words | As wide as its words | Full width |

1. Nothing goes off the side of the screen, except the next card of a carousel or a picture you cut on purpose.
2. On a phone, the heading and the main button show without scrolling.
3. Nothing works only when a mouse is over it. Phones have no mouse.
4. Don't just shrink the desktop page. If a part isn't needed on a phone, take it out.
5. Give the phone its own pictures, made or cut for a tall screen. Nothing important is cut off at the side.
6. Show the real thing people came for by the second screen, such as the gifts in a gift shop. Never make them scroll past several full-screen pictures first.
7. Put the main choice and the main button in the lower half of the first screen, where a thumb reaches. Never show the same button twice on one screen.

**Right:** four cards in a row on desktop, two and two on a tablet, one under another on a phone.

**Wrong:** the desktop page made smaller, with 9px text and four thin cards.

**Check:** put the sizes side by side. Apart from the parts you took out for the phone, they have the same words in the same order, and the same main thing stands out.

### Try it with hard, real things

Designs look good with "Jane Doe" and 12 members. Real people have long names, no photo and 1,284 members. Find out what breaks before they do.

Do this for every list, card, table and form. Copy the finished screen, and put these in the copy. Mix them, so each row has a different problem.

| Put this in | For example | What should happen |
|---|---|---|
| A very long name | Oluwadamilola Adebayo-Richardson | It goes onto a second line. Nothing beside it is pushed away or squashed |
| A very short name | Bo | The row still looks full and lined up |
| A long email or link | oluwadamilola.adebayo@northern-lights-trading.example.com | It breaks onto a second line inside its box |
| No photo | A person who never added one | A circle of the same size with their first letters |
| Something left empty | No job title | The line is gone. No lonely dash is left behind |
| Nothing at all | 0 orders | One line that says why it is empty, and a button to start |
| Just one | 1 order | "1 order", not "1 orders". One card alone doesn't look broken |
| Far too many | 1,284 orders | A comma in the number, and pages or "See more" |
| Big money | ₦12,345,678.90 | The whole number fits. It is never cut |
| Another language | Words about a third longer | Buttons grow with their words |

When words don't fit, choose one of these:

| What it is | What to do |
|---|---|
| Names and titles people need | Let them use 2 lines |
| Descriptions and messages | Cut after 2 lines with "…", and show it all when it is opened |
| File names | Cut the middle, because the end is what tells them apart |
| Prices, dates and numbers | Never cut them. Give them more room |

Use only things that could really happen. A name of 5,000 letters proves nothing.

**Right:** a long name takes two lines, and the photo beside it stays a perfect circle.

**Wrong:** the menu button is pushed off the screen by a long email.

**Check:** put the normal screen beside the hard one, at 1440px and 390px. Everything can still be read and pressed, and nothing goes outside its box.

### Keep the page still while it loads

When a page jumps, people lose their place or press the wrong button. Decide the size of everything before it arrives.

1. **Every picture and video has its space ready,** in its final size, before it loads.
2. **Loading shapes are the same size as the real thing.** If the card is 320px tall, its grey shape is 320px tall.
3. **A message never pushes a button.** Leave room for the error under each box people type in, 20px for one line.
4. **A button keeps its size when its words change,** such as "Save" to "Saving". Make it wide enough for the longest one.
5. **Numbers that change use figures of the same width,** and have room for the longest one. Going from "1 to 20" to "981 to 1,000" must not move the "Next" arrow away from the finger pressing it. A count that loads late, such as "Open 12", has its space kept too.
6. **Nothing new pushes in at the top.** Notices and cookie messages sit over the page, or have a space kept for them.
7. **Selected things don't get bigger or bolder.** Change their colour or background, not their size.

Things may move when the person asks for it, such as opening a question to read its answer.

**Right:** a grey box the size of the photo, then the photo appears inside it.

**Wrong:** the photo loads, and the "Pay" button drops down just as someone presses it.

**Check:** put the loading, finished and error screens on top of each other. Everything they share is in the same place.

### Make it feel right in the hand

A phone page can look right and still feel wrong. These are the things people feel:

1. **Nothing important sits under the camera cut-out at the top or the bar at the bottom.** Colours go all the way to the edge. Words and buttons stay clear of both.
2. **The first screen fits with the browser's own bars showing.** They take up room, so a button at the very bottom can be hidden.
3. **The right keyboard opens.** Numbers for a code, an @ key for an email. The big key says what it does, such as "Search" or "Send".
4. **The keyboard covers about half the screen.** The box they are typing in and its button stay in view above it.
5. **What follows a finger can be swiped.** Say it with a shape, such as a small bar at the top of a drawer. There is always a button that does the same thing.
6. **Swiping sideways never fights with scrolling down.**
7. **A tiny buzz only for big moments,** such as an order going through. It comes together with something they can see, because many phones have it turned off.

**Right:** the "Send" button sits just above the keyboard while someone writes the gift note.

**Wrong:** a menu at the bottom with its words behind the phone's own bar.

**Check:** draw one screen with the keyboard open. Then, once it is built, use it on a real phone with one hand. A small window on a computer can't show you these problems.

## Step 9. Motion

1. The headline and main button are visible straight away. Animate around them.
2. Hover and press: 150ms. Menus: 200ms. Modals, sheets and drawers: 250 to 350ms.
3. Ease out on entry, for example `cubic-bezier(0.2, 0.8, 0.2, 1)`. Exits are faster than entries.
4. Actions repeated all day get little or no animation. See "Small movements".
5. Smooth scroll and 3D are for marketing pages only. Never take over the scroll: the page always moves at the speed of the person's hand.
6. For people who turned on reduced motion, nothing slides, grows or bounces. Soft fades can stay.

### Small movements

A small movement should tell people something: "I heard you", or "this came from here". If you can't say what it tells them, leave it out.

**First, ask how often people will see it:**

| How often | What to do |
|---|---|
| All day long, or with a keyboard, such as a shortcut, or running down a menu | No movement, and colours change at once. Anything slower trails behind the hand |
| Many times a day, such as pointing at a row in a list | Only a colour change, 150ms or less |
| Sometimes, such as a pop-up or a message | The normal movements below |
| Once or rarely, such as a first visit or a finished order | Something special is welcome here |

**Then use these:**

| What | How it moves |
|---|---|
| Button | Shrinks to 97% the moment it is pressed, and comes back when let go |
| Menu | Grows out of the button that opened it, from 95% to full size |
| Pop-up in the middle | Grows from its own centre, from 95% to full size |
| Side sheet or drawer | Slides in from its own edge |
| Many things arriving | One after another, 30 to 80ms apart, all done in 300ms |

1. **Never start from nothing.** Things start at 90% size or more and fade in. Things that grow from a dot feel fake. A background colour that spreads is fine.
2. **Leave the way you came.** What slides in from the right goes out to the right.
3. **People can change their mind halfway.** A menu that is still opening closes at once when they press again.
4. **Never make people wait.** Everything can be pressed as soon as it can be seen.
5. **Move the box or the things inside it, not both.**
6. **Only things people threw can bounce,** such as a card they swiped.
7. **Don't fade in every section as people scroll.** One entrance at the top is enough.

A canvas shows still pictures. Draw how the button looks when pressed, and write each movement beside the screen: what moves, from where, and how long it takes.

**Right:** "The menu grows out of the profile photo, from 95% to 100%, in 200ms."

**Wrong:** "Add smooth, modern animations."

**Check:** point at each movement and say what it tells the person. If you can't, take it out.

### How long and how it slows down

| What moves | How it speeds up and slows down | How long |
|---|---|---|
| Something arriving or leaving | Starts fast, ends slowly | The times at the top of this step |
| Something already on the screen going to a new place | Starts slowly, speeds up, ends slowly: `cubic-bezier(0.77, 0, 0.175, 1)` | 200 to 300ms |
| A colour change | Soft and even | 150ms |
| Something that shows time, such as a progress bar | The same speed all the way | As long as the job takes |

1. **Never start slowly when someone is waiting for an answer.** It feels late, even at the same length.
2. **Leaving takes about 20% less time than arriving.** 250ms in, 200ms out.
3. **Big things and long trips take a little longer.** A menu that fills the whole screen takes 350ms. The same 200ms that suits a small menu makes it look thrown at you.
4. **The small help words next to an icon wait half a second before they show,** so they don't pop up when a mouse only passes by. Once one is open, the next ones open at once with no movement.
5. **All the parts of one thing use the same timing.** If a drawer and the words inside it move at different speeds, it looks like two things.
6. **Calm products move calmly.** A bank is quick and still. A children's game can be livelier. Bouncing is still only for things people threw.

**Check:** slow the movement down to a tenth of its speed and watch it. Nothing jumps, stops hard or passes through something else.

### When many things move together

Moving more things doesn't make it better. Give each part a job first:

| Job | What it does |
|---|---|
| The main thing, only one | Moves first, and moves the furthest: about 12px |
| Its helpers, such as the text and the button | Follow with a smaller move: about 6 to 8px |
| Decoration | Only fades in |
| Everything else | Stays still |

1. **If two things both want to be the main thing, fix the layout.** Movement can't solve that.
2. **Make the gaps a little shorter each time,** such as 60, 50, then 40ms. The same gap every time looks like a machine.
3. **When one item goes, the others close the gap at the same time.** They don't wait for it to finish.
4. **When one view replaces another, never show both at once.** The old words are gone in about 90ms. The new ones start just before that ends, while the box is still changing size. Two sets of words on top of each other can't be read.
5. **Going forward and going back move in opposite directions.** Next comes in from the right, back comes in from the left.
6. **Everything leaves at once.** Never make people watch things go one by one.
7. **Charts, prices and tables don't dance when they load.** A number may roll only when it really changed.
8. **Something that repeats to get attention waits about 2.5 seconds, then moves only every 6 seconds or so.** It stops as soon as the person starts using the page.

The first screen of a marketing page may take its time: 100 to 150ms apart. The headline and the main button are still there from the start.

**Right:** the photo rises 12px, the caption follows with 6px, and the background stays still.

**Wrong:** a drawer slides in, then its eight menu words slide in one after another.

**Check:** count the things that move at once. You can say which one is the main thing. Then imagine seeing it 50 times in one day. If you'd want to skip it, make it smaller or take it out.

### Learn to see the difference

Bad movement still looks smooth. That is why it gets through. Know these pairs, and the reason for each one, so you can judge something that isn't in this guide.

| What | Looks fine, but wrong | Right | Why |
|---|---|---|---|
| A button being pressed | Shrinks to 90% | Shrinks to 97% | You should feel it, not watch it. If you can clearly see it shrink, it is too much |
| A pop-up opening | Grows from a dot | Grows from 95% | Nothing real comes out of nowhere. Even an empty balloon has a shape |
| A menu opening | Grows from its own middle | Grows out of the button that was pressed | It says "you pressed this, and this came from it" |
| A message arriving | Starts slowly, then speeds up | Starts fast, then settles | Both take the same time. The first one feels late |
| A menu that fills the screen | 200ms | 350ms | It is big and travels far. A truck doesn't stop like a bicycle |
| Running down a menu with a mouse | The highlight glides from row to row | The highlight is just there | The glide is always one step behind the hand |
| Taking one item out of a row | It fades out, then the others move | The others move while it fades | Waiting in the middle makes one action feel like two |
| A side drawer with a list in it | The drawer arrives, then the rows arrive one by one | The drawer arrives with everything in it | People came to read the list, not to watch it |
| The first screen of a website | Every part rises the same way, with the same gap | The headline leads, its helpers follow with less movement, and the small label only fades | Equal movement says everything is equally important |
| A question opening to show its answer | A bounce in a bank app | No bounce | A bounce says "play". People want their money to feel safe |
| Pressing twice, fast | It jumps to the start and plays again | It turns round from where it is | The screen follows the person, not its own plan |
| A price that changes | Every figure rolls, and the words beside it jump | Only the figures that changed roll, up for more and down for less | Moving only what changed shows what changed |

**Right:** "The answer opens in 200ms with no bounce, because this is a bank app."

**Wrong:** "I added a bounce to make it feel alive."

**Check:** hide the "Why" column and say the reason yourself for each movement you used. If you can't, you are copying, not choosing.

### Small touches people remember

Use one or two in a project, where they help. Never all of them.

1. **The chosen tab.** The coloured pill slides behind the words, and each letter changes colour exactly where the pill touches it. Fading the letters by themselves never matches the pill.
2. **One word turning into another in a button,** such as "Copy" into "Copied". A very light blur, about 2px, in the middle of the change makes the eye see one thing changing, not two things swapping.
3. **A photo that uncovers itself.** It opens from top to bottom, once, when about 100px of it is on the screen. Its space is already there, so nothing moves. For marketing pages only, 1 or 2 photos on a page.
4. **Before and after.** Two photos on top of each other, with a handle to drag. Better than any sentence that says "see the difference".
5. **The page behind a drawer** gets slightly smaller and rounder on a phone, and comes back as the drawer is pulled down. It says the page is still there.
6. **Something that follows the mouse** comes along softly, a little late. Only for decoration. On a real chart, the number is there at once.
7. **A loading circle that turns faster** makes the same wait feel shorter.

**Right:** a home decor shop where you drag a handle to see the room before and after.

**Wrong:** a shop with a page that shrinks, letters that blur, photos that uncover themselves and a dot that chases the mouse.

**Check:** take each one out and look again. If nobody would miss it, leave it out.

### Things you move with a finger

For drawers, cards you swipe away and photos you drag.

1. **While the finger is down, the thing sticks to it.** It moves exactly as far as the finger does, from the spot where it was touched.
2. **A quick flick is enough.** It closes when it is dragged about 40% of the way, or when it is flicked fast over a short distance.
3. **It keeps the finger's speed when let go,** and goes on to where it was heading.
4. **At the end, it pulls back like a rubber band.** The further you pull, the less it moves. It never stops as if it hit a wall.
5. **What is linked moves with it.** The dark layer behind a drawer gets lighter as the drawer goes down, and darker again if it comes back up.
6. **It can be caught halfway** and pulled back.
7. **It leaves the way it came.** A message that came up from the bottom is swiped down.
8. **It goes where it was thrown,** not to the nearest place. A small video flicked towards the top right lands in the top right corner, even if it was let go near the bottom.
9. **Reading comes before dragging.** If the drawer has a long list in it, the finger moves the list. The drawer only starts to move when the list is back at its top. Wait a tenth of a second there, so a fast scroll doesn't close it by accident.
10. **A tall drawer has stops,** such as a peek, half and full. It goes to the nearest one, and a hard flick skips one.
11. **It doesn't let go by itself.** It keeps following when the finger slides off it, and a second finger changes nothing.
12. **Pressing again adds to it.** Five fast presses on "Next" travel five photos in one smooth run. They don't stop and start five times.

Draw three moments of it: resting, halfway and gone.

**Right:** you pull the drawer down a little, change your mind, push it back up, and the page behind gets dark again with it.

**Wrong:** nothing moves until you let go, and then the drawer jumps shut.

**Check:** once it is built, try a slow drag, a quick flick, and letting go halfway, on a real phone.

### A story that moves as you scroll

One object stays on the screen while the person scrolls. Scrolling moves it, turns it or opens it, and the words change with it.

| What you are designing | Use a scroll story |
|---|---|
| The home page or launch page of a product with a clear object or a clear trip, such as a gift, a camera or a parcel | Yes, one |
| Any page where people do a job, such as a shop list, a payment, a form, a dashboard or a help page | Never |
| A product with nothing to show as an object | No. Use a strong photo or abstract art instead |

1. **Plan 3 to 5 moments.** If people come to choose something, such as gifts, the real things show by the second moment. Each one has a heading, up to 2 short sentences and one thing that happens to the object. Write them in the plan as a table: the words, what the object does, the background colour.
2. **Give each moment about 1.5 screens of scrolling.** Five moments are about 7.5 screens. Longer than that feels slow.
3. **Show the main button on the first moment and the last one.** Keep it in the top bar the rest of the time, so nobody has to finish the story to use the product.
4. **Never leave the screen without words for long.** As one moment's words go, the next ones come within a quarter of a screen of scrolling. The one exception is the big moment, such as the box opening.
5. **It works both ways.** Scrolling back up plays the story backwards.
6. **Change the background with the moment,** using solid colours from the theme. Let the new colour grow as a circle from behind the object. Don't fade one strong colour into another: halfway through, it looks like mud.
7. **Let the person touch it once.** For example, they type a name and it appears on the object.
8. **After the story, the page is a normal page.** It scrolls normally, and the top bar gets a solid background.

A canvas shows still pictures. Draw each moment as its own screen, at desktop and phone size. Say in the plan that the movement can only be judged in a small working page, and ask before you build one.

**Right:** a gift shop shows one box. It sits between the two lines of the heading, comes close so you can put a name on its tag, flies over a globe, lands and opens.

**Wrong:** every section slides, spins and fades in, and none of it says anything about the product.

**Check:** look at each moment as a still picture. The words are easy to read, nothing covers them, and the object is doing something the words talk about. Then read only the headings in order: they tell one story.

## Step 10. 3D and the one loud thing

1. **Quiet interface, one loud thing.** Everything stays calm except one memorable element. Calm means nothing else competes for attention. It does not mean grey or white.
   Bachs has the ribbon and coins, Cencori the 3D slabs and dot-matrix art, Brimble the hand-drawn bee, Quality the glow and thin serif, Calendly the big gradient.
2. If you remove the logo and can't tell whose site it is, it isn't finished.
3. The loud thing appears big once, then returns small elsewhere, like Brimble's bee flying into a later card.
4. Never ship a page of only text, boxes and buttons.
5. The loud thing doesn't have to be a mascot, and the logo is not it by default. A logo stays a logo: don't blow it up or turn it into a character unless you are asked to. Look for the idea in what the product does: a 3D object, a texture, a gradient, a type choice, a movement or an illustration.

### When the loud thing is a 3D object

1. **Use the thing the product is about,** such as the box, the card or the camera. Never a random floating shape.
2. **Use one main object.** Small ones may join it once, in one moment, such as the gifts coming out of the box.
3. **Build it from the theme's colours.** It may use the main colour if the main button still stands out beside it. Build it with one soft light from above and a soft shadow under it when it stands on the ground. No shadow when it flies.
4. **Give it real details people know:** a ribbon, a tag, a fold, a handle. Plain blocks look unfinished.
5. **Make it big.** In its main moment it fills 40 to 60% of the screen's height.
6. **Keep it off the words.** On a wide screen it sits beside the words, or between two lines of the heading. On a tall screen it sits above or below them. On a phone turned sideways, words go on the left and the object on the right.
7. **It is never the only way to learn something.** Whatever it shows is also in the words.
8. **Always make a still version** for people who turned on reduced motion and for devices that can't show 3D. The object stands still, or is left out, and the moments become normal sections one under another.
9. **Real things for sale stay real photos.** The 3D object tells the story. It doesn't replace the product's photo in the shop.
10. **Don't let the rest of the page go flat.** Below the story, use large photos, the theme's strong colours and different section shapes. See "Balance the layout".

**Right:** the gift box in the logo's blue, with a cream ribbon and a yellow tag. The shop below it shows photos of real gifts.

**Wrong:** a shiny purple ball turning behind the headline of a school fees app.

**Check:** once it is built, look at it at 390 by 844, 820 by 1180, 844 by 390 and 1440 by 900, with movement on and with reduced motion on. No words are covered, nothing goes off the side by accident, and it scrolls without stutter.

## Before you show it

Do this at the end of every page, before you say it is finished. Look at a picture of the page, not at the canvas you know by heart.

1. **Take things out.** Go through the page and ask of each part: would anyone miss it? Remove what they wouldn't. If a screen only makes sense with a line of help text, fix the layout, then take the line out.
2. **Write down the 5 biggest problems,** worst first. Look at what stands out, what is crowded and what is hard to read. Fix those before any small detail.
3. **Count.** One headline weight, one icon set, one kind of main button, one corner family, and at most 5 colours besides the greys. A shade of a colour you already have doesn't count.
4. **Try to break it.** See "Try it with hard, real things".
5. **Use only the keyboard,** once it is built. You can reach everything in a sensible order, always see where you are, and leave every pop-up.
6. **Change your mind halfway,** once it is built. Open and close every menu, drawer and pop-up 5 times, fast. It ends the way your last press said, and nothing jumps.
7. **Load it slowly,** once it is built. Nothing jumps, and every moment says what is happening.
8. **Look again with fresh eyes,** the next day if you can. You will see things you missed.

Tell the person what you checked, and what you couldn't check. A still picture can't show how something feels.

**Right:** "I checked both sizes and long names. The movement isn't tested, because this is only a drawing."

**Wrong:** "Everything looks great and works perfectly."

**Check:** you can name one thing you took out, and the 5 problems you fixed.
