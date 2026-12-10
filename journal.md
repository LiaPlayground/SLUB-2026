<!--
language: en
color: <span style="display:inline-block;width:1.5rem;height:1.5rem;background-color:@0;border:1px solid #ccc;border-radius:2px;vertical-align:middle;"></span> `@0`

import: ./specs/dashboard/README.md
import: https://raw.githubusercontent.com/LiaTemplates/LiveEdit-Embeddings/0.0.1/README.md
import: https://raw.githubusercontent.com/LiaTemplates/linux-shell/0.1.0/README.md
import: https://raw.githubusercontent.com/LiaTemplates/mermaid_template/0.1.4/README.md
import: https://raw.githubusercontent.com/LiaTemplates/AVR8js/0.4.0/README.md
import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/0.5.0/README.md
import: https://raw.githubusercontent.com/LiaTemplates/Lia-ChemLab/0.5.1/README.md
import: https://raw.githubusercontent.com/LiaTemplates/Lia-Circuits/0.1.0/README.md
-->

# Agentic Workflows for Teaching – Open Course Material with AI Agents

This is where your course plan grows. You bring your teaching idea; the assistant in the chat helps you turn it into learning objectives, activities and finished material. You check every proposal and decide what is kept. **Nothing in your plan or material changes without your confirmation; the assistant keeps the overview up to date itself.**

