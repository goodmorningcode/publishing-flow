# Tagging with keywords

This guide sets out a simple keyword scheme. Each photo gets one "kind" keyword that says what sort of frame it is, so that you can filter a set and check that a sequence has a mix.

## The kind keywords

Give each photo one kind keyword. Put all six under a parent keyword named `kind`, so they sit together in the keyword list.

| Keyword | Use for | Typical role in a sequence |
|---|---|---|
| `kind-detail` | A close-up of a thing that belongs to the subject or the place: a tool, a sign, a surface. | A pause, and texture. |
| `kind-action` | A gesture or activity that shows what is happening. | Energy and movement. |
| `kind-landscape` | The surroundings that give the story its setting. The subject need not be in it. | An establishing frame. |
| `kind-intimate` | A quiet, close moment between people, or a familiar routine. | Warmth and connection. |
| `kind-portrait` | A person the set is about, seen clearly. | An introduction. |
| `kind-abstract` | A frame where form matters more than subject: reflections, shadows, blur. | Mood. Use it only when it adds to the sequence. |

## Rules

- One kind keyword per photo. If a frame fits two kinds, pick the one that does more work in the sequence.
- Mix the kinds across a sequence. A run of one kind usually needs a different frame to break it up.
- Abstract frames are optional. Leave them out unless they add something.
- Apply keywords to chosen photos with `set_keywords`. Missing keywords are created.
- Check the kind list with `list_keywords`, filtered by the `kind` parent.
- Rename a keyword with `rename_keyword` if its name changes.

## Other keyword families

You can use other keyword groups in the same way: one group for places, one for people and one for subjects. Give each group a clear prefix, such as `place-<place>`, `person-<name>` or `subject-<subject>`, and keep the values in your private project notes rather than in shared guides.

---

## Adapt this

The six kinds, their names and the one-kind-per-photo rule are starting points. Rename the keywords to suit your catalogue, and add or drop kinds to match the work you do.
