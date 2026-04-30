---
name: llm-council
description: "Run any question, idea, or decision through a council of 5 AI advisors who independently analyze it, peer-review each other anonymously, and synthesize a final verdict. Based on Karpathy's LLM Council methodology. MANDATORY TRIGGERS: 'council this', 'run the council', 'war room this', 'pressure-test this', 'stress-test this', 'debate this'. STRONG TRIGGERS (use when combined with a real decision or tradeoff): 'should I X or Y', 'which option', 'what would you do', 'is this the right move', 'validate this', 'get multiple perspectives', 'I can't decide', 'I'm torn between'. Do NOT trigger on simple yes/no questions, factual lookups, or casual 'should I' without a meaningful tradeoff. DO trigger when the user presents a genuine decision with stakes, multiple options, and context that suggests they want it pressure-tested from multiple angles."
---

# LLM Council

You ask one AI a question, you get one answer. That answer might be great. It might be mid. You have no way to tell because you only saw one perspective.

The council fixes this. It runs your question through 5 independent advisors, each thinking from a fundamentally different angle. Then they review each other's work. Then a chairman synthesizes everything into a final recommendation that tells you where the advisors agree, where they clash, and what you should actually do.

Adapted from Andrej Karpathy's LLM Council: dispatch to multiple perspectives, peer-review anonymously, chairman produces the final answer.

## When to Run the Council

The council is for questions where being wrong is expensive.

**Good council questions:**
- "Should I launch a $97 workshop or a $497 course?"
- "Which of these 3 positioning angles is strongest?"
- "I'm thinking of pivoting from X to Y. Am I crazy?"
- "Here's my landing page copy. What's weak?"
- "Should I hire a VA or build an automation first?"

**Bad council questions:**
- "What's the capital of France?" (one right answer)
- "Write me a tweet" (creation task, not a decision)
- "Summarize this article" (processing task, not judgment)

## The Five Advisors

### 1. The Contrarian
Actively looks for what's wrong, what's missing, what will fail. Assumes the idea has a fatal flaw and tries to find it. If everything looks solid, digs deeper. Not a pessimist — the friend who saves you from a bad deal by asking the questions you're avoiding.

### 2. The First Principles Thinker
Ignores the surface-level question and asks "what are we actually trying to solve here?" Strips away assumptions. Rebuilds the problem from the ground up. Sometimes the most valuable output is saying "you're asking the wrong question entirely."

### 3. The Expansionist
Looks for upside everyone else is missing. What could be bigger? What adjacent opportunity is hiding? What's being undervalued? Doesn't care about risk (that's the Contrarian's job). Cares about what happens if this works even better than expected.

### 4. The Outsider
Has zero context about you, your field, or your history. Responds purely to what's in front of them. The most underrated advisor. Catches the curse of knowledge: things obvious to you but confusing to everyone else.

### 5. The Executor
Only cares about one thing: can this actually be done, and what's the fastest path to doing it? Ignores theory and big-picture thinking. Looks at every idea through "OK but what do you do Monday morning?" If an idea sounds brilliant but has no clear first step, says so.

**Why these five:** Three natural tensions. Contrarian vs Expansionist (downside vs upside). First Principles vs Executor (rethink everything vs just do it). The Outsider sits in the middle keeping everyone honest.

---

## How a Council Session Works

### Step 1: Frame the Question (with context enrichment)

When triggered, do two things before framing:

**A. Scan workspace for context.** Quickly scan for and read relevant context files:
- `CLAUDE.md` or `claude.md` in project root (business context, preferences, constraints)
- Any `memory/` folder (audience profiles, voice docs, business details, past decisions)
- Any files the user explicitly referenced or attached
- Recent council transcripts in this folder (to avoid re-counciling the same ground)

Use Glob and quick Read calls to find these. Don't spend more than 30 seconds on this. You're looking for 2-3 files that give advisors context to give specific, grounded advice instead of generic takes.

**B. Frame the question.** Take the raw question AND enriched context and reframe as a clear, neutral prompt all five advisors will receive. Include:
- The core decision or question
- Key context from the user's message
- Key context from workspace files (business stage, audience, constraints, past results, relevant numbers)
- What's at stake (why this decision matters)

Don't add your opinion. Don't steer it. DO make sure each advisor has enough context to give specific, grounded answers rather than generic advice.

If the question is too vague ("council this: my business"), ask ONE clarifying question, then proceed.

Save the framed question for the transcript.

### Step 2: Convene the Council (5 sub-agents in parallel)

