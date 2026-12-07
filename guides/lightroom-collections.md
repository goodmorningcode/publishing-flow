# Lightroom Classic collections

This guide sets out how to organise a project in Lightroom Classic with collection sets, collections and an import method that keeps files where they are. Use it with the folder layout in [folder structure](folder-structure.md).

Use a year collection set, a project collection set and a set for each story chapter. Within each chapter, use one regular collection per camera present. Use the [raw archive layout](folder-structure.md#raw-archive) to find original files and clips.

```text
YYYY/                             collection set
└── <project>-MM/                 collection set
    ├── 01-<chapter>/             collection set
    │   ├── main-camera           collection
    │   ├── drone                 collection
    │   └── phone                 collection
    └── 02-<chapter>/             collection set
        ├── main-camera           collection
        └── phone                 collection
```

1. Organise the export first, then import the still photographs from the `photos/` folders using **Add** so Lightroom references the archived files in place. Videos, screenshots, screen recordings and sidecars stay in the archive. With `import_photos`, check that the import mode adds files in place and does not copy or move them.
2. Check for photos already in the catalogue and add those entries to the appropriate collections. Use `resolve_photo` to find one exact photo by file name, path or ID. Use the full source path or Lightroom ID when filenames repeat.
3. Add each photo to the camera collection for its story chapter with `add_to_collection`. Verify the total across those collections against the still-photo inventory. Check that Lightroom can find the files with `list_folders` and `search_photos`.

`create_collection` makes a collection or set and creates any missing sets above it. You can build the tree above one collection at a time.

Archive chapters may follow the route while Lightroom chapters follow the story, so several Lightroom chapters can draw from one folder on disk. Record the mapping in the photo inventory when names differ.

Link the collection paths from the project's `src/README.md`. Use `src/data/photos.tsv` for catalogue entries and their Lightroom IDs. See [project notes](project-notes.md) for the purpose of each note and inventory.

Lightroom MCP only imports from and exports to folders you have allowed in its settings. If an import fails, check that the folder is on that list.

---

## Adapt this

The set names, chapter prefixes and camera collections are examples. Use one collection per camera you actually shoot with, and rename the sets to suit your own story structure.
