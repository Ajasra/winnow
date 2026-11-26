# AI-Writing Tell Catalog

Detection patterns for the F*ck Slop scan. Patterns are written for `grep -Ein` (extended regex, case-insensitive, line numbers) so they can be run literally against a file:

```bash
grep -Ein -f /dev/stdin draft.txt <<'PATTERNS'
<paste patterns from a section below, one per line>
PATTERNS
```

When the text only exists in conversation, apply each pattern by hand. A match is a *finding*, not an automatic deletion — every finding goes through the Phase 2 triage in `SKILL.md`. Density matters: one em dash is nothing; one em dash plus a negative parallelism plus "operationalize this framework" in the same paragraph is a verdict. While the literal regexes below target English tokens, every diagnostic category and structural check applies across **all languages** — target the underlying rhetorical move in any language, and watch for calqued English rhythm or syntax in non-English and translated prose.

---

## 1. Negative parallelism — the "not X but Y" family

The highest-frequency generative habit. LLMs reach for the negation-then-assertion move roughly once a paragraph to simulate depth and contrast. Humans use it occasionally and deliberately. Expect it to reappear in paraphrased form after every rewrite pass — that is why the scan loops.

```
not (just|only|merely|simply|solely) [^.;]{2,80}(but|it'?s| — )
isn'?t (just|only|merely|simply|about) 
it'?s not (a|an|the|that|about|just) [^.;]{2,80}(it'?s|but)
(is|was|are|were)n'?t about [^.;]{2,60}\. (it|this|that)'?s about
less about [^.;]{2,60}(than|and more about)
more than (just|a mere|simply) 
not because [^.;]{2,80}but because
the (question|point|issue|problem|goal|real [a-z]+) is(n'?t| not) (whether|about|just|if)
(doesn'?t|don'?t|didn'?t|won'?t) (just|merely|simply) [^.;]{2,80}(it|they|he|she|we) 
no [a-z]+, no [a-z]+(, no [a-z]+)?[,.]? just 
— not [^—.;]{2,60}, but 
not only [^.;]{2,80}but (also )?
we'?re not (just )?(talking about|looking at|dealing with)
gone are the days
(here|this)'?s the (thing|kicker|catch|twist)
```

Rhetorical-question variant (regex-resistant; check by hand): a one-line question immediately answered by a one-word or one-clause sentence. *"The result? Chaos."* / *"Sound familiar?"*

---

## 2. Abstract institutional phrasing & bureaucratic vaporware

Abstract institutional jargon that sounds authoritative, academic, and safe while avoiding any concrete mechanism, physical reality, code execution, or situated observation. LLMs reach for this to produce text that looks like policy or high-level academic theory without committing to what was actually done.

```
\boperationaliz(e|es|ed|ing|ation)\b
\b(modular|scalable) adaptation\b
\bvaried [a-z]+ (topographies|landscapes|contexts|environments)\b
\b(multi-?stakeholder|socio-?technical) ecosystem(s)?\b
\b(multidimensional|conceptual|methodological) framework\b
\bsystemic integration\b
\b(synergistic|strategic) alignment\b
\bactionable insights\b
\bsituated dynamics\b
\bpedagogical (implications|paradigm|framework)\b
\b(facilitate|fosters?) (the )?systemic\b
\bprovides a (structured|comprehensive) lens to\b
\bserves? to (bridge|elucidate|illuminate|dismantle)\b
\bmethodological lens\b
\bscalable paradigm\b
\bholistic approach to\b
\bstrategic imperative\b
\bvalue-?driven paradigm\b
\bcapacity-?building initiatives?\b
\bparadigm shift in\b
\bseamless integration across\b
```

**Triage:**
- If the phrase hides missing empirical/computational substance ("We operationalize this framework..."): replace with the literal mechanism, tools, code, or data used (e.g., "We wrote a Python script using pandas to parse the logs...").
- If the phrase describes vague universal applicability ("designed for modular adaptation across varied urban topographies"): name the actual target site and conditions or cut the claim.
- If the sentence asserts no concrete action or falsifiable mechanism: delete the entire sentence.

---

## 3. Plausible completeness & balanced triad checklists

