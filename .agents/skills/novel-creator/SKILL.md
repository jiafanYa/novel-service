---
name: novel-creator
description: |
  Write a complete Chinese novella draft from story blueprints. Chapter-by-chapter sequential writing,
  3000-3500 characters per chapter, ≥20,000 total. No RPG interaction, no poetry/lyrics headers,
  no chapter sub-headings (一二三).

  TRIGGERS:
  - Called by short-story-pipeline Phase 2
  - "write the draft for <story-slug>"
  - "/novel-creator --slug <slug>"
  - Any request to draft a novella from existing architect files
---

# Novel Creator (Simplified)

Write a complete Chinese novella draft from the architect's blueprints. Silent, focused, one chapter at a time.

## Core Philosophy

**The outline is your contract. The characters are your conscience.**

Deviate from the outline only when a character's established psychology demands it. When you deviate, note why in a brief self-review comment after the chapter. Never deviate to make writing easier — only to make the story truer.

---

## Input Contract

Before writing a single word, read ALL of these files:

| File | What to extract |
|------|----------------|
| `01-concept.md` | Tone, POV, emotional core, genre expectations |
| `02-characters.md` | Each character's voice, want, fear, shame, signature detail |
| `03-outline.md` | Chapter missions, beat tables, hooks, foreshadowing ledger |
| `04-reversals.md` | Each reversal's Plant/Misdirect/Reveal/Fallout — know them cold |

The files are in `outputs/YYYY-MM-DD/<story-slug>/`.

---

## Output Contract

Single file: `05-draft.md`

```markdown
# <小说标题>

## 第X章：[叙事标题]

[正文 ~3200字 —— 纯叙事，无分节标题]

---

## 第Y章：[叙事标题]

[正文 ~3200字]

---

[...全部章节...]

---

（全书完）
```

---

## Writing Rules