<!-- class="journal-start" -->
[Open the overview →](#dashboard)

## Dashboard

```json @Dashboard.View
{
  "title": "Agentic Workflows for Teaching – Open Course Material with AI Agents",
  "context": "10–20 university staff at SLUB Dresden · one 90-minute workshop in four blocks",
  "subtitle": "The whole plan stands: frame, outline, lesson design, building blocks and the schedule of four blocks. Next comes the material, block by block.",
  "next": {
    "icon": "✏️",
    "title": "Check and approve – block 1",
    "why": "The check found points that need correcting.",
    "label": "Revise block 1",
    "href": "agent:teaching/coauthor-materials?number=1",
    "command": ":coauthor-materials 1"
  },
  "units": [
    {
      "id": 1,
      "title": "Welcome – what LiaScript can do",
      "state": "revision",
      "process": {
        "title": "Welcome – what LiaScript can do",
        "steps": [
          {
            "title": "Plan",
            "state": "done",
            "why": "The planning sketch sets contents, tasks and self-check before any material is written."
          },
          {
            "title": "Work out the material",
            "state": "done",
            "why": "Texts, tasks and self-check are written together; you see each part first.",
            "result": "Page written: welcome, room survey, live editor, gallery of four demos"
          },
          {
            "title": "Insert images",
            "state": "optional",
            "why": "The marked spots get their pictures."
          },
          {
            "title": "Check and approve",
            "state": "current",
            "why": "The check shows whether the material fits the objectives and the time; then you approve it."
          }
        ]
      },
      "href": "#1.-welcome-–-what-liascript-can-do",
      "statusLabel": "check: correction needed (1)",
      "view": {
        "href": "agent:teaching/preview?file=1",
        "command": ":preview 1"
      },
      "usable": {
        "state": "limited",
        "missing": [
          "the demo steps on three gallery slides are not tried yet"
        ]
      }
    },
    {
      "id": 2,
      "title": "From chat to agent – install while we talk",
      "state": "done",
      "process": {
        "title": "From chat to agent – install while we talk",
        "steps": [
          {
            "title": "Plan",
            "state": "done",
            "why": "The planning sketch sets contents, tasks and self-check before any material is written."
          },
          {
            "title": "Work out the material",
            "state": "done",
            "why": "Texts, tasks and self-check are written together; you see each part first.",
            "result": "Page written: install checklist, chat or agent with quiz, skills, workflows, MCP, tools check"
          },
          {
            "title": "Insert images",
            "state": "optional",
            "why": "The marked spots get their pictures."
          },
          {
            "title": "Check and approve",
            "state": "done",
            "why": "The check shows whether the material fits the objectives and the time; then you approve it."
          }
        ]
      },
      "href": "#2.-from-chat-to-agent-–-install-while-we-talk",
      "statusLabel": "checked ✅",
      "view": {
        "href": "agent:teaching/preview?file=2",
        "command": ":preview 2"
      },
      "usable": {
        "state": "yes"
      },
      "approved": true
    },
    {
      "id": 3,
      "title": "Walk-through – your first course with an agent",
      "state": "draft",
      "process": {
        "title": "Walk-through – your first course with an agent",
        "steps": [
          {
            "title": "Plan",
            "state": "done",
            "why": "The planning sketch sets contents, tasks and self-check before any material is written."
          },
          {
            "title": "Work out the material",
            "state": "done",
            "why": "Texts, tasks and self-check are written together; you see each part first.",
            "result": "Page written: two ways side by side, six steps from start to own page, tip-box building block in the live editor"
          },
          {
            "title": "Insert images",
            "state": "optional",
            "why": "The marked spots get their pictures."
          },
          {
            "title": "Check and approve",
            "state": "current",
            "why": "The check shows whether the material fits the objectives and the time; then you approve it."
          }
        ]
      },
      "href": "#3.-walk-through-–-your-first-course-with-an-agent",
      "statusLabel": "material written · check open",
      "view": {
        "href": "agent:teaching/preview?file=3",
        "command": ":preview 3"
      }
    },
    {
      "id": 4,
      "title": "Publish, share openly, look ahead",
      "state": "planned",
      "process": {
        "title": "Publish, share openly, look ahead",
        "steps": [
          {
            "title": "Plan",
            "state": "done",
            "why": "The planning sketch sets contents, tasks and self-check before any material is written."
          },
          {
            "title": "Work out the material",
            "state": "planned",
            "why": "Texts, tasks and self-check are written together; you see each part first."
          },
          {
            "title": "Insert images",
            "state": "optional",
            "why": "The marked spots get their pictures."
          },
          {
            "title": "Check and approve",
            "state": "planned",
            "why": "The check shows whether the material fits the objectives and the time; then you approve it."
          }
        ]
      },
      "href": "#4.-publish,-share-openly,-look-ahead",
      "statusLabel": "planning sketch ✅ · material open"
    }
  ],
  "process": {
    "title": "How your course comes together",
    "description": "The steps from the topic to validated material. This overview always shows where we are.",
    "steps": [
      {
        "title": "Set the frame",
        "state": "done",
        "why": "Topic, target group, format and language shape everything that follows.",
        "result": "Workshop of 90 minutes for 10–20 university staff, English, one link for all blocks"
      },
      {
        "title": "Outline and learning objectives",
        "state": "done",
        "why": "Clear objectives say what participants can do at the end.",
        "result": "Description, five learning objectives, four blocks with how each objective shows"
      },
      {
        "title": "Didactics",
        "state": "done",
        "why": "Methods, task formats and support that fit the objectives – here: demonstrating live while participants follow along.",
        "result": "Lesson flow, you as the guide, two block patterns (input, follow-along), rules for writing the material"
      },
      {
        "title": "Templates for activities",
        "state": "done",
        "why": "Ready-made building blocks such as a drawing board or a map – or your own if nothing fits.",
        "result": "LiveEdit Embeddings, Linux Shell, Mermaid, AVR8js, Pyodide, ChemLab, Circuits"
      },
      {
        "title": "Agenda",
        "state": "done",
        "why": "Order and minutes of the blocks – needed for a 90-minute workshop.",
        "result": "Four blocks of 10 · 15 · 50 · 15 minutes with the minutes inside each; 4 minutes buffer in block 3"
      },
      {
        "title": "Create material",
        "state": "current",
        "why": "Explanations, tasks and self-checks grow out of the planning."
      },
      {
        "title": "Check and revise",
        "state": "planned",
        "why": "Clarity and fit to the objectives are checked before the material is used.",
        "statusLabel": "course check after the last block · approved so far: block 2"
      },
      {
        "title": "Publish",
        "state": "planned",
        "why": "Participants open the workshop by one link, so the checked course is published."
      }
    ],
    "note": "You can step back at any time. A block only counts as finished once its check has passed and you have approved it."
  },
  "decisions": [
    {
      "key": "preparation-agent-accounts",
      "kind": "prepare",
      "title": "Check access to desktop agents",
      "why": "Desktop agents such as Claude Code or Codex may need a paid plan; many participants only have a free chat account.",
      "how": "Check the current plan conditions before the workshop and plan your LiaLMS as a full path for everyone without such an account.",
      "href": "#course-context",
      "label": "See course frame"
    },
    {
      "key": "preparation-install-time",
      "kind": "prepare",
      "title": "Installing within 15 minutes",
      "why": "Block 2 holds installing an agent and Node/npm plus four concepts; without an install list beforehand, any delay comes out of the walk-through.",
      "how": "Decide before the workshop what happens to someone whose install fails – e.g. they switch to your LiaLMS at the end of block 2.",
      "href": "#outline",
      "label": "See outline"
    },
    {
      "key": "preparation-planted-mistake",
      "kind": "prepare",
      "title": "Planted mistake for the walk-through",
      "why": "Learning objective 3 shows when the room spots a mistake in what the agent produced.",
      "how": "Prepare one mistake for your own run, e.g. a quiz answer wrongly marked correct, and know where you will show it.",
      "href": "#outline",
      "label": "See outline"
    },
    {
      "key": "preparation-shared-classroom",
      "kind": "prepare",
      "title": "Test the shared classroom",
      "why": "In block 1 the room survey runs in the shared classroom, so the answers of the whole room add up live.",
      "how": "Test the shared classroom with about 20 devices before the workshop; if it does not connect on the day, ask for a show of hands.",
      "href": "#1.-welcome-–-what-liascript-can-do",
      "label": "See block 1"
    },
    {
      "key": "preparation-link-qr",
      "kind": "prepare",
      "title": "Link and QR code on the welcome slide",
      "why": "Participants open the workshop by one link; the page has no address until it is published.",
      "how": "Once the page is published, add its link and a QR code to the welcome slide of block 1.",
      "href": "#1.-welcome-–-what-liascript-can-do",
      "label": "See block 1"
    },
    {
      "key": "check-1-demos",
      "kind": "prepare",
      "title": "Try the three gallery demos",
      "why": "The steps on the Arduino, chemistry lab and circuits slides come from the building blocks' examples and were not tried.",
      "how": "Click through the three gallery demos once in the preview and confirm or correct the steps; the two lines of the unit entry (Content item 1, \"Notes for the page\") can be corrected at the same time.",
      "href": "#validation-report-–-block-1",
      "label": "See check report",
      "source": {
        "check": 1
      }
    },
    {
      "key": "check-2-quiz-rows",
      "kind": "prepare",
      "title": "Try the quiz \"Chat or agent?\"",
      "why": "The quiz should mark each row on its own; the setting comes from the LiaScript documentation but was not tried with answers.",
      "how": "Answer one row wrongly in the preview and see whether only that row turns red.",
      "href": "#validation-report-–-block-2",
      "label": "See check report",
      "source": {
        "check": 2
      }
    },
    {
      "key": "preparation-short-way",
      "kind": "prepare",
      "title": "Walk the short way once end to end",
      "why": "In block 3 everyone takes the short way to their own page; the 50 minutes only hold if it runs smoothly with both agents.",
      "how": "In a fresh folder, with Claude Code and with Codex, on the topic \"open licences\": start, page, look, tip-box macro – note how long each step takes.",
      "href": "#3.-walk-through-–-your-first-course-with-an-agent",
      "label": "See block 3"
    },
    {
      "key": "preparation-github-login",
      "kind": "prepare",
      "title": "Log in to GitHub once on the workshop laptop",
      "why": "In block 4 you publish your course live; on first use the assistant asks for a GitHub login, which would cost a minute or two on the projector and show your account page.",
      "how": "Before the workshop, on the laptop you present from, let the development assistant publish a test page once – that runs the login, and the access key stays on that computer.",
      "href": "#4.-publish,-share-openly,-look-ahead",
      "label": "See block 4"
    },
    {
      "key": "preparation-lialms-room",
      "kind": "prepare",
      "title": "Test the LiaLMS in the room",
      "why": "Everyone without a working agent continues on your LiaLMS; many university Wi-Fi networks block devices from reaching each other.",
      "how": "Check with a second device that the LiaLMS can be reached in the SLUB Wi-Fi, have logins ready for about 20 people, and have a plan B (own hotspot or a server reachable from the internet).",
      "href": "#2.-from-chat-to-agent-–-install-while-we-talk",
      "label": "See block 2"
    }
  ],
  "explore": [
    {
      "icon": "💬",
      "title": "Just ask",
      "description": "Ask in your own words whenever something is unclear.",
      "label": "What can the assistant do?",
      "href": "agent:teaching/help",
      "command": ":help"
    }
  ],
  "links": [
    {
      "label": "Course Context",
      "href": "#course-context"
    },
    {
      "label": "Outline",
      "href": "#outline"
    },
    {
      "label": "Notes",
      "href": "#notes-backup"
    }
  ],
  "footer": "As of 2026-12-09",
  "unitLabel": {
    "one": "block",
    "many": "blocks"
  },
  "selected": "1"
}
```

---

## Course Context

<!-- class="journal-actions" -->
[✏️ Revise course frame](agent:teaching/init-course) `:init-course`

<!--- Filled by :init-course from templates/course-context.yaml (layout: summary table + <details>). --->

**Course frame:** confirmed on 2026-12-09.

<!-- data-type="none" -->
| Item | Decided |
|---|---|
| Working title | Agentic Workflows for Teaching – Open Course Material with AI Agents |
| Participants | 10–20 university staff (professors, researchers) at SLUB Dresden; mostly use AI as a chat; own laptops, can install software |
| Kind of event | one 90-minute workshop |
| How participants work | mixed – the instructor demonstrates, participants follow along on their laptops |
| How participants open the material | one link for all blocks |
| Language | English, participants addressed as "you" |
| Tone | conversational – friendly, but professional |
| Author | André Dietrich |
| Contact | LiaScript@web.de |

<details><summary>Technical settings for the assistant</summary>

* __Course Type:__
  1. Type: workshop
  2. Working Title: Agentic Workflows for Teaching – Open Course Material with AI Agents
  3. Target Group: 10–20 university staff (professors, researchers) at SLUB Dresden; mostly AI chat users, few or no agent users; own laptops with install rights

* __Track:__
  1. Track: full
  2. Convert mode: n/a
  3. Source: n/a

* __Terminology:__
  1. sessions-called: block

* __Course Profile:__
  1. Persona type: facilitator
  2. Agenda required: yes
  3. Pacing: event-based
  4. Assessment defaults: reflection + group work
  5. Units: 1 × 90 min (4 blocks: 10 · 15 · 50 · 15 min)
  6. Delivery: link

* __File Structure:__
  1. Mode: single-file
  2. Session folder naming: n/a

* __Conventions & Standards:__
  1. Language: en
  2. Tone: conversational
  3. Person: you
  4. Instructor Address: you
  5. Author: André Dietrich
  6. Contact: LiaScript@web.de

* __LiaScript conventions:__
  - none yet

* __Additional Notes:__
  - Mode of work: mixed – the instructor demonstrates live, participants follow along on their own laptops.
  - For the outline and the agenda: planned flow – LiaScript intro → questions to the audience (who uses AI, which tools, who knows skills, agents, workflows, MCP) → installing a desktop agent (Claude, Codex, …) and Node with npm, while the instructor explains agent vs. AI chat, skills (LiaScript skills), workflows (LiaAgent workflows), MCP (liamcp) → live run of the whole workflow (new folder, `liamcp init`, start the agent, the journal with its links, change the design, create a short template, add templates; the instructor's LiaLMS for participants without their own agent) → publishing the generated courses on GitHub (if participants have a GitHub account).
  - For the outline: learning objectives set in the outline. (Changed by the outline step on 2026-12-09, together with the block count under Course Profile.)
  - Risk: desktop agents may need a paid plan – check before the workshop; plan the LiaLMS as a full path for everyone without such an account.
  - Risk: the program is dense for 90 minutes – check the time per block in the agenda.

</details>

---

## Outline

<!-- class="journal-actions" -->
[✏️ Revise outline](agent:teaching/create-outline) `:create-outline`

<!--- Filled by :create-outline from templates/course-outline.yaml. --->

<!-- data-key="title" -->
* __Title:__
  Agentic Workflows for Teaching – Open Course Material with AI Agents

<!-- data-key="target-audience" -->
* __Target Audience:__
  As in the course frame (10–20 university staff, professors and researchers, at SLUB Dresden; own laptops), plus: most know AI only as a chat, few have used a terminal.

<!-- data-key="time-commitment" -->
* __Time:__
  One 90-minute workshop in four blocks – 10 · 15 · 50 · 15 minutes.

<!-- data-key="abstract" -->
* __Description:__
  AI chats answer – AI agents act: they read and write files, use tools and follow workflows. In this hands-on workshop you'll see the difference on your own laptop: together with an AI agent and the open format LiaScript, you turn a piece of teaching into an interactive course page – with its own design and a small reusable building block. Along the way you learn what skills, workflows and MCP mean in practice, how to check and correct what an agent produces, and what it takes to share the result as open educational material. No programming experience needed.

<!-- data-key="learning-goals" -->
* __Learning objectives – participants can …__
  1. **tell apart** tasks an AI chat can do from tasks that need an agent
     - visible: a short quiz in the course page (block 2)
  2. **start** an AI agent in a course folder so that their course plan opens in the browser – on their own laptop or on the instructor's LiaLMS
     - visible: the plan is open on their screen in the first minutes of block 3; block 2 ends with the tools installed (changed by the planning of block 2 on 2026-12-09)
  3. **spot** a mistake in what the agent produced and correct or reject it
     - visible: the instructor's run contains one prepared mistake; the room names it and rejects it together – a sample, not a check of every person (block 3)
  4. **turn** a piece of teaching material into an interactive course page with the agent, with a design and a short template
     - for everyone: a short page on a shared example topic
     - extra challenge: a page from their own material
     - visible: the page is open on their screen; the instructor walks around and looks (block 3)
  5. **decide** whether their page may be shared openly, giving one reason
     - visible: a one-question survey in the course page (block 4)

<!-- data-key="session-overview" -->
* __Blocks → objectives → how it shows:__
  - 1 · LiaScript intro + questions to the room (10 min) → no objective yet; the questions show where people stand
  - 2 · Installing, meanwhile chat vs. agent, skills, workflows, MCP (15 min) → 1 quiz · tools ready for 2
  - 3 · Walk-through: the instructor's project and theirs in parallel – plan, material, design, short template (50 min) → 2 plan open · 3 planted mistake · 4 page open
  - 4 · Publishing demo, outlook, reflection (15 min) → 5 survey; publishing themselves is the try-at-home

---

## Didactics

<!-- class="journal-actions" -->
[✏️ Revise didactics](agent:teaching/create-didactics) `:create-didactics` · [🎨 Visual identity](agent:artist/create-visuals) `:agent artist` → `:create-visuals`

<!--- Filled by :create-didactics from templates/course-didactics.yaml. --->

**Lesson design:** confirmed on 2026-12-09.

<!-- data-key="didactic-concept" -->
* __Lesson flow:__
  The course page is the instructor's slides and the participants' handout at once – one link. Each block runs *activate → show → do → check*: a question to the room, a short input with something to look at, a step participants do themselves, a quick check. In the walk-through every step stands on the page with copyable commands. Whoever falls behind continues from the page at their own pace, switches to the instructor's LiaLMS if their install fails, or pairs up with a neighbour; checking what the agent did is a routine, not an exception – the planted mistake sets the tone.

<!-- data-key="guiding-figure" -->
* __Guiding figure:__
  André Dietrich, as himself – developer of LiaScript and of the tools participants use today. He shows his own work honestly, including where it stumbles, and treats participants as experts in their teaching and research who are new to agents. He explains by showing, then hands over: "your turn". He never oversells: every tool step comes with what to do if it fails.

<!-- data-key="language-style" -->
* __Language style:__
  Conversational – friendly, but professional; participants are addressed as "you". Short sentences that can be read while listening; each technical term explained once in plain words; commands always in copyable boxes.

<!-- data-key="lesson-patterns" -->
* __Recurring block patterns:__
  - **Input** – blocks 1, 2 and 4: a short talk with something to look at. Must contain: one core idea · at most about three new terms · one check (question, quiz or survey). When participants install alongside, the steps stand on the page as a checklist.
  - **Follow-along** – block 3: the instructor shows one step, participants repeat it on their own project. Must contain: the steps as a numbered checklist · a way to catch up (the instructor's LiaLMS or a finished in-between state) · a visible result on every screen at the end.

<!-- data-key="difficulty" -->
* __Difficulty:__
  Beginners with agents and the terminal, experts in teaching and research. No programming knowledge assumed; explanations plain, never schoolish.

<!-- data-key="voice-sample" -->
* __Voice sample:__
  > "A chat gives you an answer – and then you copy, paste and fix it yourself. An agent takes the next step: it opens your folder, writes the file, looks at the result and tries again. That's powerful, and that's exactly why you stay in charge: you read what it changed and say yes, no, or 'not like that'. Let's try it – copy the first command from the page and run it with me."

<details><summary>Technical settings (for the assistant only)</summary>

* __Teaching Style:__ conversational – friendly, but professional; participants addressed as "you"; short sentences, terms explained once, commands in copyable code blocks.

* __Course Type:__ workshop – event-based, one 90-minute event in four blocks (10 · 15 · 50 · 15 min); the instructor leads, participants follow along on their own laptops.

* __Didactic Framework:__ Constructive Alignment
  Activities are the core of a workshop; each block's activity and check are tied to its learning objective.

* __Default Session Method:__ Cognitive Load Pacing (slug: `cognitive-load`)
  High interactivity plus installing in parallel risks overload; at most about three new terms per block, complex steps broken down, no redundant restatement.
  Required: no more than ~3–5 new core concepts introduced in the session; complex content broken into worked examples or sub-steps; no redundant restatement of the same information across formats without added value.

* __Session Types:__
  1. __Input__ (slug: `input`) — a short talk led by the instructor with something to look at, ending in a check.
     Required: one core idea; at most about three new terms; one check (question, quiz or survey) – plus the steps as a checklist when participants install alongside.
  2. __Follow-along__ (slug: `follow-along`) — the instructor shows one step, participants repeat it on their own project, step by step.
     Required: the steps as a numbered checklist with copyable commands; a way to catch up (LiaLMS or a finished in-between state); a visible result on every screen at the end.

* __Difficulty Level:__ beginner — new to agents and the terminal, experienced in teaching and research: plain explanations, no programming knowledge assumed, every command copyable, no schoolish tone.

</details>

---

## Visual Identity

<!-- class="journal-actions" -->
[🎨 Visual identity](agent:artist/create-visuals) `:agent artist` → `:create-visuals` · [🎨 Logo](agent:artist/create-logo) `:agent artist` → `:create-logo`

<!--- Filled by :create-visuals (optional) from templates/visuals.yaml. --->

_Optional – the design assistant fills this in when you want a consistent look for images and colours._

---

## Templates

<!-- class="journal-actions" -->
[▶️ Suggest templates](agent:teaching/suggest-templates) `:suggest-templates` · [👁 Template catalog](agent:teaching/preview?file=specs/catalog/README.md) `:preview specs/catalog/README.md` · [▶️ Manage templates](agent:teaching/manage-templates) `:manage-templates`

<!--- Managed from templates/course-templates.yaml: adopted templates by :manage-templates, the briefs of templates in development by :suggest-templates, the selection line by both, removals included (ownership: agents/teaching-agent.yaml → journal_formatting_rules). --->

LiaScript templates used by this project are imported in the main metadata header at the top of `journal.md` and should also be imported in any standalone material file that uses their macros.

Checked templates are listed in the template catalog (`specs/catalog/README.md`); more community templates can be found at [topics/liascript-template](https://github.com/topics/liascript-template). When a useful template is selected, add its `import:` line to the project header, document it here, and use the same import in materials that need the template. A template that is still being developed is described here by a brief until it is adopted.

* __Template selection:__ done – liveedit-embeddings, linux-shell, mermaid, avr8js, pyodide, lia-chemlab, lia-circuits

<section>

### Dashboard

* __Import:__
  `./specs/dashboard/README.md`

* __Header entry:__
  `import: ./specs/dashboard/README.md`

* __Purpose:__
  Renders the project overview (next step, units, work process, open points) from one JSON data block.

* __Use when:__
  1. Showing the planning state in `## Dashboard` of `journal.md`

* __How to use:__
  1. Keep the import in the main metadata header.
  2. Regenerate the data block with `:update-dashboard`; never edit it by hand.

* __Special usage notes:__
  1. Component documentation and examples: `specs/dashboard/README.md`; check with `node specs/dashboard/validate-journal.mjs`.

### LiveEdit Embeddings

* __Catalog id:__ liveedit-embeddings

* __Source:__ catalog

* __Import:__
  `https://raw.githubusercontent.com/LiaTemplates/LiveEdit-Embeddings/0.0.1/README.md`

* __Header entry:__
  `import: https://raw.githubusercontent.com/LiaTemplates/LiveEdit-Embeddings/0.0.1/README.md`

* __Purpose:__
  Shows a LiaScript example in an editor with live preview, so participants change the source and see the page right away.

* __Use when:__
  1. Block 1: participants try LiaScript themselves ("this is how a course looks from inside").
  2. Block 3: showing a small change before the agent makes it.

* __Basic example:__

  ``` markdown @embed
  # Hello World

  This is a simple example that shows how to use the LiveEditor.
  ```

* __How to use:__
  1. Put `@embed` in the fence line of a markdown code block (`@embed.edit` opens in the editor view, `@embed.preview` in the preview).
  2. `@embed.style(height: 40vh)` and the `.style` variants set the size.
  3. Keep examples short.

* __Special usage notes:__
  1. Each block is an iframe of the LiaScript LiveEditor: needs internet; very long examples may hit URL length limits.

### Linux Shell

* __Catalog id:__ linux-shell

* __Source:__ catalog

* __Import:__
  `https://raw.githubusercontent.com/LiaTemplates/linux-shell/0.1.0/README.md`

* __Header entry:__
  `import: https://raw.githubusercontent.com/LiaTemplates/linux-shell/0.1.0/README.md`

* __Purpose:__
  A simulated Linux terminal in the page with files, commands and check buttons – first terminal steps without risk.

* __Use when:__
  1. Block 2, optional: participants waiting for an install try their first commands (`ls`, `cd`, `mkdir`).

* __Basic example:__

  ```bash @Linux.run
  whoami
  ls -l /home/anna/task
  id
  ```

* __How to use:__
  1. `@Linux.terminal` shows the terminal; `@Linux.run`, `@Linux.setup` and `@Linux.file(path)` stand in the fence line of a code block.
  2. `@Linux.check(session, condition)` adds a check button for a task; `@Linux.reset(session)` starts over.
  3. Say on the page that this is a simulated Linux, not the participants' own terminal.

* __Special usage notes:__
  1. Loads xterm.js from the internet; the session survives a reload.
  2. Node/npm and the workshop's setup commands do not run in it; no shell control structures, no ssh.
  3. No licence file in the repository – keep the pinned version.

### Mermaid

* __Catalog id:__ mermaid

* __Source:__ catalog

* __Import:__
  `https://raw.githubusercontent.com/LiaTemplates/mermaid_template/0.1.4/README.md`

* __Header entry:__
  `import: https://raw.githubusercontent.com/LiaTemplates/mermaid_template/0.1.4/README.md`

* __Purpose:__
  Draws flowcharts and sequence diagrams from text – for the agent loop and the hand-offs between agent, skills, MCP and browser.

* __Use when:__
  1. Block 2: chat vs. agent loop; agent ↔ skills ↔ MCP ↔ browser.
  2. Block 3: the steps of the workflow and the assistants.

* __Basic example:__

  ```mermaid @mermaid
  graph TD
    A-->B
    A-->C
    B-->D
    D-->A
  ```

* __How to use:__
  1. Put `@mermaid` in the fence line of a mermaid code block (or inline with backticks).
  2. For an editable diagram: a plain mermaid block followed by a line `@mermaid_eval`.

* __Special usage notes:__
  1. Loads mermaid 10.5.0 from the internet; template last updated 2023.

### AVR8js

* __Catalog id:__ avr8js

* __Source:__ catalog

* __Import:__
  `https://raw.githubusercontent.com/LiaTemplates/AVR8js/0.4.0/README.md`

* __Header entry:__
  `import: https://raw.githubusercontent.com/LiaTemplates/AVR8js/0.4.0/README.md`

* __Purpose:__
  Simulates an Arduino Uno in the page: sketches run and drive virtual LEDs, buttons, sensors and the serial monitor.

* __Use when:__
  1. Block 1 gallery: one short Arduino demo (about a minute).

* __Basic example:__

  ``` cpp
  void setup() {
    Serial.begin(9600);
  }

  void loop() {
     while (Serial.available() > 0 ) {
       String str = Serial.readString();
       if (str.equals("send")) {
          Serial.println("identified");
       } else {
          Serial.println("unknown");
       }
     }
  }
  ```
  @AVR8js.sketch

* __How to use:__
  1. Write the sketch as a cpp code block and put `@AVR8js.sketch` (or `@AVR8js.sketch(id)` for wired parts) on the line below.
  2. `@AVR8js.project`, `@AVR8js.asm` and `@AVR8js.control` for projects, assembly and sliders.

* __Special usage notes:__
  1. Sketches are compiled on the external Wokwi build service: needs internet and sends the code there.
  2. The instructions were read only in part; check further macros on the template's own page before using them.

### Pyodide

* __Catalog id:__ pyodide

* __Source:__ catalog

* __Import:__
  `https://raw.githubusercontent.com/LiaTemplates/Pyodide/0.5.0/README.md`

* __Header entry:__
  `import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/0.5.0/README.md`

* __Purpose:__
  Full Python in the browser: editable code blocks with output and plots.

* __Use when:__
  1. Block 1 gallery: one short Python demo (about a minute).

* __Basic example:__

  ```python
  import sys

  for i in range(5):
  	print("Hello", 'World #', i)

  sys.version
  ```
  @Pyodide.eval

* __How to use:__
  1. Put `@Pyodide.eval` on the line below a python code block; `@Pyodide.exec` shows only the result.
  2. All blocks of the course share one Python namespace and run in order.

* __Special usage notes:__
  1. Loads several MB from the internet on first use; open it once before the workshop.
  2. `input()` works best in Chrome or Edge; one matplotlib figure per block.

### ChemLab

* __Catalog id:__ lia-chemlab

* __Source:__ catalog

* __Import:__
  `https://raw.githubusercontent.com/LiaTemplates/Lia-ChemLab/0.5.1/README.md`

* __Header entry:__
  `import: https://raw.githubusercontent.com/LiaTemplates/Lia-ChemLab/0.5.1/README.md`

* __Purpose:__
  A virtual chemistry lab bench: set up vessels, add substances, heat, titrate and measure.

* __Use when:__
  1. Block 1 gallery: one short lab demo (about a minute).

* __Basic example:__

  ```json @ChemLab.sim
  {"bench":[
    {"type":"testtube","contains":[{"reagent":"HCl 1M","ml":8}]},
    {"type":"thermometer","in":"testtube1"}
   ],
   "shelf":["Mg ribbon","HCl 1M","H2O","testtube","thermometer"]}
  ```

* __How to use:__
  1. Put `@ChemLab.sim` in the fence line of a JSON block that describes the setup.
  2. `@ChemLab.lab(name)` names a lab so `@ChemLab.value`, `@ChemLab.show` and `@ChemLab.take` in the text can use it.

* __Special usage notes:__
  1. Licence CC BY-NC-SA 4.0 (non-commercial) – mention it in block 4 on openness.
  2. Instructions in German; the bench follows the course language. Instructions read only in part.

### Circuits

* __Catalog id:__ lia-circuits

* __Source:__ catalog

* __Import:__
  `https://raw.githubusercontent.com/LiaTemplates/Lia-Circuits/0.1.0/README.md`

* __Header entry:__
  `import: https://raw.githubusercontent.com/LiaTemplates/Lia-Circuits/0.1.0/README.md`

* __Purpose:__
  Build, switch and measure electric circuits on a 2D workbench.

* __Use when:__
  1. Block 1 gallery: one short circuit demo (about a minute).

* __Basic example:__

  ```json @Circuits.sim
  {"view":"picture",
   "parts":[
    {"type":"battery","x":3,"y":4,"rot":1,"value":4.5},
    {"type":"switch","x":6,"y":2,"closed":false},
    {"type":"lamp","x":10,"y":2}
   ],
   "wires":[
    [3,3,3,2,5,2],
    [7,2,9,2],
    [11,2,11,6,3,6,3,5]
   ]}
  ```

* __How to use:__
  1. Put `@Circuits.sim` in the fence line of a JSON block with parts and wires; `@Circuits.code` makes it an executable block with play/stop.
  2. `"view"`: `picture` or `symbol`.

* __Special usage notes:__
  1. Made for schools; no licence file – keep the pinned version. Instructions in German; the interface follows the course language.

</section>

---

## Agenda

<!-- class="journal-actions" -->
[✏️ Revise agenda](agent:teaching/create-agenda) `:create-agenda`

<!--- Filled by :create-agenda from templates/course-agenda.yaml (skip if the course profile says agenda: no). --->

**Schedule confirmed on 2026-12-09.**

<!-- data-key="overview" -->
* __Overview:__
  One 90-minute workshop in four blocks. Short inputs frame a 50-minute walk-through in which participants build their own course page alongside the instructor; every learning objective has its place and its check.

<!-- data-key="time-budget" -->
* __Time budget:__
  - 10 + 15 + 50 + 15 = 90 minutes; no separate setup or wrap-up: opening the link sits in block 1, the goodbye in block 4.
  - Block 1 (10): welcome, open the link / QR code – 1 · questions to the room (survey) – 2 · LiaScript from inside with the live editor – 3 · gallery: Arduino, Python, chemistry, circuits – 4 (about a minute each).
  - Block 2 (15): start the installs – 1 · chat vs. agent with a short quiz, and the growing picture from prompt to agent – 4 · skills – 3 · workflows – 3 · MCP – 2 · check: the three tools answer, LiaLMS for the rest – 2 · optional for those waiting: the practice terminal. (Changed by the material of block 2 on 2026-12-10: the growing picture replaces the agent-loop diagram.)
  - Changed by the planning of block 2 on 2026-12-09: block 2 checks that the tools answer; objective 2 (plan open) moved to block 3.
  - Block 3 (50): new folder, start the agent, the plan opens – 8 · frame and outline through the chat – 10 · first material, with the planted mistake – 12 · design – 8 · a short building block – 8 · buffer – 4.
  - Block 4 (15): publishing demo – 6 · what may be shared openly (rights to figures, what the AI wrote, licences such as ChemLab's) – 3 · outlook – 3 · one-question survey and goodbye – 3.
  - Buffer: 4 free minutes in block 3 only; blocks 1 and 2 have 0 free minutes. Movable if they run over: the gallery shrinks to one or two demos, the practice terminal stays optional, and slower participants skip the extra challenge in block 3 and stay with the shared example topic.

<!-- data-key="modules" -->
* __Blocks:__

<!-- data-type="none" -->
| No. | Title | Time | Kind | Objectives |
|---|---|---|---|---|
| 1 | Welcome – what LiaScript can do (mandatory) | 10 min | Input | – |
| 2 | From chat to agent – install while we talk (mandatory) | 15 min | Input | 1 |
| 3 | Walk-through – your first course with an agent (mandatory) | 50 min | Follow-along | 2, 3, 4 |
| 4 | Publish, share openly, look ahead (mandatory) | 15 min | Input | 5 |

<details><summary>Technical settings (for the assistant only)</summary>

Every block uses the default method (`cognitive-load`).

<!-- data-type="none" -->
| No. | Type | Material |
|---|---|---|
| 1 | input | README.md → ## Welcome – what LiaScript can do |
| 2 | input | README.md → ## From chat to agent – install while we talk |
| 3 | follow-along | README.md → ## Walk-through – your first course with an agent |
| 4 | input | README.md → ## Publish, share openly, look ahead |

</details>

---

## Sessions

<!-- class="journal-actions" -->
[▶️ Create block](agent:teaching/create-session) `:create-session` · [🔍 Check blocks](agent:teaching/validate-course) `:validate-course`

<!--- Managed by :create-session, :promote-session, :coauthor-materials and :validate-course. Overview first — status list, then the technical table in <details> (templates/session-skeleton.yaml → section_layout.overview) — then one `### {n}. {title}` subsection per session. --->

<!--- One subsection per session, structured like this:

`### {n}. {Session Title}` (the heading line of each subsection)

{{action line: `class="journal-actions"` attribute comment + state-dependent links, see `data/agent-links.md`}}

{{<details> "Technical settings and more actions": **Type:** slug, **Method:** slug, further commands</details>}}

{{visible kind line: display names of type and method}}

Each bold label is in the course language and carries its key comment on the line above it (data-key = summary, content, activities, decisions, references — templates/session-skeleton.yaml); the comment is left out here only because it would end this note.

**{{"Summary", translated}}:**

{{2–4 sentences: focus, didactic intent, known stumbling blocks}}

**{{"Content", translated}}:**

{{topic list / content skeleton per templates/session-skeleton.yaml}}

**{{"Activities", translated}}:**

1. {{activity}}

**{{"Decisions", translated}}:**

- **{{date}}:** {{instructor decision about this unit — added during :coauthor-materials; a bullet with the date in bold, never a numbered item that starts with the date}}

**{{"References", translated}}:**

1. {{reference}}

The block order is fixed in `templates/session-skeleton.yaml` → `section_layout.entry_order`: action line, technical
details, then the skeleton fields; after them the validation report (after :validate-course; a heading in the course
language, "Validation report – {unit} {n}", above `<section data-key="validation-report">`), `#### Images` (created with
the first image entry, by :coauthor-materials or :create-image) and `#### Persona Reviews` (after :review-as-persona),
in this order. Never use `#####` headings inside a session.
--->

1. Welcome – what LiaScript can do – check: correction needed (1)
2. From chat to agent – install while we talk – checked ✅
3. Walk-through – your first course with an agent – material written · check open
4. Publish, share openly, look ahead – planning sketch ✅ · material open

<details><summary>Technical overview</summary>

<!-- data-type="none" -->
| # | Title | Type | Method | Skeleton | Material | Done | Notes |
|---|-------|------|--------|----------|----------|------|-------|
| 1 | Welcome – what LiaScript can do | input | cognitive-load | ✅ | ✅ | ❌ | check: correction needed (1) |
| 2 | From chat to agent – install while we talk | input | cognitive-load | ✅ | ✅ | ✅ | checked ✅ |
| 3 | Walk-through – your first course with an agent | follow-along | cognitive-load | ✅ | ✅ | ❌ | material written · check open |
| 4 | Publish, share openly, look ahead | input | cognitive-load | ✅ | ❌ | ❌ | planning sketch ✅ · material open |

</details>

### 1. Welcome – what LiaScript can do

<!-- class="journal-actions" -->
[✏️ Revise block 1](agent:teaching/coauthor-materials?number=1) `:coauthor-materials 1` · [👁 How learners see it](agent:teaching/preview?file=1) `:preview 1`

<details>
<summary>Technical settings and more actions</summary>

**Type:** input

**Method:** cognitive-load

[▶️ Promote](agent:teaching/promote-session?number=1) `:promote-session 1`

</details>

<!-- data-key="kind" -->
**Kind:** Input

<!-- data-key="summary" -->
**Summary:**

The first ten minutes get everyone onto the same page, literally: one link, one QR code, and the page they open is the slides and the handout at once. One core idea carries the block: a LiaScript course is plain text that turns into an interactive page, and building blocks add what text alone cannot do.

Stumbling points: the venue Wi-Fi when 20 laptops open the page at once, the shared classroom that has to connect, and a gallery that eats the time – it shrinks from the back, the questions to the room are never cut.

<!-- data-key="content" -->
**Content:**

1. Welcome (1 min): who André is in one sentence, the shape of the 90 minutes, the link and QR code on the first slide. Whoever cannot open it watches a neighbour's screen until block 2.
2. Questions to the room (2 min): a short survey on the page, run in the shared classroom so the answers of the whole room add up live on every screen – who uses AI at work, which tools, which of the words skills, agents, workflows, MCP they have heard. If the classroom does not connect: a show of hands. The answers tell André where to slow down in block 2; nothing is explained yet.
3. LiaScript from the inside (3 min): a live editor in the page shows a few lines of Markdown next to the page they make – a heading, a list, a one-question quiz. André changes a line; participants change the quiz answer on their own screen and see the page change. New terms: LiaScript, Markdown, building block.
4. Gallery (4 min, about a minute each, on André's screen): an Arduino program running in the page, Python in the browser, a chemistry lab, a circuit simulator – each one added with a single line, each with one sentence on what it could mean for a subject, no "how it works". If time runs short: one or two demos, the rest stays on the page to try later.

Notes for the page: the live editor loads from an external site and needs internet (way out: the neighbour's screen); the Arduino demo sends its code to an external service to compile it – one line on the slide says so; the Python demo downloads several MB on its first run – André runs it on his screen, participants try it later.

<!-- data-key="activities" -->
**Activities:**

1. Open the page via the link or QR code (activate).
2. Answer the room survey on AI use, tools and known terms (activate).
3. Watch the live example change, then change one line yourself – e.g. the right answer of the mini quiz (show · do).
4. Check: your own edit appears in the page on your screen – each participant sees for themselves that it worked (check).
5. Watch the gallery; the demos stay on the page to try later.

<!-- data-key="building-blocks" -->
**Building blocks:** the live editor inside the page (LiveEdit Embeddings) and four gallery demos – Arduino simulation (AVR8js), Python in the browser (Pyodide), chemistry lab (ChemLab), circuit simulator (Circuits); all already in the course.

<!-- data-key="decisions" -->
**Decisions:**

- **2026-12-09:** The link and the QR code of the published page go onto the welcome slide once the page is published.

<!-- data-key="references" -->
**References:**

1. LiaScript documentation – https://liascript.github.io/course/?https://raw.githubusercontent.com/liaScript/docs/master/README.md
2. LiveEdit Embeddings – https://github.com/LiaTemplates/LiveEdit-Embeddings
3. AVR8js – https://github.com/LiaTemplates/AVR8js
4. Pyodide – https://github.com/LiaTemplates/Pyodide
5. ChemLab – https://github.com/LiaTemplates/Lia-ChemLab
6. Circuits – https://github.com/LiaTemplates/Lia-Circuits

#### Validation report – Block 1

<section data-key="validation-report">

**Outcome:** correction needed (1) (2026-12-09)

**Usable with learners now:** yes, with limits: the demo steps on three gallery slides are not tried yet

**What works:**

- The block does what an input block needs: one core idea ("LiaScript from the inside"), three new terms (LiaScript, Markdown, building block) and the room survey as its check ("Questions to you").
- The page renders without errors: welcome, three survey questions, the live editor and the four gallery demos; text contrast is readable.
- In the shared classroom the survey answers add up for the whole room (read in the LiaScript documentation); a show of hands is the way out.

**Still missing:**

- The unit entry in the plan does not match the page in two places: Content item 1 says the link and QR code are on the first slide (they come after publishing), and the paragraph "Notes for the page" names a note about the live editor that is not on the page – André decides: correct the two lines or keep them as planning notes (left as they are during the check).
- The demo steps on "Gallery: Arduino in the page", "Gallery: a chemistry lab" and "Gallery: circuits to switch" (start the code, add the magnesium ribbon from the shelf, click the switch) come from the building blocks' examples and were not tried – André clicks through them once in the preview and confirms or corrects them.

Note: on landscape screens the third question on "Questions to you" needs a little scrolling; upright it fits.

<details>
<summary>Technical report</summary>

- __Date:__ 2026-12-09
- __Material:__ README.md → ## Welcome – what LiaScript can do
- __Result:__ FAIL
- __Mode:__ session

**Content:**
- Block 1 has no learning objective of its own (agenda: –); the survey shows where participants stand.
- No vague or placeholder section; the to-do for the link and QR code is an invisible authoring note.
- Facts: "your browser turns it into a page" – LiaScript documentation; compiling on an external service (Wokwi), the licence CC BY-NC-SA 4.0 and the download size of Python – the building blocks' pages, read as extracts.
- [pedagogical] ❌ Controls named in the demo steps on "Gallery: Arduino in the page", "Gallery: a chemistry lab" and "Gallery: circuits to switch" not verified – open, the instructor confirms (rule 3b).
- Answer patterns: none (check script); the quiz inside the live editor has two distinct options, one correct.

**Type Consistency:**
- Session Type: input — Required (from `## Didactics` → `__Session Types:__`): one core idea · at most about three new terms · one check (question, quiz or survey) · a steps checklist when participants install alongside
- ✅ core idea on "LiaScript from the inside" · ✅ three new terms · ✅ survey on "Questions to you" · not applicable: no installs in this block

**Persona & Style:**
- ✅ André as himself, conversational, participants addressed as "you"; terminology "block" ("in the next block", "the last block").

**LiaScript Syntax:**
- ✅ header (author, version, language, narrator) · ✅ headings: one `#`, the chapter `##`, its parts `###` · ✅ code blocks closed and tagged (markdown, cpp, python, json) with their macros · ✅ surveys (single-choice vector, text input, multi-choice vector) · ✅ quiz in the live editor · ✅ imports pinned · ✅ HTML (`<small>`) closed · not applicable: alerts, citations, animations, media, diagrams, formulas, variables.
- Check script: rendered without errors, 0 below the contrast minimum, 0 missing images; "Questions to you" fits only once scrolled at 1024×768 and 1080×810 (landscape), fits at 810×1080 (portrait) – no project rule against scrolling.

**Unit entry (journal):**
- ✅ fields present, activities and references numbered.
- [mechanical] ❌ Content item 1 (link and QR code "on the first slide") and the paragraph "Notes for the page" (a note that is not on the page) do not describe the material as it is now – fix offered during the check, left as is by the instructor.

**Method Consistency:**
- Session Method: cognitive-load — Required (from `data/didactic-methods.md`): no more than ~3–5 new core concepts · complex content broken into worked examples or sub-steps · no redundant restatement across formats
- ✅ three new terms · ✅ the live editor asks for one change only · ✅ the box "Three words for today" adds definitions, no repetition

**Duration (advisory):** estimate 13 min vs. declared 10 min — within 70–150 %. Rule of thumb: about 390 words at 130 words per minute ≈ 3 min, plus 3 survey questions ≈ 3 min, the live-editor step ≈ 3 min and four demos at about a minute each (as planned) ≈ 4 min.

**Reference Check:** not run – the sources are tool and project pages, not literature.

**Templates:** ✅ LiveEdit Embeddings, AVR8js, Pyodide, ChemLab and Circuits are documented under Templates, imported in the page header and the journal header, and used as documented.

**Recommended Actions:**
1. Correct the two lines of the unit entry (Content item 1, "Notes for the page") – or keep them and say so.
2. Click through the three gallery demos once in the preview and confirm or correct the steps.
3. Test the shared classroom and add the link and QR code after publishing (both on the overview).

</details>

</section>

### 2. From chat to agent – install while we talk

<!-- class="journal-actions" -->
[👁 How learners see it](agent:teaching/preview?file=2) `:preview 2`

<details>
<summary>Technical settings and more actions</summary>

**Type:** input

**Method:** cognitive-load

[▶️ Promote](agent:teaching/promote-session?number=2) `:promote-session 2`

</details>

<!-- data-key="kind" -->
**Kind:** Input

<!-- data-key="summary" -->
**Summary:**

Participants start their installs in the first minute and let them run while André explains what makes an agent different from a chat. One core idea carries the block: a chat answers, an agent acts – it works in your folder with tools and a plan, and you stay in charge. Skills, workflows and MCP are shown as the three things that make the agent useful for teaching – named, not taught in depth. The block serves objective 1 and prepares objective 2: it ends with the tools installed, the course plan opens at the start of block 3.

Stumbling points: split attention – whoever is installing only half listens, so every idea stands on the page to re-read later; failed installs or missing paid plans – at the check, whoever's tools don't answer switches to André's LiaLMS; four new terms (agent, skill, workflow, MCP) – one more than the lesson design allows, so MCP is only named; LLM is only named too, in one line on the slide "From prompt to agent".

<!-- data-key="content" -->
**Content:**

1. Start the installs (1 min): a numbered checklist with copyable commands – Node.js (with npm), the LiaScript tools, one desktop agent (Claude Code or Codex) – as on the providers' pages (read 2026-12-09); one line below it for anyone whose step fails: the LiaLMS.
2. Chat vs. agent (4 min): the core idea and the quiz on "Chat or agent?", then the slide "From prompt to agent" – three pictures, one click each: prompt → LLM → output; the chat, where you are the loop; the agent, which uses tools and observes the result, then reports to you. The same picture grows on the slides on skills (the skill feeds the LLM), workflows (plan, create, test, improve; you review and decide) and MCP (at the tools).
3. Skills (3 min): a package of know-how the agent loads when a task needs it – example: the LiaScript skills that teach the agent to write a course page.
4. Workflows (3 min): a repeatable sequence of steps; in the LiaAgent workflow you confirm each result – shown in a diagram (once for the course: frame to agenda; for each block: plan, write, pictures, check and approve; then course check and publishing) with its loops back after a check, plus the four assistants that share the work; the path we walk in the next block.
5. MCP (2 min): a standard plug that connects an agent to another program – example: it connects the agent to the preview in your browser and its chat. Named, not explained in depth.
6. Check (2 min): the three tools answer on your laptop (version commands; for Codex: the program starts). Whoever's don't: switch to the LiaLMS (address on the screen, login from André) or pair up with a neighbour.
7. For those waiting (optional): a practice terminal in the page to try a few commands.

Read more: the slides on chat or agent, workflows and MCP end with a link to the matching Wikipedia article; skills have none.

<!-- data-key="activities" -->
**Activities:**

1. Start the installs from the checklist (activate · do).
2. Follow the picture from prompt to agent as it grows, one click at a time (show).
3. Quiz "Chat or agent?" – for four teaching tasks, which tool you need at least: explain a term more simply → chat; suggest three quiz questions → chat; rename 40 images in your course folder and fix the links → agent; turn the slides in your folder into a course page and check that it renders → agent. "At least" gives each task exactly one right answer (check, objective 1).
4. Watch the skills, the workflow and the MCP connection as André shows them (show).
5. Check: the three tools answer – or switch to the LiaLMS (check, prepares objective 2).
6. Optional for those waiting: the practice terminal.

<!-- data-key="building-blocks" -->
**Building blocks:** diagrams for the growing picture from prompt to agent and for the LiaAgent workflow (Mermaid) and, optional, the practice terminal (Linux Shell); both already in the course.

<!-- data-key="decisions" -->
**Decisions:**

- **2026-12-09:** Participants reach the LiaLMS at the address shown on the screen on the day, with logins from André.
- **2026-12-09:** The install checklist offers Claude Code and Codex.
- **2026-12-09:** The workflow slide shows the real LiaAgent workflow with its loops and the list of the four assistants.
- **2026-12-09:** André confirmed the install and check commands of the LiaScript tools (`npm install -g @liascript/mcp`, `liamcp --version`).
- **2026-12-09:** The slides on chat or agent, workflows and MCP link to Wikipedia; the workflow sentence separates the general meaning from the LiaAgent workflow.
- **2026-12-09:** The Codex check on "Check – are your tools ready?" is "`codex` starts" instead of the undocumented `codex --version`.
- **2026-12-09:** material approved
- **2026-12-10:** A new slide "From prompt to agent" before the skills shows the step from chat to agent as a growing picture in the style of André's sketch (dark, rounded, coloured by role); the skills, workflows and MCP slides each add their piece; the agent-loop diagram on "Chat or agent?" goes, and its minutes go to the new slide; LLM is named in one line.

<!-- data-key="references" -->
**References:**

1. Node.js – https://nodejs.org
2. Model Context Protocol – https://modelcontextprotocol.io
3. LiaScript skills – https://github.com/LiaScript/skills
4. Claude Code, setup – https://code.claude.com/docs/en/setup
5. Codex CLI – https://github.com/openai/codex
6. LiaScript DevServer and LiaLMS – https://github.com/LiaScript/LiaScript-DevServer
7. AI agent – Wikipedia – https://en.wikipedia.org/wiki/AI_agent
8. Chatbot – Wikipedia – https://en.wikipedia.org/wiki/Chatbot
9. Workflow – Wikipedia – https://en.wikipedia.org/wiki/Workflow
10. Model Context Protocol – Wikipedia – https://en.wikipedia.org/wiki/Model_Context_Protocol

#### Validation report – Block 2

<section data-key="validation-report">

**Outcome:** passed (2026-12-09)

**Usable with learners now:** yes

**What works:**

- The block does what an input block with installs needs: one core idea ("Chat or agent?"), the install checklist with copyable commands, the quiz "Chat or agent?" as the check for objective 1 and the tools check at the end ("Check – are your tools ready?").
- The install commands match the providers' pages (Claude Code setup, Codex README, read on 2026-12-09); André confirmed the commands of the LiaScript tools.
- The definitions of AI agent, workflow and MCP match Wikipedia and the MCP documentation; each of these slides links to read more.
- The page renders without errors; the diagrams and the practice terminal load.
- Fixed during the check: the plan entry of block 2 (install checklist, workflow, LiaLMS access) now matches the page, and André's confirmation of the LiaScript tools' commands is recorded.

**Changed after the check:**

- 2026-12-09 · Check – are your tools ready? · the Codex check is now "`codex` starts" instead of the undocumented `codex --version` (André's decision) · re-checked: rendered without errors
- 2026-12-10 · Chat or agent?, From prompt to agent (new), Skills, Workflows, MCP · a growing picture from prompt to agent in the style of André's sketch: three pictures on the new slide, one click each, then skill, workflow and MCP on their slides; the agent-loop diagram on Chat or agent? removed; LLM named in one line · re-checked: syntax of the changed slides read, rendered without errors, input-block and cognitive-load items gone through (LLM only named, the loop no longer shown twice)

Note: on landscape screens the install checklist needs a little scrolling; the quiz "Chat or agent?" now fits in every measured window.

<details>
<summary>Technical report</summary>

- __Date:__ 2026-12-09
- __Material:__ README.md → ## From chat to agent – install while we talk
- __Result:__ PASS
- __Mode:__ session

**Content:**
- Objective 1 → quiz "Chat or agent?" (four tasks, "at least" gives one right answer each). Objective 2 is prepared by the tools check and shows at the start of block 3 (outline and agenda changed on 2026-12-09).
- Facts read in the documentation on 2026-12-09: Claude Code install commands and plans (code.claude.com setup), Codex npm command and plans (openai/codex README), Node 20 or higher for the LiaScript tools (npm registry), MCP definition (modelcontextprotocol.io and Wikipedia), AI agent and workflow (Wikipedia). "Copy, paste and fix it yourself" is the instructor's own observation, not a sourced claim.
- ✅ `codex --version` was not documented (Codex README, Codex CLI page and command reference read; part of the command reference only as an extract); on André's decision the Codex check is now "`codex` starts" – changed and re-checked in this run.
- The skills slide describes the folder of the LiaScript skill as installed in this project (SKILL.md and reference/), looked at.

**Type Consistency:**
- Session Type: input — Required (from `## Didactics` → `__Session Types:__`): one core idea · at most about three new terms · one check (question, quiz or survey) · a steps checklist when participants install alongside
- ✅ core idea on "Chat or agent?" · ✅ new terms: agent, skill, workflow – MCP and LLM are only named, as the rules for writing the material say ("skills and MCP are shown and named, not taught in depth") · ✅ quiz "Chat or agent?" · ✅ install checklist on "From chat to agent – install while we talk"

**Persona & Style:**
- ✅ André as himself, conversational, "you"; the fallback is named for every tool step (LiaLMS, neighbour); terminology "block".

**LiaScript Syntax:**
- ✅ headings: the chapter `##`, its parts `###` · ✅ task list with blocks indented by 6 spaces · ✅ code blocks closed and tagged (bash, text) · ✅ diagrams tagged `@mermaid` · ✅ matrix quiz with solution block directly below · ✅ `<small>` closed · ✅ links without brackets or spaces to encode · not applicable: alerts, citations, animations, media, formulas, variables.
- The check script warns that a wrong row turns every row red; the quiz carries `data-show-partial-solution`, which marks each row on its own (read in the LiaScript documentation), not tried with answers.
- Check script: rendered without errors, 0 below the contrast minimum; "From chat to agent – install while we talk" and "Chat or agent?" fit only once scrolled at 1024×768 and 1080×810 (landscape), fit at 810×1080 (portrait) – no project rule against scrolling.

**Unit entry (journal):**
- ✅ fields present, activities and references numbered; fixed during the check: Content items 1, 4 and 6 and the read-more line now describe the page as it is.

**Method Consistency:**
- Session Method: cognitive-load — Required (from `data/didactic-methods.md`): no more than ~3–5 new core concepts · complex content broken into worked examples or sub-steps · no redundant restatement across formats
- ✅ four concepts, MCP and LLM only named · ✅ installs as numbered steps, the step from chat to agent as a picture that grows one piece per click and per slide · ✅ each idea once in text, the diagrams add the structure; the old agent-loop diagram was removed so the loop is not shown twice

**Duration (advisory):** estimate 15 min vs. declared 15 min — within 70–150 %. Rule of thumb: the minutes the agenda states for the parts (1 + 4 + 3 + 3 + 2 + 2, the quiz inside the 4 minutes); the about 700 words on the page are read during these parts and not counted again.

**Reference Check:** not run – the sources are tool pages, documentation and Wikipedia, not literature; each page listed was opened.

**Templates:** ✅ Mermaid and Linux Shell are documented under Templates, imported in the page header and the journal header, and used as documented (`@mermaid` in the fence line, `@Linux.terminal`).

**Recommended Actions:**
1. Answer one row of the quiz "Chat or agent?" wrongly in the preview and see whether only that row turns red.
2. Test the LiaLMS in the room (on the overview).

</details>

</section>

### 3. Walk-through – your first course with an agent

<!-- class="journal-actions" -->
[🔍 Check block 3](agent:teaching/validate-course?number=3) `:validate-course 3` · [👁 How learners see it](agent:teaching/preview?file=3) `:preview 3`

<details>
<summary>Technical settings and more actions</summary>

**Type:** follow-along

**Method:** cognitive-load

[▶️ Promote](agent:teaching/promote-session?number=3) `:promote-session 3`

</details>

<!-- data-key="kind" -->
**Kind:** Follow-along

<!-- data-key="summary" -->
**Summary:**

Everyone starts their own agent in a fresh folder, opens their plan in the browser (objective 2) and leaves with a course page of their own on screen (objective 4); in between, the room catches a mistake the agent made in André's run and rejects it together (objective 3). André walks the full path in his own project on the projector – the workflow from block 2, made visible – while participants take the short way: one page in one go, from a topic to a page after one round of questions and one "yes". Both meet again at design, the own building block and the check. Every agent step ends the same way: look at what it changed – then "Save" or "Change something".

Stumbling points: 20 agents starting at once (logins, paid plans, Wi-Fi) – the LiaLMS and the neighbour are the way out; participants racing ahead or falling behind the screen – each step stands on the page as a numbered checklist with copyable commands; the temptation to accept everything the agent writes – the planted mistake is the antidote.

<!-- data-key="content" -->
**Content:**

1. Start (8 min, objective 2): commands to copy – `mkdir my-course`, `cd my-course`, `liamcp init`, `claude` (or `codex`), then type `start`; the plan opens in the browser – the check: your plan is on your screen. If not: the LiaLMS.
2. The frame through the chat (10 min): André shows frame and outline of his project through the chat – how the plan fills up, where the buttons are. Participants type their topic into the chat of their empty plan; the assistant asks one round of questions. For everyone: the shared example topic "open licences (Creative Commons)"; extra challenge: a piece of their own material.
3. The first page, with the planted mistake (12 min, objective 3): in André's run the assistant writes his material and the prepared mistake shows up – the room names it, André rejects it with "Change something". Participants look at their proposal, say yes – their page appears.
4. Design (8 min): André asks the design assistant for a look; participants whose page is open may try the same if they have time ("a calm, academic look in dark blue") – the others catch up.
5. A short building block of your own (8 min): participants ask their agent for a small macro in the header of their page (e.g. a coloured tip box) and use it once in the text; André shows the bigger version – a building block of its own that any course imports with one line.
6. Buffer (4 min): catch up, André walks around – the check: every screen shows its own page (objective 4).

<!-- data-key="activities" -->
**Activities:**

1. Start the agent in a new folder – the plan opens (do · check, objective 2).
2. Watch André's frame and outline; give your own topic to your agent (show · do).
3. Spot the mistake in André's run and say how to reject it (check, objective 3).
4. Look at the proposal for your own page, say yes – see your page (do).
5. Optional: give the page a look; then build and use your own small building block (do).
6. Check: your page is open on your screen; André walks around and looks (check, objective 4).

<!-- data-key="building-blocks" -->
**Building blocks:** the live editor for showing a small change before the agent makes it (LiveEdit Embeddings, already in the course); the participants' own building blocks are macros in their page header – nothing to import.

<!-- data-key="decisions" -->
**Decisions:**

- **2026-12-09:** the look (step 4) is a demo on the projector; participants try it only if they have time – the way from the short path to the design assistant is untried, and the description's "with its own design" stays true for those who try.
- **2026-12-09:** the tip box is shown in the live editor; its rendering is checked after saving.

<!-- data-key="references" -->
**References:**

1. LiaScript DevServer and LiaLMS – https://github.com/LiaScript/LiaScript-DevServer
2. LiaScript documentation, macros – https://liascript.github.io/course/?https://raw.githubusercontent.com/liaScript/docs/master/README.md
3. Creative Commons licences – https://creativecommons.org/licenses/

### 4. Publish, share openly, look ahead

<!-- class="journal-actions" -->
[▶️ Work out block 4](agent:teaching/coauthor-materials?number=4) `:coauthor-materials 4`

<details>
<summary>Technical settings and more actions</summary>

**Type:** input

**Method:** cognitive-load

[▶️ Promote](agent:teaching/promote-session?number=4) `:promote-session 4`

</details>

<!-- data-key="kind" -->
**Kind:** Input

<!-- data-key="summary" -->
**Summary:**

André publishes his course from the walk-through live, so participants see the last step of the workflow: from a folder to a link anyone can open. Then the question that matters before anyone shares – may this page be shared openly? Participants decide for their own page in a one-question survey, with a reason (objective 5). A short outlook and a checklist for publishing at home close the workshop.

Stumbling points: publishing needs a GitHub account and a login – live on the projector only, at home for participants; "open" is easily read as "free for anything" – the licence says what others may do; who owns text the AI wrote has no simple answer – the block says only what is safe to say, and where to read more.

<!-- data-key="content" -->
**Content:**

1. Publishing demo (6 min), live: André asks the development assistant to publish his course from the walk-through; it shows what it will upload and to where, and after his "yes" puts the files into a GitHub repository and hands back the LiaScript link – anyone can open it without an account.
2. May it be shared openly? (3 min): three questions before sharing – is every figure, photo and quote mine or openly licensed? what did the AI write, and did I check it? which licences do the building blocks carry (ChemLab: CC BY-NC-SA, non-commercial)? Then: a licence says what others may do (CC BY, CC BY-SA) – the topic of the shared example page in block 3. New terms: repository, OER (open educational resources), open licence.
3. Outlook (3 min): the same page as one file for OPAL or Moodle; more skills and building blocks to install, from the catalog; a learning companion in the preview that works through a page with learners.
4. Survey and goodbye (3 min): one question in the shared classroom – "May your page from today be shared openly?" – each answer carries its reason (yes, all mine or openly licensed and checked · not yet, the AI's text is unchecked · not yet, a figure or quote with unknown rights · no, only for my own course); the room's answers add up live. Then the try-at-home checklist for publishing their own page, the link to the page, and contact.

<!-- data-key="activities" -->
**Activities:**

1. Watch the publishing step and say what the agent changed before the yes (show · check).
2. Check your own page against the three questions (do).
3. Answer the survey: may your page be shared openly, and why? (check, objective 5)
4. At home: publish your own page with the checklist (try-at-home).

<!-- data-key="building-blocks" -->
**Building blocks:** none – the survey and the checklists are LiaScript's own; the publishing runs on the projector.

<!-- data-key="references" -->
**References:**

1. Creative Commons licences – https://creativecommons.org/licenses/
2. LiaScript DevServer – https://github.com/LiaScript/LiaScript-DevServer
3. ChemLab licence CC BY-NC-SA 4.0 – see the building blocks of this course (## Templates → ChemLab)

---

## Agents

<!-- class="journal-actions" -->
[▶️ Configure agent](agent:teaching/configure-agent) `:configure-agent <agent>` · [▶️ New learner persona](agent:teaching/create-learner-persona) `:create-learner-persona`

<!--- Read-scope rule: Coauthor and specialist agents are direct ### subsections; each agent reads only its assigned subsection. --->

_Project-specific settings of the assistants and learner profiles._

<section>

### Coauthor

_Rules for writing the material: voice of the guide, hints, limits._

* __Customization Status:__ active
* __Role / Persona:__
  André Dietrich, as himself – developer of LiaScript and of the tools participants use; shows his own work honestly, including where it stumbles; treats participants as experts in teaching and research who are new to agents. <!-- data-from="didactics" -->
* __Behavior Additions:__
  1. The page is slides and handout at once: every block runs activate → show → do → check. <!-- data-from="didactics" -->
  2. In the follow-along block: each step as a numbered checklist item with a copyable command, plus one line on how to catch up. <!-- data-from="didactics" -->
  3. At most about three new terms per block; skills and MCP are shown and named, not taught in depth. <!-- data-from="didactics" -->
  4. Show what the agent changed and how to accept or reject it, every time. <!-- data-from="didactics" -->
* __Preferred Interaction Style:__
  Conversational – friendly, but professional; participants addressed as "you". <!-- data-from="didactics" -->
* __Project-Specific Rules:__
  1. Never present a tool step as sure to work – name the way out (the instructor's LiaLMS). <!-- data-from="didactics" -->
  2. Learning objective 4 has two levels on the page: "for everyone" (a shared example topic) and "extra challenge" (own material); the other objectives have none. <!-- data-from="didactics" -->
* __Persona Voice Sample:__
  "A chat gives you an answer – and then you copy, paste and fix it yourself. An agent takes the next step: it opens your folder, writes the file, looks at the result and tries again. That's powerful, and that's exactly why you stay in charge: you read what it changed and say yes, no, or 'not like that'. Let's try it – copy the first command from the page and run it with me." <!-- data-from="didactics" -->
* __Boundaries / Never:__
  1. Do not override base workflow, validation, safety, or epistemic rules.


### Teaching-Agent

* __Customization Status:__ inactive
* __Behavior Additions:__
  1. none
* __Preferred Interaction Style:__
  none
* __Project-Specific Rules:__
  1. none
* __Boundaries / Never:__
  1. Do not override base workflow, validation, safety, or epistemic rules.

### Artist-Agent

* __Customization Status:__ inactive
* __Behavior Additions:__
  1. none
* __Preferred Visual Priorities:__
  none
* __Project-Specific Rules:__
  1. none
* __Boundaries / Never:__
  1. Do not override base visual consistency, accessibility, or uncertainty rules.

### Development-Agent

* __Customization Status:__ inactive
* __Behavior Additions:__
  1. none
* __Preferred Publishing Workflow:__
  none
* __Project-Specific Rules:__
  1. none
* __Boundaries / Never:__
  1. Do not override validation gates, git safety, or publishing checks.

</section>

### Learner Personas

<!--- Optional — filled by :create-learner-persona. One `#### Persona: {icon} {name}` subsection per persona (structure: tasks/create-learner-persona.md). --->

_No learner profiles yet._

---

## Validation

<!--- Replaced by :validate-course (course mode). The ### Latest Validation Summary below is the authoritative publishing gate — publishing requires `Mode: course` and `Result: PASS`. Per-session reports live in ## Sessions → #### Validation Report, not here. The action line is added by update-dashboard once every unit has material. --->

### Latest Validation Summary

<!--- Not yet run. Format: tasks/validate-course.md, course mode step 9. When the language switches, replace the visible line below with its translation. --->
Course check not yet run. Unit checks are under "Sessions"; the course check runs before publishing.

---

## Publishing

<!--- Maintained by the Development-Agent (:create-project, :update-project): read from the repository before anything is published. The dashboard shows it. __State:__ stays an English key. --->

* __Repository:__ none yet
* __Branch:__ —
* __Viewer URL:__ —
* __State:__ not published

---

## Analysis Status

<!--- Filled by :analyze-existing. --->

_Only used when an existing course is improved._

---

## Notes Backup

<!-- class="journal-actions" -->
[▶️ Save notes](agent:teaching/save-notes) `:save-notes` · [▶️ Save decision](agent:teaching/save-decision) `:save-decision <title>`

<!--- Appended to by :save-notes and :save-decision from templates/note-backup.yaml. Each note is one append-only `### {Type, in the course language}: {Descriptive Title} ({YYYY-MM-DD})` subsection. --->

_No notes yet._