LLMs optimize for *plausible completeness* by generating neat, evenly distributed coverage across geographic locations, academic disciplines, demographic categories, or sector lists. Real human fieldwork and scholarship are situated, messy, and asymmetrical (e.g., extensive fieldwork in one primary site with brief comparative checks). Synthetic text produces symmetrical triads to sound exhaustive.

```
\b(conducted|deployed|evaluated|tested|implemented) in \w+( \w+)?, \w+( \w+)?, and \w+\b
\bacross (urban, suburban, and rural|technical, ethical, and|social, cultural, and|local, regional, and)\b
\bspanning (North America, Europe, and|local community.*to municipal.*and federal)\b
\bacross (diverse|varied|multiple) (contexts|domains|settings|geographies|landscapes|sectors)\b
\bfrom [^.;]{3,40}, to [^.;]{3,40}, and [^.;]{3,40}\b
\baddressing (technical, social, and economic|cultural, political, and institutional)\b
\bincorporat(e|ing) (perspectives|insights) from [^.;]{3,40}, [^.;]{3,40}, and [^.;]{3,40}\b
```

**Structural Triage (Eyeball / Semantic Check):**
- **Balanced Geographic Triad Tell**: Check lists of cities, institutions, or domains (e.g., "in City A, City B, and City C"). Did the author actually conduct equal-depth fieldwork in all three, or is the model generating an evenly balanced geographic triad for synthetic completeness?
- **Asymmetric human reality**: Force situated commitment. Name the primary site and its specific friction or constraints (e.g., "Fieldwork focused on City A, with validation checks in City B"). If the triad is decorative balance, collapse to the actual sites or delete.
- **Triads of domains**: Cut checklist triplets ("technical, ethical, and organizational dimensions") unless each domain is analyzed with distinct empirical data in the section that follows.

---

## 4. Broad, omnibus claims & uncommitted significance

LLMs produce expansive significance claims that sound momentous but make no falsifiable claim, provide no effect size, and avoid taking a stance that could be contested. They also default to symbolic or cosmic escalation and press-release persuasion — inflating ordinary details into universal stakes or pitching the reader on why the subject matters.

```
\b(profound|far-reaching|crucial) implications for (the future of|our understanding)\b
\bspeaks? to broader questions (surrounding|regarding|of)\b
\bsheds? light on the (complex|intricate|multifaceted)\b
\bunderscores? the (enduring|critical) importance of\b
\bplays? a (pivotal|vital|central) role in (shaping|transforming|navigating)\b
\bserves? as a (vital|crucial|critical) bridge between\b
\bopens? (up )?new avenues for (future )?research\b
\ba testament to the (power|enduring|complex)\b
\bhighlights? the intricate interplay\b
\bcritical cornerstone for\b
\bpoised to (transform|reshape|revolutionize)\b
\ba deeper understanding of the\b
\bbroader implications for the field\b
\bremains an essential component of\b
\bindelible (mark|imprint|impact)\b
\b(turning point|watershed moment)\b
\benduring legacy\b
\bwhat (truly |really )?makes us human\b
```

**Triage:**
- Replace empty significance ("This has profound implications for...") with the actual empirical finding, exact delta, or mechanism.
- State *what fails* if this finding is ignored.
- Strip press-release framing and cosmic or symbolic elevation; stay anchored in concrete facts, production friction, or exact scope.
- If the sentence is pure throat-clearing wrap-up or uncommitted filler, delete it entirely.

---

## 5. Unhuman academic vocabulary & puffery tokens

Tokens that spike dramatically in LLM outputs compared to natural human writing. Each token is a statistical fingerprint; two or more per page is a finding. The fix is the plain word, the exact technical term, or the concrete fact being obscured.

