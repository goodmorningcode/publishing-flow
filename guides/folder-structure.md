# Folder structure

This guide sets out how to name and lay out project folders, the raw archive of original files, and export folders. It covers the files on disk; Lightroom MCP does not move files on disk, so organise them before you import.

## Project workspace

Keep each project under a year folder, with documentation in `src/` and exports in `out/`:

```text
projects/
└── YYYY/
    └── <project>-MM/
        ├── src/              project documentation
        │   ├── README.md     index: chapters, notes, collection paths
        │   ├── chapters/
        │   ├── notes/
        │   └── data/         inventories and manifests
        └── out/              exports
```

- `YYYY` is the year and `MM` is the month of the shoot.
- `<project>` is a short name in lowercase, with words separated by hyphens.
- If you shoot several projects in one month, add the day: `MMDD-<project>`.
- The `src/README.md` links to the chapter files under `src/chapters/` and to the notes. Use `src/notes/places.md` for route and location evidence.

See [project notes](project-notes.md) for what to record in each note and inventory.

## Raw archive

Keep the full export of each camera or phone on disk, by chapter and place. Use the same chapter names as the [Lightroom collections](lightroom-collections.md) when the route and the story line up.

```text
<archive-root>/
└── <camera>/                       e.g. phone/
    ├── 01-<chapter>/
    │   ├── 01_<place>/
    │   │   ├── photos/
    │   │   └── videos/
    │   └── 02_<place>/
    │       ├── photos/
    │       └── videos/
    ├── notes-and-screenshots/
    │   └── 01-<chapter>/
    └── _organize-manifest.tsv
```

Name chapters `NN-chapter-name` and places `NN_place-name`, with two-digit prefixes to keep them in route order. Use one folder per place within each route chapter. Group repeat visits to the same place within a chapter. Capture dates stay in the file metadata and the inventory, not in folder names.

| Files | Destination |
|---|---|
| Camera stills, such as HEIC, JPEG and DNG | `<chapter>/<place>/photos/` |
| Scene clips, such as MOV and MP4 | `<chapter>/<place>/videos/` |
| Screenshots, screen recordings and visual notes | `notes-and-screenshots/<chapter>/`. Use a route segment when the files fall between chapters. |
| Edit sidecars written beside a photo | Beside the corresponding photo or clip, with the exported filenames preserved. |

Create `photos/` and `videos/` only where there are files of that kind. Check ambiguous files by content and metadata. A screen recording belongs with the notes even though it has a video extension.

For phone exports:

- Keep HEIC stills and clips saved to the phone in the same photo and video folders.
- Keep `.AAE` edit sidecars beside their photo or clip.
- Keep screenshots and screen recordings in `notes-and-screenshots/`.

Place each file in this order:

1. Use the capture GPS location first.
2. Use nearby capture times and recognisable scenes for files with no GPS.
3. Use an area name when only the general area is known.
4. Use a numbered `place-unconfirmed` folder when the chapter is known and the place is not.

Record the basis for each placement in the inventory so the assignment can be checked later.

Keep the exported filenames, including sidecars. Preserve duplicate files and record them in the inventory. If two different files would have the same destination, resolve the collision without overwriting either file, and record both paths. After organising, reconcile the file counts against the source inventory. Verify moved files by checksum where available.

Keep the original name and final relative path of every file in `_organize-manifest.tsv` at the camera root. Keep a copy in the project notes under `src/data/`. Keep the full inventory of the export in `src/data/` as well, for example `<camera>-files.tsv`.

## Exports (adapt to your setup)

Put exports in `out/<destination>/` inside the project folder. Use one subfolder per destination, for example:

- `out/print/`
- `out/web/`
- `out/social/`
- `out/archive/`

Export with `export_photos`. Export folders must be on the list of folders you have allowed in Lightroom MCP's settings.

## Related guides

- [Project notes](project-notes.md) describes what to record in each note and inventory.
- [Lightroom collections](lightroom-collections.md) covers collection sets, imports and collection paths.

---

## Adapt this

The folder names, the `NN-` and `NN_` prefixes, the destinations under `out/` and the manifest file names are starting points. Keep the parts that prevent overwriting and keep the record of where each file came from. Change the rest to match your own setup.
