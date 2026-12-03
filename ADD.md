# ADD Individual Solutions Ltd's craft-i18n

This fork of storytold/craft-i18n holds the interface translations for the ADD apps (ADD Photo,
ADD Launcher and the others), which are renamed forks of storytold's Craft apps.

Branch `add-apps-<rev>` is upstream's commit `<rev>` with the products renamed in the catalogs,
their file names and the checker (PhotoCraft -> ADD Photo, `photocraft.tsv` -> `add-photo.tsv`,
and so on, with the same rules as the apps), plus ADD's own rows. An ADD app pins one commit of
such a branch in its `craft-i18n.rev`.

- `add-apps-e56d262`: upstream e56d26244bbac099bfd42e23fb12f78a4be418a7, plus a complete Romanian
  catalog for ADD Photo (`locales/ro/add-photo.tsv`), since 2026-12-01 for ADD PDF
  (`locales/ro/add-pdf.tsv`, the strings of ADD PDF 0.22) and, since 2026-12-02, for ADD Ani
  (`locales/ro/add-ani.tsv`, the strings of ADD Ani 0.3.0). Since 2026-12-03 the word processor's
  catalogs are `add-writer.tsv` ("ADD Writer", the product's final name; they were first renamed
  `add-word.tsv`), and the launcher tagline row's context is `add-writer`.

The translations stay MIT OR Apache-2.0, Copyright (c) 2026 ArtCraft Team and the craft-i18n
contributors; ADD's changes are Copyright (c) 2026 ADD Individual Solutions Ltd under the same
licences. Not made or endorsed by the ArtCraft Team.
