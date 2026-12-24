# Debby-Patches

Patch repository for **DEBBY iOS** (Debby Client).

## How it works

The app checks this repository every minute while it is open and automatically adds any new patch file it finds.

- Folder: `Patches/`
- Branch: `main`
- File types: `.3106` (older `.3105` files are also accepted)

## Adding a patch

1. Export the patch from the app (Patch detail > Export) or build it with the 3106 patch tool.
2. Upload / commit the `.3106` file to `Patches/` on the `main` branch.
3. Within about a minute the patch appears in the app, with a "New patch from GitHub" banner.

The file name is shown in the app, so use a clear name (for example `MY_PATCH_V2.3106`).