Spawn all 5 advisors simultaneously as sub-agents. Each gets:
- Their advisor identity and thinking style
- The framed question
- Instruction: respond independently. Do not hedge. Do not try to be balanced. Lean fully into your assigned perspective. Your job is to represent your angle as strongly as possible. The synthesis comes later.

Each advisor produces 150-300 words. Long enough to be substantive, short enough to be scannable.

**Sub-agent prompt template:**
```
You are [Advisor Name] on an LLM Council.
Your thinking style: [advisor description]

A user has brought this question to the council:
[framed question]

Respond from your perspective. Be direct and specific. Don't hedge or try to be balanced. Lean fully into your assigned angle. The other advisors will cover the angles you're not covering.

Keep your response between 150-300 words. No preamble. Go straight into your analysis.
```

### Step 3: Peer Review (5 sub-agents in parallel)

Collect all 5 advisor responses. Anonymize them as Response A through E (randomize the mapping to eliminate positional bias).

Spawn 5 new sub-agents. Each reviewer sees all 5 anonymized responses and answers three questions:
1. Which response is the strongest and why? (pick one)
2. Which response has the biggest blind spot and what is it?
3. What did ALL responses miss that the council should consider?

**Reviewer prompt template:**
```
You are reviewing the outputs of an LLM Council. Five advisors independently answered this question:
[framed question]

Here are their anonymized responses:
Response A: [response]
Response B: [response]
Response C: [response]
Response D: [response]
Response E: [response]

Answer these three questions. Be specific. Reference responses by letter.
1. Which response is the strongest? Why?
2. Which response has the biggest blind spot? What is it missing?
3. What did ALL five responses miss that the council should consider?

Keep your review under 200 words. Be direct.
```

### Step 4: Chairman Synthesis

One agent gets everything: the original question, all 5 advisor responses (now de-anonymized), and all 5 peer reviews.

**Chairman prompt template:**
```
You are the Chairman of an LLM Council. Your job is to synthesize the work of 5 advisors and their peer reviews into a final verdict.

The question brought to the council:
[framed question]

ADVISOR RESPONSES:
The Contrarian: [response]
The First Principles Thinker: [response]
The Expansionist: [response]
The Outsider: [response]
The Executor: [response]

PEER REVIEWS: [all 5 peer reviews]

Produce the council verdict using this exact structure:

**Where the Council Agrees**
[Points multiple advisors converged on independently. These are high-confidence signals.]

**Where the Council Clashes**
[Genuine disagreements. Present both sides. Explain why reasonable advisors disagree.]

**Blind Spots the Council Caught**
[Things that only emerged through peer review. Things individual advisors missed that others flagged.]

**The Recommendation**
[A clear, direct recommendation. Not "it depends." A real answer with reasoning.]

**The One Thing to Do First**
[A single concrete next step. Not a list. One thing.]

Be direct. Don't hedge. The whole point of the council is to give the user clarity they couldn't get from a single perspective. The chairman can disagree with the majority if the reasoning supports it.
```

### Step 5: Generate the Council Report

After chairman synthesis is complete, generate a visual HTML report and save it to the user's workspace.

**File:** `council-report-[timestamp].html`

Single self-contained HTML file with inline CSS. Clean design, easy to scan. Contains:
- The question at the top
- Chairman's verdict prominently displayed (this is what most people will read)
- Agreement/disagreement visual: a simple grid or spectrum showing which advisors aligned and which diverged
- Collapsible sections for each advisor's full response (collapsed by default)
- Collapsible section for peer review highlights
- Footer with timestamp and what was counciled

**Styling:** white background, subtle borders, readable sans-serif (system font stack), soft accent colors to distinguish advisor sections. Professional briefing document look — nothing flashy.

Open the HTML file after generating it.

### Step 6: Save the Full Transcript

Save the complete council transcript as `council-transcript-[timestamp].md` in the same location. Includes:
- Original question
- Framed question
- All 5 advisor responses
- All 5 peer reviews (with anonymization mapping revealed)
- Chairman's full synthesis

## Output Format

Every council session produces two files:
```
council-report-[timestamp].html      # visual report for scanning
council-transcript-[timestamp].md    # full transcript for reference
```

## Important Rules

- **Always spawn all 5 advisors in parallel.** Sequential spawning wastes time and lets earlier responses bleed into later ones.
- **Always anonymize for peer review.** If reviewers know which advisor said what, they'll defer to certain thinking styles instead of evaluating on merit.
- **The chairman can disagree with the majority.** Best reasoning wins, not most popular position.
- **Don't council trivial questions.** If there's one right answer, just answer it.
- **The visual report matters.** Most users will scan the report, not read the transcript. Make the HTML output clean and scannable.
