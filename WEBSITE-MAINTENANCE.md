# Academic website maintenance

## Current release
The first public release uses checked-in static HTML in docs/ generated from the staged Quarto page sources using a lightweight HTML renderer, because the current deployment environment does not have Quarto installed. This is not a Quarto render. The approved PDF is copied as the same Git blob to docs/Zhijie_CV.pdf and docs/CV.pdf (legacy URL). Original portrait and publication records are retained.

GitHub Pages source: main /docs (confirmed by the repository owner). Default project URL: https://jayhan4869.github.io/hanzhijie.github.io/

## Future updates
The QMD files and CV.md are the editable sources. Add one dated QMD record per new activity in activities/. To return to the normal Quarto workflow, install Quarto, run quarto render from the repository root, verify all generated docs/ pages, the portrait, PDF, links and mobile layout, then commit the sources and docs/ together. Verify the actual Pages deployment after merging. Do not treat the static initial release as proof of a successful Quarto build.

Keep the public CV and website consistent with the approved CV master. Update publication and presentation status only after checking the evidence. The three original WeChat announcements are listed together until their exact correspondence to the activities is confirmed. No attendance numbers have been added. Keep private drafts and supporting evidence outside the public repository.
