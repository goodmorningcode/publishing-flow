# Project notes

Project notes bring the photographs, route and story together in one place. Start with `src/README.md` to find the chapters, working notes and inventories for a project.

Projects live under `projects/YYYY/<project>-MM/`. Each project uses this structure:

```text
projects/YYYY/<project>-MM/
├── src/
│   ├── README.md
│   ├── about.txt
│   ├── chapters/
│   ├── story/
│   │   └── about.md
│   ├── notes/
│   └── data/
└── out/
```

Source photographs live separately in the raw archive; see [folder structure](folder-structure.md#raw-archive). Publishing exports go into `out/<destination>/` inside the project folder (adapt to your setup).

## Start with the project index

Use `src/README.md` to describe the project briefly and link to its chapters, notes and inventories. Include the source locations and the Lightroom collection structure when known. A chapter table can show which cameras contributed and how many photographs are in each collection.

`about.txt` can contain your own account of the shoot or trip. Preserve that text when updating the working notes. `story/about.md` holds a working story outline, including a possible sequence and the frames that might carry it.

## Chapters and scenes

Keep chapter files in `src/chapters/`, using names such as `03-<chapter>.md`. A chapter can cover a place, a subject or a part of the route. Within it, describe the scenes and moments in sequence, identify useful frames by filename and note any open questions about the setting or people.

Link each chapter from the index. Record the Lightroom chapter and camera collections where they help locate the photographs. The folder layout and the story chapters can group photographs differently, so document the mapping where necessary.

## Working notes

Use the notes that fit the project:

| File | What to record |
|---|---|
| `notes/overview.md` | The scope, source folders, cameras, approximate route and current stage. |
| `notes/places.md` | The route and timeline, places, supporting GPS or scene evidence, and any estimated clock correction. |
| `notes/ratings.md` | The rating review, distribution, selected frames and any limits to the review. |
| `notes/keywords.md` | The keyword vocabulary, how it was applied and outstanding tagging work. |
| `notes/looks.md` | Reference edits, the intended colour treatment and which photographs have been edited. |
| `notes/lightroom-state.md` | The catalogue, collection paths and verified status of ratings, edits, tags and imports. Date the record. |
| `notes/open-questions.md` | Locations, names, captions and other details that need confirmation. |
| `notes/tooling.md` | Project-specific findings about tools, when relevant. |

Distinguish observations from estimates. For uncertain places, explain the evidence and leave a question for confirmation. Record whether a decision is proposed or applied, and date catalogue snapshots so later changes are easy to recognise.

## Inventories

Use tab-separated files in `src/data/` for information that needs one row per file. The columns can differ between projects.

| File | Purpose |
|---|---|
| `photos.tsv` | Catalogue entries, filenames, Lightroom IDs, chapters and recorded editorial status. |
| `camera-places.tsv` | Camera capture times, estimated local times, locations and supporting evidence. |
| `phone-files.tsv` | The exported phone files, capture information, locations and organised paths. |
| `phone-organize-manifest.tsv` | The record of original names and organised paths. Some projects also include checksums or duplicate information. |
| `phone-keywords.tsv` | Per-photo keyword details where the project has them. |

An inventory is a dated record. Check Lightroom for the current rating, flag or edit before relying on an older row (for example with `get_photo_metadata`). Update the relevant notes and inventory after verified changes.

## Adapt this

Keep the folder tree, file names and tables that fit your work, and delete the rest. Rename the inventory files to match your own cameras. Keep the habits that matter most: date every snapshot, and mark each decision as proposed or applied.
