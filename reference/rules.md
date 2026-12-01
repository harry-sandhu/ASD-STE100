# ASD-STE100 rule attribution

This file separates what comes from the actual standard from what this
skill adds on top. Use it when precision about "is this really STE"
matters — for example, when a user who knows the standard asks why a
particular rule is applied.

The official ASD-STE100 specification text is distributed free by
ASD-STE100 / ASD-STAN at asd-ste100.org, but is not reproducible here
verbatim and its own pages could not be fetched during research for this
skill (HTTP 403). Everything below attributed to "the standard" is a
paraphrase sourced from the standard's own published structure as
summarized on Wikipedia ("Simplified Technical English"), not a quote of
the official text. If exact wording matters, get the free copy from
asd-ste100.org directly.

As of Issue 9 (January 2025), ASD-STE100 contains 53 writing rules plus a
dictionary of roughly 900 approved words, split across word rules and
grammar/style rules, and distinguishes **procedural** writing (steps the
reader performs) from **descriptive** writing (explanation of how
something works).

## Rules that come from the standard itself

- **Sentence length targets:** no more than 20 words in an instruction
  (a procedure step), no more than 25 words in descriptive text. In this
  skill's default (80%) mode this is a *guideline for noticing bloated
  sentences*, not a hard cap — see [strict-mode.md](strict-mode.md) for
  when to enforce it literally.
- **One topic per paragraph; roughly six sentences per paragraph** before
  it should be split or turned into a list.
- **Write one instruction per sentence.** Don't chain "do X and check Y"
  into a single sentence — give the reader two sentences, or two steps.
- **Use vertical (numbered/bulleted) lists for complex material** rather
  than folding several parallel items into running prose.
- **Use approved words only, each with one part of speech and one
  meaning.** The standard's dictionary gives a word, the part of speech it
  is approved as, and the one meaning it is approved for; other meanings
  of that same word are not allowed. Example from the standard: the verb
  "close" is approved (move together / stop something from going in or
  out; operate a circuit breaker), but the adjective "close" ("near") is
  not — "do not go close to the landing gear" is not STE, "do not go near
  the landing gear" is.
- **Technical nouns and verbs outside the general dictionary are still
  allowed** when they are the genuine technical term for the thing (the
  standard's own examples: "grease," "propeller," "aural warning system,"
  "to ream," "to drill"). STE restricts general vocabulary, not real
  technical terminology.
- **Approved verb forms:** infinitive, imperative, simple present, simple
  past, simple future, and the past participle used only as an adjective
  (e.g. "the changed file"). Auxiliary-heavy constructions (e.g. perfect
  tenses) are avoided in favor of these simpler forms.
- **"-ing" forms are approved only as a technical noun, or as a modifier
  inside a technical noun** (e.g. "the operating temperature") — not as a
  general substitute for a simple-tense verb.
- **Use the active voice.** In descriptive writing, use the passive voice
  only when the actor genuinely is not known.
- **Don't build multi-word noun strings longer than three words.** A noun
  cluster like "the task queue priority handler" should be rephrased
  ("the handler that sets task-queue priority").
- **Don't drop words (subject, verb, article) just to shorten a
  sentence.** "Files not backed up" omits grammar that "the files that
  are not backed up" keeps; STE prefers the complete form.

## Adaptations made specifically for AI communication (not in the standard)

These are this skill's own extensions, built for AI-generated prose rather
than aircraft maintenance manuals. They are reasonable extrapolations of
the standard's spirit, not claims about what ASD-STE100 itself says:

- Applying the rules above at a relaxed ~80% strength for ordinary
  explanations, research write-ups, and code review, reserving the full
  strictness for procedures/manuals or an explicit user request — the
  standard itself has no "80%" concept; it is written for one register
  (aerospace maintenance documentation) at one strictness.
- The task-by-task adaptation table in SKILL.md (learning, research,
  coding, code review, documentation, general conversation) — STE itself
  only distinguishes procedural vs. descriptive writing.
- Treating "explain an unfamiliar term on first use" as a rule — STE
  assumes a fixed, trained readership (aircraft maintenance crews) and a
  closed approved-word dictionary; general AI output has no equivalent
  fixed dictionary, so this skill substitutes "explain jargon" for
  "restrict to an approved list."
- Explicit guardrails against removing technical detail, inventing
  simplifications, or softening the severity of a code-review finding —
  these protect against *misusing* simplicity, which is a risk specific
  to applying a controlled-language style to open-ended AI writing, not a
  topic the standard itself needs to cover.
- The verb-substitution habit (prefer "use" over "utilize," "start" over
  "initiate," "check" over "verify/confirm/validate," and so on) reflects
  the standard's "one plain word over an impressive one" spirit applied to
  general English, not its actual approved-word dictionary, which is
  domain-specific and not reproduced here.

## What this skill deliberately does not claim

- It does not claim ASD-STE100 improves reasoning, factual accuracy, or
  coding ability — only how a correct answer is phrased.
- It does not claim full compliance with the official standard; "strict
  mode" (see [strict-mode.md](strict-mode.md)) applies the standard's
  *spirit* rigorously, but true ASD-STE100 compliance also requires the
  standard's full approved-word dictionary, which is not reproduced here.