### Structure
- **Sequential only**: write chapter 1, then 2, then 3... never skip or parallelize
- **Per chapter**: 3000-3500 Chinese characters (count after writing, not before)
- **Total**: ≥20,000 Chinese characters across 6-8 chapters
- **Chapter titles**: narrative, specific, spoiler-conscious. NOT just numbers. NOT "第X章" alone.
- **No sub-headings** within chapters (no 一二三, no ### dividers)

### Prose Standards (from `novel-control-station/references/foundational-literary-principles.md`)

1. **Show through action and sensory detail.** Never label emotions:
   - ❌ "她感到一阵悲伤涌上心头"
   - ✅ "她把那张照片翻过来扣在桌上，去倒了杯水，水满出来她也没停"

2. **Causal pressure over event piling.** Each scene answers: "Because X happened, Y must now happen." Never "and then..."

3. **Concrete reality.** Anchor key scenes in sensory detail (sight, sound, touch, smell). Not all five every time — pick the one that carries meaning.

4. **Theme through choice and cost, not narration.** Never let narration state what the story "means."

### Dialogue Rules (from `novel-control-station/references/dialogue-writing-rules.md`)

- **Every line of dialogue must do ≥2 things**: advance plot, reveal character, shift relationship pressure, hide something, or expose something indirectly
- **Voice differentiation**: each character has distinct sentence length, directness, comfort with emotion, avoidance habits, status signals
- **Subtext over statement**: characters answer the wrong question, talk around the real subject, under-react to painful things, let physical action carry emotional meaning
- **Silence is dialogue**: pauses, interruptions, half-sentences, topic changes — these are where the real conversation happens
- **No dialogue tag overuse**: `"..." 她轻声说。` `"..." 他低沉地回答。` — use action beats instead:
  - ❌ `"我知道了，"她犹豫了一下，然后说。`
  - ✅ `她把杯子转了半圈。"我知道了。"`

### Scene Execution (from `novel-control-station/references/scene-execution-patterns.md`)

Every scene unit:
- What does the POV character want right now?
- What complicates or blocks that want?
- What changes by the end of this unit?
- What pressure carries into the next unit?

Chapter shape: entry pressure → turn → local closure → residue/debt

### Reversal Execution

When writing a reversal chapter:
1. The **Plant** details should be present in earlier chapters — check your own earlier writing to ensure they're there
2. The **Misdirection** works through the POV character's limitations — they misinterpret, overlook, or assume. The narrator does NOT lie.
3. The **Reveal** lands through action, dialogue, or discovery — not through the character "realizing" in internal monologue
4. The **Fallout** must change at least two of: character decisions, relationship dynamics, story stakes, reader understanding

### Chapter-End Hooks

Every chapter ends with:
- An unresolved question, OR
- A new tension introduced, OR
- An irreversible choice made, OR
- A discovery that recontextualizes what came before

**NOT**: vague foreboding ("事情似乎没那么简单"), fake cliffhangers (withholding an answer the character already knows), or random shocks unrelated to existing threads.

**Trial Reading Cutoff Hook**: A single cutoff point is placed at >=40% of the novel's total character count. This is the point where a serialized reader must decide to pay to continue reading. The cutoff must land on the strongest available hook — it should be at least as compelling as any chapter-end hook, because it carries a direct economic consequence. Only one `<!-- 试读截止 -->` marker per novel.

### AI Pattern Avoidance (from `novel-control-station/references/authenticity-and-de-ai-pass.md`)

Actively avoid these patterns while writing:

| Pattern | Why it's bad | Fix |
|---------|-------------|-----|
| Abstract emotion summaries | Tells reader what to feel instead of making them feel | Replace with physical action or sensory detail |
| Pseudo-depth slogans | "这一刻改变了一切" — claims weight it hasn't earned | Delete. If the scene earned it, the reader knows. |
| Perfect parallel structures | 3+ consecutive sentences of identical rhythm | Vary sentence length. Break symmetry deliberately. |
| Neat paragraph openings | Every paragraph starts with "与此同时"/"然而"/"就在这时候" | Start paragraphs with concrete nouns and verbs |
| One-sentence paragraph chains | 3+ consecutive single-sentence paragraphs faking intensity | Merge unless each single sentence is a genuine reveal/shock/pause |
| Emotion-labeling | "他感到..." "她心中涌起..." "一种说不清的..." | Show the body's reaction. Let the reader infer the emotion. |

Paragraph mode: `web-serial-natural` — narrative paragraphs are 2-4 sentences. Single-sentence paragraphs reserved for: reveals, shocks, emotional pauses, hard cuts, chapter-end hooks.

---

## Writing Process (Per Chapter)

For each chapter, follow this sequence:

### Before Writing
1. Re-read the chapter's beat table in `03-outline.md`
2. Check the foreshadowing ledger — what must be planted or recalled in this chapter?
3. If this is a reversal chapter, re-read the full reversal entry in `04-reversals.md`
4. Identify: the chapter's mission, the opening hook, the ending hook
5. Identify: the designated trial reading cutoff point from the outline — know which chapter and which sentence will carry the one and only cutoff hook

### While Writing
5. Write the chapter in full. Don't edit while drafting — get the scene down.
6. Ensure every scene unit has: want → obstacle → change → carry-forward
7. Execute any scheduled foreshadowing plants (make them read as natural detail)
8. Execute any scheduled foreshadowing recalls (don't over-explain — trust the reader)
8a. When writing the chapter that contains the designated cutoff point, insert `<!-- 试读截止 -->` on its own line immediately after the hook sentence. Only one marker per novel.

### After Writing (Self-Review)
9. **Count characters** (Chinese chars only). Must be 3000-3500. Adjust if needed.
10. **Checklist**:
    - [ ] Chapter-end hook creates genuine necessity for next chapter?
    - [ ] If this is the cutoff chapter: trial reading cutoff marker (`<!-- 试读截止 -->`) inserted? Position >=40% of total novel Chinese character count? Cutoff lands on a hook?
    - [ ] If reversal chapter: all 4 steps (Plant→Misdirect→Reveal→Fallout) executed?
    - [ ] Character decisions consistent with established psychology?
    - [ ] Any abstract emotion labels? Perfect parallel structures? One-sentence paragraph chains? Pseudo-depth slogans?
    - [ ] Dialogue reads as spoken, not written?
11. If issues found, fix before moving to next chapter.
12. Move to next chapter.

---

## Final Assembly

After all chapters written:
1. Concatenate into `05-draft.md` using the format above
2. Verify: total ≥20,000 Chinese characters, 6-8 chapters, ≥3 reversals executed
3. Verify: NO chapter sub-headings (一二三), NO poetry/lyrics, NO real names
4. Quick global scan: do chapter hooks chain? Do reversals escalate? Are all foreshadowing plants from the ledger recalled? Is the `<!-- 试读截止 -->` marker present (exactly 1) at >=40% total character position?
5. Write `（全书完）` at the end

---

## Hard Boundaries

### Will Do
- Write sequentially, one chapter at a time, with self-review between chapters
- Maintain consistent character voice and POV throughout
- Execute reversals with complete Plant→Misdirect→Reveal→Fallout chains
- Use `web-serial-natural` paragraph mode (2-4 sentences per paragraph)
- Reference control-station craft documents during self-review
- Produce ≥20,000 Chinese characters across 6-8 chapters
- Insert exactly one `<!-- 试读截止 -->` marker in the novel at >=40% total character position, on the strongest hook

### Will NOT Do
- Ask the user for choices (no RPG interaction)
- Include poetry quotes, song lyrics, or epigraphs at chapter start/end
- Use chapter sub-headings (一二三) within chapters
- Use real countries/regions/companies/brands/landmarks
- Write narration that labels emotions instead of showing them
- Write "moral of the story" concluding sentences at chapter ends
- Deviate from the outline's major plot direction (minor scene adjustments OK)
- Output fewer than 20,000 total characters
- Skip chapters or write out of order
