---
name: haandol-blog-review
description: Review Haandol blog posts for natural sentences and flow, clear themes, grounded explanations, AI slop, and the author's established voice. Required after drafting, revising, or translating blog copy in conversation or in _posts/, _drafts/, and _en/. Classify findings as High, Medium, or Low and fix until High and Medium are zero; explicit review-only requests remain report-only.
---

# Haandol Blog Review

Finish with a post that answers its intended reader's question in the author's voice, plus an honest account of the review. This is an editorial review, not AI-authorship detection.

## Independent Final-Review Mode

When dispatched as the writing workflow's independent final reviewer, follow
[the isolated handoff protocol](../haandol-blog-writing/references/independent-final-review.md).
This mode is strictly report-only: do not edit manuscripts, launch another reviewer,
or execute the writing workflow. Use the intent brief as the user's desired meaning;
do not reconstruct drafting history or read previous review reports. Read reusable
editorial guidance and, when needed, author-style references and cited sources
independently. Missing facts or decisions are findings to return to the writer,
not questions to send directly to the user. Other review requests retain the
normal scope and edit permissions below.

## Scope And Inputs

- Read the repository `AGENTS.md` and [the writing skill](../haandol-blog-writing/SKILL.md). Use its editorial and validation criteria without restarting its workflow or recursively invoking this skill.
- Read the complete current article and the user's brief. Include title, excerpt, TL;DR, headings, tables, diagrams, conclusion, footnotes, and an accompanying English translation. For conversation-only drafts, review the full composed text and apply file checks only if a file exists.
- Review each language's post title on its own as a search result. Check that it names the article's subject or finding in familiar terms. Flag question-form titles even if the question mark is missing. Suggest a concise noun phrase or statement that fits what the body actually explains. Apply the repository's [title conventions](../../../AGENTS.md#title) to the post title, distinct from section headings and questions in the body.
- Korean writing and revision tasks require a complete, current English counterpart under the writing skill's default. Review both versions and compare their meaning; a missing counterpart blocks completion unless the user explicitly excluded translation. Review-only requests remain report-only and do not create a translation.
- Use available source material and repository evidence to distinguish facts, interpretations, and proposals. Reuse context already collected by the writing skill instead of fetching it again. If voice references are missing, read at least two older author posts; read related recent posts when terminology or a recurring argument is at issue.
- Preserve firsthand details supplied in the user's article as well as the brief. A shorter brief's silence is not a contradiction and does not justify deleting a detail or relabeling it as hypothetical. Flag actual conflicts or explicitly unverified/model-invented additions instead.
- Normal writing, revision, translation, or review-and-fix tasks include supported edits without another approval. An explicit request to review only, report findings, or leave the file unchanged is report-only.
- Review the whole article to understand the context, but respect a narrower authorized edit scope. Report issues outside that scope without changing unrelated passages.
- Do not commit, push, or publish without the user's explicit instruction.

## 1. Establish The Review Context

Write a short review anchor: the reader's question, the author's intended claim, the claim the current draft actually develops, the intended audience, and the kind of article (for example, a personal essay or a practical walkthrough). Keep intended and actual claims distinct when they differ. Infer them from the brief and article when clear; do not ask the user to repeat known context.

For writer-side or normal reviews, use the article's saved `.agents/writing-intents/` brief and current user instructions. Independent final reviewers use the supplied intent paragraph. Check the whole article against that intent: a request to improve one component must not make that component stand in for the entire argument. Review-only agents do not execute the writer's pre-edit announcement or mutate the intent brief.

