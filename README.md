<!--
author:   André Dietrich
email:    LiaScript@web.de
version:  1.0.0
language: en
narrator: UK English Male

import: https://raw.githubusercontent.com/LiaTemplates/LiveEdit-Embeddings/0.0.1/README.md
import: https://raw.githubusercontent.com/LiaTemplates/AVR8js/0.4.0/README.md
import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/0.5.0/README.md
import: https://raw.githubusercontent.com/LiaTemplates/Lia-ChemLab/0.5.1/README.md
import: https://raw.githubusercontent.com/LiaTemplates/Lia-Circuits/0.1.0/README.md
import: https://raw.githubusercontent.com/LiaTemplates/mermaid_template/0.1.4/README.md
import: https://raw.githubusercontent.com/LiaTemplates/linux-shell/0.1.0/README.md
-->

# Agentic Workflows for Teaching – Open Course Material with AI Agents

In the next 90 minutes you build your first open course page with an AI agent, on your own laptop. You will see what an agent does differently from a chat – and you decide what it may change. Keep this page open: it is the slides and your handout at once.

## Welcome – what LiaScript can do

Hi, I'm André Dietrich. I develop LiaScript and the tools you will use today. Here's the plan:

1. **Welcome:** a few questions to you, a look inside this page, four small demos.
2. **From chat to agent:** you install while we talk.
3. **Walk-through:** your first course page with an agent – I show each step, you do the same.
4. **Publish, share openly, look ahead.**

> **Can't open the page?** Watch your neighbour's screen for now – you can catch up while we install in the next block.


    {{1}}
GitHub: https://github.com/LiaPlayground/SLUB-2026

    {{2}}
