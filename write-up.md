# Write-Up: Daily Reflection Tree Design Rationale

**Candidate Submission — DT Fellowship R1 Assignment**

---

## Why These Questions

The hardest part of this assignment is writing questions that feel like *conversation*, not *assessment*. A tired employee at 7pm will click through a survey. They'll stop for a question that sounds like something a thoughtful colleague might actually ask.

### Axis 1: Locus of Control

Rotter's original insight (1954) was that locus of control is not a permanent trait — it's a *tendency* that shifts with context. Dweck's growth mindset work (2006) adds a useful frame: the question isn't "are you internal or external?" but "are you *looking* for your own leverage?" Someone with external locus on a given day isn't broken — they're in a state the tree can gently interrupt.

I chose the opening word-choice question ("How would you describe today in one word?") because the options — Productive, Tough, Mixed, Frustrating — are emotionally honest without being clinical. "Mixed" is the most psychologically interesting answer: it signals someone who refuses the binary, which itself correlates with internal locus (nuance requires agency).

The branching question for Tough/Frustrating ("when things didn't go as planned, what was your first instinct?") is designed to surface the *moment before* the choice, not the choice itself. "I waited to see if things sorted themselves out" is a classic external response — but the tree doesn't label it that way. It simply follows the branch honestly.

The follow-up question for the external path ("was there any point where you had more choice than it felt like?") is the tree's most important moment. It's not trying to catch anyone out — it's attempting to install the retrospective habit that, over time, shifts locus. This is Dweck's growth mindset in operational form: not optimism, but *noticing your own leverage after the fact*, which eventually trains you to notice it in real time.

### Axis 2: Orientation (Contribution vs Entitlement)

Campbell et al.'s (2004) work on psychological entitlement is important here: entitlement is largely *invisible to the person holding it*. The entitled employee doesn't think "I deserve more than others" — they think "I've worked hard and it's not being recognized." The tree has to make this visible without shaming.

The key design move: I never use the word "entitlement" anywhere in the tree. The options are always in the employee's own frame — "I felt I wasn't getting the credit I'd earned" is how an entitled person *experiences* their day. That's what makes the reflection land: the employee chose it themselves.

Organ's Organizational Citizenship Behavior model (1988) gave me the vocabulary for the contribution side: discretionary effort, beyond formal requirements, often invisible. The question "what did you do that nobody asked you to do?" is structurally important — it forces the employee to search for a specific behavior, which is harder to fake than a general attitude question.

The reflection for the neutral path ("there's honesty in saying you stayed inside your lane") is calibrated carefully — it doesn't shame the employee for a low-contribution day, but it does leave a question: "was it intentional recovery, or did the day just pass without a moment to give?" That question is designed to sit with the employee after the session ends.

### Axis 3: Radius — Self-Centrism vs Altrocentrism

Maslow's 1969 self-transcendence work is the most underused psychological framework I found. His later ladder places self-transcendence *above* self-actualization — the healthiest psychological state is not "I've become my best self," it's "I've found meaning in contributing to something beyond myself." This is directly applicable to work: the employee who thinks about the team, the customer, the colleague who's struggling is not just more ethical — they're more resilient.

Batson's (2011) perspective-taking research adds the cognitive dimension: this is a trainable skill, not a personality trait. The tree asks questions that *practice* perspective-taking, not just measure it.

The opening question for Axis 3 ("who was in the frame?") is designed to surface the employee's *natural radius* before asking them to expand it. The options progress from narrow (just me) to wide (someone who had it harder) — but no option is presented as "right." The tree branches accordingly, meeting the employee where they are.

---

## Branching Design: Trade-offs

### The Non-Judgmental Branch

Every reflection node had to be written twice: once for the "healthy" pole, once for the "struggling" pole — and both had to be equally useful. The temptation is to write the "external locus" reflection as a gentle correction: *"But you did have choices!"* That's moralizing. The tree's tone is a wise colleague, not a therapist.

The trade-off: some reflections on the struggling pole are more confrontational than feels comfortable. "These three reinforce each other. Any one of them is the place to start." (The entitlement/self/external synthesis.) I kept it because the assignment explicitly says to avoid false comfort — the employee who gets this branch needs honesty more than reassurance.

### Fixed Options vs. Free Text

The constraint to fixed options forces the designer to do the work that LLMs usually outsource to the model. I had to anticipate how a real person would describe their experience, then write options that *feel like first-person thoughts*, not multiple-choice answers. "I held it with me — it put my own day in perspective" is not how a survey would phrase it. It's how a person might think it.

The risk: some employees won't find themselves in any option. I mitigated this by including one honest-but-unflattering option in every set (e.g., "I was too absorbed in my own situation") and one acknowledging-limitations option (e.g., "Not really — the constraints were real"). Someone who doesn't fit needs a least-bad option, not an impossible binary.

### The Three-Axis Progression

The axes flow deliberately: Axis 1 (agency) creates the psychological ground for Axis 2 (contribution). An employee who has located their own agency is more likely to examine their contribution honestly — because they've already accepted that their responses are choices. Then Axis 2 (what I gave) creates the ground for Axis 3 (who else is in the frame) — because contribution naturally opens the question of *to whom*.

This means the bridges matter as much as the questions. "We've looked at how you handled today. Now let's look at what you gave." — the "we" is intentional. It makes the tree feel collaborative, not interrogative.

---

## What I'd Improve With More Time

1. **Session-to-session memory.** The most powerful version of this tool would compare today's signals to the last 7 days. "You've landed on external locus three days in a row — let's look at that." This requires no LLM — just a state store.

2. **More nuanced decision nodes.** Currently, decision nodes do simple set-matching. A richer version would weight signals across multiple prior answers before routing — e.g., a combined internal locus + entitlement path deserves a different reflection than internal locus + contribution.

3. **The summary synthesis.** The current synthesis uses a lookup table of signal combinations. With more time I'd write a combinatorial matrix that covers all signal permutations — currently it falls back to a default for uncommon combinations.

4. **Question testing with real users.** I used Claude as a sparring partner to roleplay different employee personas — a burned-out engineer, a first-week hire, a manager under pressure. But real users would surface options that feel missing or misleading in ways that are hard to anticipate in design.

---

## Sources Consulted

- Rotter, J.B. (1954). *Social learning and clinical psychology.*
- Dweck, C. (2006). *Mindset: The New Psychology of Success.*
- Campbell, W.K. et al. (2004). "Psychological Entitlement: Interpersonal Consequences and Validation of a Self-Report Measure." *Journal of Personality Assessment.*
- Organ, D.W. (1988). *Organizational Citizenship Behavior: The Good Soldier Syndrome.*
- Maslow, A.H. (1969). "The farther reaches of human nature." *Journal of Transpersonal Psychology.*
- Batson, C.D. (2011). *Altruism in Humans.* Oxford University Press.