For context abstraction, agents taking over intermediate development work, or code that explains business intent, read [the author's agentic-development thesis](../haandol-blog-writing/references/agentic-development-thesis.md). Use it to recognize drift within that topic, not to impose that thesis on unrelated articles or override the current brief.

Use the older author posts required above to identify a few recurring voice traits relevant to this article: paragraph rhythm, directness of opinion, how examples enter the explanation, vocabulary, and emphasis. Record the reference post paths and the observed traits. Reuse the writer's existing comparison when available. Compare representative passages, not just titles or word counts; do not infer the author's style from recent AI-related posts alone.

The author's current explicit preference takes priority over historical habits. Preserve recognizable voice while allowing the structure and tone to fit the article. Do not copy old errors, force the same sentence endings, or turn one unusual passage into a universal rule. If reference material is unavailable, state the assessment limit rather than inventing a style profile.

## 2. Evaluate Along Six Axes

These axes define what to examine, not a checklist of mandatory sentence forms. The LLM judges the detailed quality in context using the complete article, its audience and purpose, supplied evidence, and author references.

| Evaluation axis | Guiding question |
| --- | --- |
| **문장의 자연스러움** | Do wording, syntax, and rhythm read naturally at the intended reading level? Does sentence length follow the thought without awkward translation, overloaded clauses, or artificially chopped statements? |
| **문장·문단 연결의 자연스러움** | Using only the article encountered so far, can the reader follow why one sentence, paragraph, or section leads to the next? Are the necessary situation and referents established, with useful development rather than abrupt shifts or repetition? |
| **주제 전달과 구성의 명확성** | Is the author's central point clear, and does the article fulfill the promise of its title and introduction? Do its structure, emphasis, and conclusion help the reader understand that point? |
| **구체성·근거·설명력** | Do details, examples, and evidence make the reasoning understandable and support the strength of its claims? Can the reader distinguish observed facts, interpretations, and proposals without having to supply missing reasoning? |
| **AI Slop 여부** | Does generic, repetitive, inflated prose obscure the author's reasoning? Do formulaic rhetoric, ornamental labels, empty summaries, or fabricated specificity substitute for actual thought in this passage? |
| **저자 문체·스타일의 일관성** | Does the article retain the author's characteristic way of reasoning and expressing opinions, supported by the reference posts and current preferences? Are its rhythm, vocabulary, examples, and emphasis appropriate to this author and this article? |

Read the whole article across all six axes, including title, excerpt, TL;DR, headings, diagrams, conclusion, and any accompanying translation. A reverse outline can help assess the topic and composition; reading neighboring paragraphs together can expose breaks in flow and repeated forms. Use these methods when useful, not as mandatory output templates.

### Read the opening, example names, and diagrams as a newcomer

Apply these checks during the writer’s post-draft pass and the independent final review, in each language.

- Read the introduction on its own. Can the reader say why the author wrote this article and what question it answers? In a technical walkthrough built around an unfamiliar example system, inspect the first section after the introduction. It should orient the reader to the people or components involved, where the relevant state lives, and how a request or piece of information moves before procedures depend on that picture. Move setup out of the introduction when it obscures the reason for writing.
- Follow one example in reading order across prose, tables, code inputs, headings, and diagram labels. At each first use, can the reader name the thing and say what the action does to it? Prefer “add the items from the guest cart again” to “merge G7 again.” Keep exact identifiers that readers must type or track, introducing their ordinary meaning before use. A broad term such as *harness* may mean the agent’s instructions, tools, and execution environment together; where only the retry tool changes, say which tool changes.
- Look for places where the reader must mentally track several components, changing quantities, handoffs, or a failure and recovery path. Identify the specific question a diagram would answer and place it next to the first passage that needs it. A diagram of the example system can orient the reader before a later diagram explains the development workflow. Check that labels, arrows, and outcomes agree with the prose in both languages. Use the reader’s need to decide which views are missing or redundant; a diagram count alone cannot answer that question.
- In the review, briefly give the reason conveyed by the introduction, one first-use example, and one decision about diagram coverage, with locations where applicable. Classify material gaps using the existing severity criteria. In an authorized revision, make the change in both manuscripts and reread the surrounding passage. In a review-only request, report the finding and suggested change.

For formulas, apply the writing skill's **Explain Formulas With Worked Examples** guidance: verify that a nearby example shows the inputs and units, substitution and calculation, and the practical meaning of the result. Check that operators and meaningful variables are explained, arithmetic is correct, and hypothetical inputs are not presented as measurements.

Use the writing skill's **Three Layers To Check While Writing** as examples of signals and possible repairs, not an exhaustive rubric. A natural passage can still be off-topic or unsupported; a passage free of stock phrases can still lose the author's voice. Conversely, a useful contrast or repeated technical term is not a defect merely because it resembles a listed signal.

Do not assign numerical scores, weights, sentence-length quotas, banned-word counts, or an “AI probability.” Do not require every axis to yield a finding. Judge a defect by the passage's role and effect on this reader, and explain the evidence for that judgment. Preserve a coherent author opinion even when another opinion is possible; do not replace the topic or erase useful detail merely to shorten the article.

Search may locate candidates but cannot establish a defect or a pass. Do not add slang, deliberate errors, forced humor, or fabricated anecdotes to simulate human writing.

### Check the Whole Argument Before Polishing Sentences

- Read the opening's question and conclusion together, then trace the body that connects them. Explain what the reader learns between the two. Repeating the right thesis in the TL;DR and ending does not repair a body that develops a different claim.
- Check that the author’s opinion is stated directly in both languages. Flag advice framed as `나라면 … 하겠다`, its subject-omitted form such as `다음 주에 시작한다면 … 고르겠다`, or a paraphrase such as “I’d start by…”, even when it appears only once. Suggest the underlying judgment with its relevant condition or reason. Distinguish these invented future actions from genuine firsthand experience or quoted speech.
- Apply the writing skill's **State Claims Without Defensive Asides** deletion test. Flag defenses against positions the text never takes, repeated scope disclaimers, and commentary about the article's intentions when they add no reader-relevant information. Do not recommend such caveats merely to demonstrate caution or make the writer's reasoning explicit; judge the claim actually written.
- Preserve material conditions and the author's affirmative position while removing filler. A recurring defensive pattern can be Medium under the existing criteria even when each sentence is grammatical; do not treat every negative statement or useful limitation as a defect.
- Use 기승전결 as a reasoning check: a situation raises a question, the body develops it, an example or change in perspective adds something, and the ending answers it. Do not require fixed section counts, a dramatic reversal, or a personal anecdote in every article.
- Judge thesis drift under the existing severity criteria. Replacing the author's central position can be High even when every sentence reads naturally; a missing bridge or distracting passage can be Medium while the main claim remains recoverable. Locate the change of subject and its effect rather than assigning severity from a phrase alone.
- For each article in a series or batch, state its own question, resulting answer, and at least one consequential transition. Recheck this relationship after revisions and in the English version. Keep useful qualifications, but check that factual caution has not displaced the opinion the author asked to express.

### Read the Transitions as a First-Time Reader

Separate source verification from comprehension review. The brief and conversation establish what is true and what the author intends; they cannot supply context missing from the reader's text.

For each language version, read the body from its introduction with the title, excerpt, and TL;DR set aside. Check that the body establishes the subject, terms, and situation it needs. Review the summaries separately for accuracy; do not count information found only there as context already given to a body reader.

Apply the writing skill's **Make Each Article Self-Contained** rule to all references, including internal posts, external articles, documentation, papers, books, and videos. During the comprehension pass, do not open references or use knowledge gained from reading them to fill gaps. Locate whatever definitions, premises, mechanisms, examples, and conditions the reader needs for the current argument within the article itself. The source may support the explanation; it must not be the only place where a reader can find it. Do not demand an exhaustive account of material outside the article's purpose.

In the review assessment, identify at least one consequential reference and explain whether its necessary context is present in the article. If a reader must follow it to understand a key step, record the missing context under the existing severity criteria and repair the explanation within scope. A renamed reference or removed link does not resolve that finding by itself. Repeat this check after edits, including for translated text and diagram labels.

Read in article order, paying particular attention to section openings, new episodes, and transitions changed in the current revision:

1. Identify what the reader knows at that point and what the opening assumes. Locate the earlier passage that supplies the needed situation or referent. Merely finding the same noun in the introduction is not enough if the task, constraint, or reason needed here is still unexplained.
2. State what the opening adds: an event, evidence, consequence, distinction, judgment, useful question, or orientation. Then read the next sentence. If it starts explaining an event whose motivation has already been discussed, check whether that ordering makes the reader reconstruct the situation.
3. Try removing the opening. If the passage becomes clearer without losing meaning or useful orientation, flag the unnecessary setup. “The next paragraph explains it” is not sufficient grounds to pass it.
4. Distinguish missing context from deliberate storytelling. A concrete result can make a good opening before its cause is explained. Do not flag every new subject, pronoun, or delayed explanation, and do not require full background at every boundary.

When personal experience or choices support the argument, briefly reconstruct what happened, why the author made the choice, and why it matters now using only the body. Locate the passages supporting the necessary links, then compare that account with the supplied facts for changes in role, motive, timing, or belief. Preserve the distinction between what the author thought then and thinks now. This check does not require every post to include personal history or follow chronological order.

For a finding, identify the assumed context, whether and where the article supplies it, and how the current order or empty setup affects the reader. Classify using the existing severity criteria: disruption at a meaningful transition can be Medium even when the individual sentence is grammatical; a dispensable phrase with no disruption may be Low. Do not classify by wording alone.

In the connection assessment, cite a concrete transition and briefly describe the reader's prior context and the opening's contribution, including when no issue is found. A full paragraph-by-paragraph table is unnecessary. If an important event or reason still has to be guessed, keep the finding unresolved even when the sentences sound natural. Re-check changed transitions after fixes; do not carry forward an earlier zero count as evidence.

## 3. List Concrete Findings Before Fixing

Keep evaluation axis and severity separate: the axis identifies what is affected, while **High / Medium / Low** expresses how much repair is needed. Any axis can produce any severity; do not automatically classify all wording or voice issues as Low.

- **High:** the article fails its central purpose, materially misleads the reader, or distorts the author's intended position. This may arise from a central contradiction, fabricated support, pervasive loss of intelligibility, or a replacement of the author's voice that changes the meaning or stance.
- **Medium:** a meaningful passage or recurring pattern needs correction to meet the intended reading experience or established author style, while the central point remains recoverable. Examples include a missing explanatory step, disruptive flow, materially unnatural phrasing, empty rhetoric that hides the point, or a sustained voice mismatch supported by reference passages and current preferences.
- **Low:** an optional local improvement when meaning, flow, purpose, credibility, and author voice already work. Examples include a small rhythm improvement or removing a redundant word. A merely different but equally effective phrasing may warrant no finding at all.

Use the same criteria in every round. Consider scope, repetition, reader impact, and the author's intent rather than mapping a symptom mechanically to a severity. For voice findings, cite the actual comparison or explicit preference; the reviewer's personal taste alone does not justify Medium. Do not manufacture findings or downgrade unresolved issues merely to pass.

Before edits, briefly summarize the assessment across all six axes and name the author references used. State when an axis has no actionable issue or has an assessment limit; this summary is not a scorecard. Then present concrete findings. This is a progress report, not an approval request; continue with supported fixes in the same task.

Use these columns:

| Severity | Evaluation axis | Location and short excerpt | Evidence and reader/author impact | Proposed change |
| --- | --- | --- | --- | --- |

- Give a file and current line or a section/paragraph locator for conversation text.
- Use one of the six axis names as the primary category. Mention secondary axes when useful, but count the same underlying issue once rather than duplicating it across axes.
- Explain the actual reader problem and a concrete replacement or edit action. Avoid vague findings such as “sounds AI-generated.”
- Put High findings before Medium, then Low. Group instances of one repeated pattern with their locations instead of repeating the same explanation.
- Record all actionable findings, without manufacturing a minimum number. If none are found, say so and summarize what was checked.
- Mark source-dependent issues or out-of-scope changes explicitly. Keep them in the unresolved counts until actually resolved; do not silently omit them to claim a pass.

For report-only requests, finish with findings and suggested rewrites without edits. State the review scope and any uncertainty. Do not claim a fix-and-recheck cycle was completed.

## 4. Fix And Recheck

For tasks that authorize editing:

1. Apply the supported in-scope changes, starting with topic and reasoning, then connections, structure, and expressions. Preserve the useful detail needed to understand the mechanism.
2. Resolve unsupported statements using available evidence. If the author's intended position stays intact, narrow the claim, mark it as a proposal, or remove unsupported embellishment. Never invent a fact, personal experience, causal link, measurement, or outcome to make a sentence concrete.
3. If a necessary repair would change the user's intended thesis or requires an unavailable firsthand fact, finish independent edits and ask only for that missing decision or fact. Report the unresolved passage rather than guessing.
4. Compare the revised text with the original for negation, conditions, quantities, citations, technical meaning, and author position. Update affected diagrams and translations within scope; disclose related material that remains out of scope.
5. Re-read the whole revised article across all six axes, including new issues introduced or exposed by edits. Repeat the reading without summaries and, where applicable, the reconstruction of the author's choices above before updating the findings. Report each round's remaining High/Medium counts and the new or unresolved findings. Repeat supported fixes and full re-review until the latest article has **High: 0 and Medium: 0**. A finding is resolved only when the revised passage no longer has the stated problem; fixing wording must not introduce a new loss of voice, evidence, or meaning. There is no fixed round limit; neither partial improvement nor a passing lint ends this loop.
6. Run the writing skill's applicable validation on changed article files, including `post-lint.sh` and `git diff --check`. Re-run affected checks after further edits. A passing script does not replace editorial review; disclose unavailable checks accurately.

Low findings alone do not require another round. Apply useful low-risk polish when warranted, but do not churn wording or optimize for zero search matches. If a necessary fix is genuinely blocked by missing evidence, a user decision, or a narrower authorized edit scope, complete independent fixes and report the remaining severity, passage, and needed input. Do not repeat an unchanged blocked review or present it as a completed article.

Before completing, briefly report the fixes made, the final High/Medium/Low counts from the latest full six-axis review, and validation results. Summarize any remaining Low findings and assessment limits. Explicit report-only requests may finish with unresolved High/Medium findings because no edits are authorized; state that distinction. Use a normal review summary, not an “AI-free” guarantee. Do not call self-review independent review unless a separate reviewer actually performed it.