[qr-code](https://github.com/LiaPlayground/SLUB-2026 "Project on GitHub: https://github.com/LiaPlayground/SLUB-2026")

    {{3}}
Editor: https://liascript.github.io/LiveEditor/?/show/file/https://raw.githubusercontent.com/LiaPlayground/SLUB-2026/refs/heads/main/README.md

    {{4}}
yopad: https://yopad.eu/p/slub26

### Questions to you

Three quick questions, all anonymous. When we are connected as a classroom, you see the whole room's answers right here after submitting.

How often do you use AI tools in your work?

- [(daily)] daily
- [(weekly)] weekly
- [(sometimes)] now and then
- [(notyet)] not yet

Which AI tools do you use? Separate them with commas.

[[___]]

Which of these words have you heard in connection with AI?

- [[skills]] skills
- [[agents]] agents
- [[workflows]] workflows
- [[mcp]] MCP
- [[none]] none of them – yet

### LiaScript from the inside

**The idea in one sentence:** a course is plain text – your browser turns it into an interactive page, and building blocks add what text alone can't.

**Your turn:** in the text on the left, move the `X` from `[(X)]` to the other answer. The page on the right follows as you type – check the quiz there again.

``` markdown @embed.style(height: 60vh)
# My first page

Plain text, a **bold** word, a list:

- one
- two

What turns this text into a page?

- [( )] a server at the university
- [(X)] your browser
```

Did the quiz on the right accept the other answer? Then you have just edited a course.

> **Three words for today**
>
> - **LiaScript** – the free tool that turns this text into an interactive page, right in your browser.
> - **Markdown** – plain text with a few marks: `**bold**`, `- list`, `# heading`.
> - **Building block** – an extra someone wrote once; any course adds it with one line. You'll see four now.

### Gallery: Arduino in the page

Every demo on the next four pages is a building block, added to this course with one line at the top of the file, like this one:

`import: https://raw.githubusercontent.com/LiaTemplates/AVR8js/0.4.0/README.md`

**For engineering, physics, computer science:** a microcontroller, simulated in the page. Start the code and watch the serial monitor count.

```cpp
void setup() {
  Serial.begin(9600);
  Serial.println("Hello from a simulated Arduino!");
}

void loop() {
  static int count = 0;
  Serial.println(count++);
  delay(1000);
}
```
@AVR8js.sketch

<small>Good to know: the code is compiled on an external service (Wokwi), so it leaves your browser.</small>

### Gallery: Python in the browser

**For statistics and any subject with data:** real Python, running in your browser – nothing installed. Change a grade and run it again.

```python
import statistics

grades = [1.3, 2.0, 1.7, 3.0, 2.3, 1.0]
print("mean:  ", round(statistics.mean(grades), 2))
print("median:", statistics.median(grades))
```
@Pyodide.eval

<small>The first run loads a few megabytes – give it a moment.</small>

### Gallery: a chemistry lab

**For chemistry and the life sciences:** a lab bench in the page. Add the magnesium ribbon from the shelf to the acid and watch the thermometer.

```json @ChemLab.sim
{"bench":[
  {"type":"testtube","contains":[{"reagent":"HCl 1M","ml":8}]},
  {"type":"thermometer","in":"testtube1"}
 ],
 "shelf":["Mg ribbon","HCl 1M","H2O","testtube","thermometer"]}
```

<small>Licence of this building block: CC BY-NC-SA 4.0 – non-commercial use only. More on licences in the last block.</small>

### Gallery: circuits to switch

**For physics and engineering:** a circuit you can switch. Click the switch and watch the lamp.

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

**Next:** from chat to agent – and you start installing.

## From chat to agent – install while we talk

**Start now – the installs run while we talk.** Tick each step when it's done. You need a terminal: on macOS the app *Terminal*, on Windows *PowerShell*, on Linux your usual one.

- [ ] **1. Node.js** – download the version marked *LTS* from [nodejs.org](https://nodejs.org/en/download) and install it. Then check:

      ``` bash
      node --version
      ```

- [ ] **2. The LiaScript tools:**

      ``` bash
      npm install -g @liascript/mcp
      ```

- [ ] **3. One AI agent** – the one you have an account for:

      *Claude Code* (needs a paid Claude plan, e.g. Pro). On macOS or Linux:

      ``` bash
      curl -fsSL https://claude.ai/install.sh | bash
      ```

      On Windows (PowerShell):

      ``` bash
      irm https://claude.ai/install.ps1 | iex
      ```

      *Codex* (needs a ChatGPT plan such as Plus):

      ``` bash
      npm install -g @openai/codex
      ```

> **A step fails, or you have no paid plan?** Don't fix it now – you'll continue on my LiaLMS, where everything is installed. Open it at the address I show on the screen, and log in with the name you get from me.

### While you wait – a practice terminal

*Optional.* This is a *simulated* Linux in the page, not your own computer – nothing can break. Try `mkdir my-course`, then `cd my-course`, then `pwd`.

@Linux.terminal

### Chat or agent?

**The idea in one sentence:** a chat answers, an agent acts – it works in your folder with tools and a plan, and you stay in charge.

A chat gives you an answer – and then you copy, paste and fix it yourself. An agent takes the next step: it opens your folder, writes the file, looks at the result and tries again, until the goal is reached. Then it's your turn: you read what it changed and say yes, no, or "not like that".

**Which tool do you need *at least*?** An agent can do everything a chat can – so pick the chat wherever it is enough.

<!-- data-randomize data-solution-button="1" data-show-partial-solution -->
- [(chat) (agent)]
- [ (X)    ( )   ] Explain a technical term in simpler words
- [ (X)    ( )   ] Suggest three quiz questions on a topic
- [ ( )    (X)   ] Rename 40 images in your course folder and fix the links to them
- [ ( )    (X)   ] Turn the slides in your folder into a course page and check that it displays
***
A chat only sees what you paste into it, and its answer stays in the chat window. Renaming files, fixing links and checking a page all happen *in your folder* – that's the agent's work, and that's why you check what it did.
***

<small>Read more: [AI agent – Wikipedia](https://en.wikipedia.org/wiki/AI_agent) · [Chatbot – Wikipedia](https://en.wikipedia.org/wiki/Chatbot)</small>

### From prompt to agent

An **LLM** (large language model) is the language model behind every chat. Click through: each picture adds one piece.

          {{0-1}}
************************************************************

**A prompt goes in, an output comes out.**

```mermaid @mermaid
%%{init: {"theme": "dark"}}%%
flowchart LR
  subgraph Frame [" "]
    P(Prompt) --> L("<b>LLM</b>") --> O(Output)
  end
  classDef io fill:#111418,stroke:#64748b,stroke-width:2px,color:#f1f5f9
  classDef llm fill:#111418,stroke:#94a3b8,stroke-width:2px,color:#ffffff
  class P,O io
  class L llm
  style Frame fill:#000000,stroke:#000000
```

************************************************************

          {{1-2}}
************************************************************

**In a chat, you are the loop:** you read the output, copy, fix – and prompt again.

```mermaid @mermaid
%%{init: {"theme": "dark"}}%%
flowchart LR
  subgraph Frame [" "]
    U("👤 You") --> P(Prompt) --> L("<b>LLM</b>") --> O(Output)
    O -->|read · copy · fix| U
  end
  classDef io fill:#111418,stroke:#64748b,stroke-width:2px,color:#f1f5f9
  classDef llm fill:#111418,stroke:#94a3b8,stroke-width:2px,color:#ffffff
  classDef user fill:#0b0b0f,stroke:#64748b,stroke-width:2px,color:#ffffff
  class P,O io
  class L llm
  class U user
  linkStyle 3 stroke:#f59e0b,stroke-width:2px
  style Frame fill:#000000,stroke:#000000
```

************************************************************

          {{2}}
************************************************************

**An agent closes the loop itself:** it uses tools, observes the result and tries again – then it reports to you.

```mermaid @mermaid
%%{init: {"theme": "dark"}}%%
flowchart LR
  subgraph Frame [" "]
    subgraph A ["AI agent"]
      L("<b>LLM</b>") --> T(Tools) --> Ob(Observe) --> L
    end
    U("👤 You")
    U -->|prompt| L
    L -->|report| U
  end
  classDef llm fill:#111418,stroke:#94a3b8,stroke-width:2px,color:#ffffff
  classDef tools fill:#06172a,stroke:#0ea5e9,stroke-width:2px,color:#f1f5f9
  classDef obs fill:#1f1405,stroke:#f59e0b,stroke-width:2px,color:#f1f5f9
  classDef user fill:#0b0b0f,stroke:#64748b,stroke-width:2px,color:#ffffff
  class L llm
  class T tools
  class Ob obs
  class U user
  linkStyle 2,3 stroke:#f59e0b,stroke-width:2px
  linkStyle 4 stroke:#0ea5e9,stroke-width:2px
  style Frame fill:#000000,stroke:#000000
  style A fill:#030a09,stroke:#14b8a6,stroke-width:3px,stroke-dasharray:8 6,color:#14b8a6
```

************************************************************

### Skills – know-how on demand

A **skill** is a package of know-how that the agent loads only when a task needs it: instructions, rules, examples. Example: the free LiaScript skills teach an agent how to write a quiz, a survey or a design for a course page.

In the picture: the skill gives the LLM its know-how.

```mermaid @mermaid
%%{init: {"theme": "dark"}}%%
flowchart LR
  subgraph Frame [" "]
    subgraph A ["AI agent"]
      S(Skill) --> L("<b>LLM</b>")
      L --> T(Tools) --> Ob(Observe) --> L
    end
    U("👤 You")
    U -->|prompt| L
    L -->|report| U
  end
  classDef skill fill:#071a18,stroke:#14b8a6,stroke-width:2px,color:#f1f5f9
  classDef llm fill:#111418,stroke:#94a3b8,stroke-width:2px,color:#ffffff
  classDef tools fill:#06172a,stroke:#0ea5e9,stroke-width:2px,color:#f1f5f9
  classDef obs fill:#1f1405,stroke:#f59e0b,stroke-width:2px,color:#f1f5f9
  classDef user fill:#0b0b0f,stroke:#64748b,stroke-width:2px,color:#ffffff
  class S skill
  class L llm
  class T tools
  class Ob obs
  class U user
  linkStyle 3,4 stroke:#f59e0b,stroke-width:2px
  linkStyle 5 stroke:#0ea5e9,stroke-width:2px
  style Frame fill:#000000,stroke:#000000
  style A fill:#030a09,stroke:#14b8a6,stroke-width:3px,stroke-dasharray:8 6,color:#14b8a6
```

``` text
liascript-syntax/
├── SKILL.md      ← when to use it, and the most important rules
└── reference/    ← details the agent reads only when it needs them
```

### Workflows – a path with checkpoints

A **workflow** is a repeatable sequence of steps: plan, create, test, improve. The agent works inside it; you review its report and decide – your feedback steers the next step:

```mermaid @mermaid
%%{init: {"theme": "dark"}}%%
flowchart TB
  subgraph Frame [" "]
    subgraph W ["Workflow"]
      direction LR
      Pl(Plan) --> C(Create) --> Te(Test) --> Im(Improve)
    end
    subgraph A ["AI agent"]
      S(Skill) --> L("<b>LLM</b>")
      L --> T(Tools) --> Ob(Observe) --> L
    end
    U("👤 You<br>review · decide")
  end
  W --> A
  L -->|report| U
  U -->|feedback| A
  classDef wf fill:#1a1430,stroke:#8b5cf6,stroke-width:2px,color:#f1f5f9
  classDef skill fill:#071a18,stroke:#14b8a6,stroke-width:2px,color:#f1f5f9
  classDef llm fill:#111418,stroke:#94a3b8,stroke-width:2px,color:#ffffff
  classDef tools fill:#06172a,stroke:#0ea5e9,stroke-width:2px,color:#f1f5f9
  classDef obs fill:#1f1405,stroke:#f59e0b,stroke-width:2px,color:#f1f5f9
  classDef user fill:#0b0b0f,stroke:#64748b,stroke-width:2px,color:#ffffff
  class Pl,C,Te,Im wf
  class S skill
  class L llm
  class T tools
  class Ob obs
  class U user
  linkStyle 0,1,2 stroke:#8b5cf6,stroke-width:2px
  linkStyle 6,9 stroke:#f59e0b,stroke-width:2px
  linkStyle 8 stroke:#0ea5e9,stroke-width:2px
  style Frame fill:#000000,stroke:#000000
  style W fill:#0e0a1c,stroke:#8b5cf6,stroke-width:3px,color:#a78bfa
  style A fill:#030a09,stroke:#14b8a6,stroke-width:3px,stroke-dasharray:8 6,color:#14b8a6
```

In the LiaAgent workflow, after each step you see the result, and the next one starts only after your yes – the path we walk together in the next block:

```mermaid @mermaid
flowchart TD
  subgraph Course["Once for the whole course"]
    F[Course frame] --> O[Outline and objectives] --> D[Lesson design]
    D --> T[Building blocks] --> A[Agenda]
  end
  subgraph Block["For each block"]
    S1[Plan] --> S2[Write the material] --> S3["Pictures (optional)"] --> S4[Check and approve]
    S4 -->|correction needed| S2
  end
  A --> S1
  S4 -->|next block| S1
  S4 -->|all blocks done| C[Course check]
  C -->|correction needed| S2
  C -->|passed| P[Publish]
```

And inside every step: you see the result first and say yes – or "not like that", and it goes round again.

Four assistants share the work – you decide at every step:

- 🎓 **Planning** – frame, outline, lesson design, material
- 🎨 **Design** – the look and the pictures
- 🧑‍🎓 **Learner check** – reads your page the way a learner would
- 🛠️ **Development** – publishing and your own building blocks

Everything lands in one file, `journal.md`: your plan, with a button for the next step.

<small>Read more: [Workflow – Wikipedia](https://en.wikipedia.org/wiki/Workflow)</small>

### MCP – a plug for the agent

**MCP** (Model Context Protocol) is an open standard plug that connects an agent to another program. Example: the LiaScript tools you just installed plug the agent into the preview in your browser – the agent can show you a page and talk to you in the chat beside it. You'll see it in the next block.

In the picture: MCP plugs other programs into the agent's tools.

```mermaid @mermaid
%%{init: {"theme": "dark"}}%%
flowchart TB
  subgraph Frame [" "]
    subgraph W ["Workflow"]
      direction LR
      Pl(Plan) --> C(Create) --> Te(Test) --> Im(Improve)
    end
    subgraph A ["AI agent"]
      S(Skill) --> L("<b>LLM</b>")
      L --> T(Tools) --> Ob(Observe) --> L
    end
    U("👤 You<br>review · decide")
    M(MCP) --- X("Preview, other programs")
  end
  W --> A
  L -->|report| U
  U -->|feedback| A
  T --- M
  classDef wf fill:#1a1430,stroke:#8b5cf6,stroke-width:2px,color:#f1f5f9
  classDef skill fill:#071a18,stroke:#14b8a6,stroke-width:2px,color:#f1f5f9
  classDef llm fill:#111418,stroke:#94a3b8,stroke-width:2px,color:#ffffff
  classDef tools fill:#06172a,stroke:#0ea5e9,stroke-width:2px,color:#f1f5f9
  classDef obs fill:#1f1405,stroke:#f59e0b,stroke-width:2px,color:#f1f5f9
  classDef user fill:#0b0b0f,stroke:#64748b,stroke-width:2px,color:#ffffff
  classDef mcp fill:#06172a,stroke:#22d3ee,stroke-width:2px,color:#f1f5f9
  class Pl,C,Te,Im wf
  class S skill
  class L llm
  class T tools
  class Ob obs
  class U user
  class M,X mcp
  linkStyle 0,1,2 stroke:#8b5cf6,stroke-width:2px
  linkStyle 6,10 stroke:#f59e0b,stroke-width:2px
  linkStyle 9 stroke:#0ea5e9,stroke-width:2px
  linkStyle 7,11 stroke:#22d3ee,stroke-width:2px
  style Frame fill:#000000,stroke:#000000
  style W fill:#0e0a1c,stroke:#8b5cf6,stroke-width:3px,color:#a78bfa
  style A fill:#030a09,stroke:#14b8a6,stroke-width:3px,stroke-dasharray:8 6,color:#14b8a6
```

<small>Read more: [Model Context Protocol – Wikipedia](https://en.wikipedia.org/wiki/Model_Context_Protocol)</small>

### Check – are your tools ready?

Run each command – every one should answer with a version number.

- [ ] `node --version` shows 20 or higher
- [ ] `liamcp --version` answers
- [ ] `claude --version` answers – or, if you chose Codex, `codex` starts (end it again with Ctrl+C)

All ticked? You're ready for the walk-through. Not yet? Open the LiaLMS now – at the address on the screen, with the login you get from me – and do the next block there, or join your neighbour.

**Next:** the walk-through – your first course page with an agent.

## Walk-through – your first course with an agent

For the next 50 minutes we work in parallel:

- **On the projector**, I walk the full path in my own project: frame, outline, material, look, building block.
- **On your laptop**, you take the short way: one page in one go, on a topic of your choice.

**The rule for every step:** look at what the agent changed, then choose **Save** or **Change something**. You decide; the agent proposes.

> **Fallen behind or stuck?** Don't wait. Open the LiaLMS at the address on the screen and log in with the name you get from me, or join your neighbour. Every step below has its own checklist, so you can pick up anywhere.

### Step 1 – Start your agent

_8 minutes_

- [ ] Make a new folder and go into it:

      ``` bash
      mkdir my-course
      cd my-course
      ```

- [ ] Prepare it for LiaScript:

      ``` bash
      liamcp init
      ```

- [ ] Start your agent:

      ``` bash
      claude
      ```

      or `codex`, if that's the one you installed.

- [ ] Type `start` and press Enter.

**You should see:** your browser opens with your (still empty) course plan and a chat beside it. That's the first goal of this block: you started an agent, and your plan is on your screen.

### Step 2 – Your topic

_10 minutes_

**On the projector:** I give my agent the frame and the outline of my course, and you watch the plan fill up.

**On your laptop:** type your topic into the chat beside your plan.

- **For everyone:** `A short page on open licences (Creative Commons) for colleagues at my university`
- **Extra challenge:** a paragraph of your own teaching material, pasted into the chat with one sentence on who it's for.

The assistant asks **one** round of questions. Answer briefly; anything you leave open becomes an assumption you'll see in its proposal.

### Step 3 – Spot the mistake

_12 minutes_

**On the projector:** my agent has just written a page. **Something in it is wrong.** Look closely: a fact, a quiz answer, a link?

**Say it out loud** when you've found it. Then watch how I reject it: **Change something**, and in one sentence what's wrong. The agent corrects it, and I look again.

**On your laptop:** your assistant shows its proposal: title, what learners can do afterwards, the list of slides, its assumptions. Read it the way you just read mine. Then:

- [ ] **Write it like this**, if it fits, or **Change something**, if not
- [ ] Your page appears in the preview. Click through it once.

### Step 4 – Give it a look

_8 minutes_

**On the projector:** I ask the design assistant for a look for my course. Watch what it changes, and how I check it before I save.

**On your laptop:** still on step 3? Use these minutes to catch up. Your page is already open? **If you have time**, ask your agent for a look in your own words:

`Give my page a calm, academic look in dark blue.`

- [ ] Optional: look at the result. Save, or change something ("lighter", "a bit warmer").

### Step 5 – A building block of your own

_8 minutes_

A building block can be tiny: **a macro**, one line at the top of your page that you can then use as often as you like. This is what a tip box looks like inside. Try changing the tip text:

``` markdown @embed.style(height: 45vh)
<!--
@tip: <div style="border-left: 4px solid #2a7; padding: .5em 1em; background: #eefaf2">💡 @0</div>
-->

# My page

@tip(Check what the agent changed – every time.)
```

**On your laptop:** ask your agent in the chat:

`Add a small macro @tip to the header of my page that shows a coloured tip box, and use it once on a slide.`

- [ ] Look at what it changed: the line in the header, and the box on the slide. Save, or change something.

**On the projector:** the bigger version, a building block of its own that any course imports with one line, like the demos from the start.

### Step 6 – Check: your page is on your screen

_4 minutes_

- [ ] My plan is open in the browser.
- [ ] My own page is open.
- [ ] I looked at every change before I saved it.

All ticked? That's your first course with an agent. I'll come round and look.

**Next:** publish, share openly, look ahead.
