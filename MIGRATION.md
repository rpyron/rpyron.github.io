# Migration Reference

The Squarespace site was migrated to AcademicPages/Jekyll. Active content is
in _pages/, profile settings in _config.yml, and navigation in
_data/navigation.yml. Downloaded images used by the site are tracked under
images/squarespace/; newer portraits, covers, and figures have separate
subdirectories under images/.

Publications were imported from RAP CV.docx, preserving inline formatting in
_pages/publications.md. That page is now edited directly.

The original gar-alligator-txxy.squarespace.com/ scrape is ignored and stays
local. The original Word CV is also outside the repository. Neither is a build
dependency. Archive them separately if historical source material is needed;
do not assume a fresh clone includes them.

The checkout can live anywhere; this desktop uses ~/Projects/Website.
See README.md for setup and publishing, and NOTES.md for remaining work.