```
\b(grounded|firmly grounded) in\b
\boperationaliz(e|es|ed|ing|ation)\b
\b(delve|delves|delving)\b
\btapestry\b
\b(testament|stands as a testament)\b
\b(multifaceted|multifacetedness)\b
\b(interplay|interplays)\b
\b(nexus|nexuses)\b
\b(elucidate|elucidates|elucidating|elucidation)\b
\b(beacon|beacons)\b
\b(catalyst|catalysts)\b
\b(linchpin|linchpins)\b
\b(burgeoning)\b
\b(unravel|unravels|unraveling)\b
\bpoised to\b
\b(cornerstone|cornerstones)\b
\b(nuanced|nuance)\b
\b(holistic|holistically)\b
\b(robust|robustness)\b
\b(seamless|seamlessly)\b
\b(meticulous|meticulously)\b
\b(intricate|intricacies)\b
\b(pivotal|paramount|crucial)\b
\b(underscore|underscores|underscored|underscoring)\b
\b(align|aligns|aligned) with\b
\b(resonate|resonates|resonated|resonating)\b
\b(foster|fosters|fostering|fostered)\b
\b(harness|harnesses|harnessing|harnessed)\b
\b(spearhead|spearheads|spearheaded|spearheading)\b
\b(epitomize|epitomizes|epitomized|epitomizing)\b
\b(juxtapose|juxtaposes|juxtaposed|juxtaposition)\b
\b(garner|garners|garnered|garnering)\b
\b(amplify|amplifies|amplified|amplifying)\b
\b(interconnectedness|interconnected)\b
\b(paradigm|paradigms)\b
\b(salient)\b
\b(bespoke)\b
\b(inextricably|inextricably linked)\b
\b(indispensable)\b
\b(transformative)\b
\b(plethora|myriad)\b
\b(conduit|conduits)\b
\b(panacea)\b
\b(unwavering)\b
\b(commendable)\b
\b(landscape|realm|sphere) of\b
\bnavigat(e|es|ing) the\b
\bdeep(er)? dive\b
\bunlock(s|ing)? (the|your)\b
\bembark(s|ed|ing)? on\b
\bever.?(evolving|changing)\b
\bfast.?paced (world|environment)\b
\bin today'?s\b
\bat the end of the day\b
\bwhen it comes to\b
\bcutting.?edge\b
\bsynergy\b
\bempower(s|ing|ment)?\b
\bboasts\b
\bgame.?chang(er|ing)\b
\belevate(s|d)? (the|your)\b
\bshowcas(e|es|ing)\b
\bcompelling\b
\brich (cultural )?(heritage|history|tradition)\b
\bvibrant\b
\bplays? a (vital|key|crucial|pivotal) role\b
```

---

## 6. Hedging, both-sidesing, throat-clearing

The tell is reflexive balance: every claim gets a softener, every opinion gets an immediate counterpoint to avoid taking an intellectual risk. Commit or cut.

```
it'?s (worth|important) (to note|noting|to remember|to consider)
(that|it) (being )?said,
while (it'?s|this is) (true|important)
arguably
in many ways
to some (extent|degree)
on the other hand
at its core
in essence
essentially,
ultimately,
in conclusion
in summary
to sum(marize| up)
overall,
in the end,
needless to say
as (we|you) (can see|know|all know)
let'?s (dive|unpack|explore|take a (look|closer look))
whether you('re| are) [^.;]{2,60} or 
```

---

## 7. False ranges and rule-of-three

**False range** — a "from X to Y" with no actual spectrum or continuous dimension between X and Y:

```
from [^.;]{3,50} to [^.;]{3,50}
```

*Triage:* If you can name a meaningful midpoint along a real spectrum, it is a legitimate range and stays. If X and Y are just two loosely related examples, name them plainly or cut one.

**Rule of three / 3-layer illustrative lists** — LLMs default to triplets and three-layer lists to make thin analysis look thorough or simulate vivid completeness (e.g., *"trapped electrical charge inside a flash microchip, a magnetized grain on a hard drive platter, or a pulse of light warming a fiber-optic cable"*; *"every cleared buffer, every reset register, and every execution of undo"*).

```
\b\w+, \w+, and \w+[.!?]
\b(\w+ \w+), (\w+ \w+), and (\w+ \w+)
\b(a|an|the|every) [^,;]{4,50}, (a|an|the|every) [^,;]{4,50}, (and|or) (a|an|the|every) [^.;]{4,50}\b
```

*Triage:* 
- Kill the triad. Keep the single most physically grounded, decisive example and cut the rest. 
- If multiple examples are genuinely needed, limit to two asymmetrical, empirically specific instances or decouple them across distinct sentences. Never use rhythmic 3-layer symmetrical stacks.

---

## 8. Punctuation and formatting

Em dash: not banned — humans use it. Findings are about **density** and the synthetic contrast move:

- More than ~1 em dash per 150 words.
- Two em dashes in one sentence.
- `— not X, but Y` (already in Section 1).
- Em dash used for punchy emphasis where a comma or period belongs: `[a-z] — [a-z][^—]{1,25}\.$`

Other formatting tells (check by hand; most regexes here are layout-dependent):

- **Bold scattered through prose** like a textbook highlighting itself: `\*\*[^*]{2,40}\*\*` appearing more than ~once per 3 paragraphs of body prose.
- **"Term: definition" bullets**: `^[-*] +\*\*[^*]+:?\*\*:? ` — signature LLM list shape.
- **Emoji headers/bullets** (🚀, ✅, 💡): `LC_ALL=C.UTF-8 grep -Pn '^\s*[-*#]+\s.*[\x{1F300}-\x{1FAFF}\x{2600}-\x{27BF}]' draft.txt`.
- **Headers on short texts** — section headers on anything under ~400 words.
- **The tidy skeleton** — intro that previews three points, three matched sections, conclusion that restates them. Resolves too neatly; real writing has loose ends and asymmetric emphasis.
- **Numbered lists where a paragraph would do.**
- **Curly quotes/apostrophes** mixed with straight quotes in the same text.

---

## 9. Cadence, statistical shape & human perspective

No regex; measure or eyeball.

- **Uniform sentence length** (the single strongest current statistical tell): a run of 3+ consecutive sentences within ±4 words of each other, paragraph after paragraph of 18–24-word sentences. Quick measurement on a file:

  ```bash
  tr '\n' ' ' < draft.txt | sed 's/[.!?] /\n/g' | awk '{print NF}'
  ```

  Human prose mixes 4-word sentences with 30-word sentences. Variance should be obvious at a glance.
- **Uniform sentence shape & background parcellation**: every sentence opens subject-first with no variation, OR the text overcorrects into *background parcellation* — chopping consecutive sentences into clipped fragments as baseline syntax instead of saving fragments for rare emphasis.
- **Uniform paragraph length**: every paragraph 3–4 sentences.
- **Orbital argumentation**: paragraphs that circle the topic sentence with metaphors, associations, or paraphrases without advancing the claim via new evidence, mechanics, or real qualification.
- **Synonym cycling (elegant variation) & semantic tautology**: swapping a core technical or conceptual noun for forced synonyms across adjacent sentences (*system → framework → architecture → apparatus*) to avoid word repetition, while repeating the same underlying claim in different words. Repeat the exact canonical term; cut circular restatements.
- **Plausible completeness vs. Situated commitment**: Real human writing reveals a single perspective with uneven depth (deep focus on the main experiment/argument, brief acknowledgment of periphery). Synthetic text spreads attention evenly across all possibilities to avoid being "wrong."
- **Low specificity**: "many companies", "studies show", "experts agree", "recent research", "various factors" — generic where a human who knew the material would name names, numbers, dates. (Fix only with real specifics; never invent placeholders.)
- **No friction**: nothing colloquial, no aside, no opinion held without a softener, nothing that risks disagreement.

---

## 10. Genre-specific instant tells

Covered in detail in [voices.md](voices.md); the headline items:

- **Reddit/forums**: bold mid-comment, bullet-pointed comments, "Hope this helps!", perfectly balanced takes.
- **Tweets/X**: "🧵", "Let that sink in", line-broken one-clause-per-line cadence, ending on a question to drive engagement.
- **LinkedIn**: one-sentence paragraphs stacked vertically, "Agree?", the not-X-but-Y move (its natural habitat).
- **Academic**: "delve", "grounded in", "operationalize", "multifaceted", "interplay", "novel insights", puffed significance claims ("crucial implications for the field", "speaks to broader questions"), citation-free superlatives, balanced geographical triad checklists ("in City A, City B, and City C").
- **Email**: "I hope this email finds you well", restating the recipient's question back at them, three-paragraph symmetry for a one-line answer.
