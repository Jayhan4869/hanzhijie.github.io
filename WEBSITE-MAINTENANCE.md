# Academic website maintenance

This branch is a staged source revision, not a verified live release. Before merging:
1. Replace root Zhijie_CV.pdf with the author's approved Zhijie_CV_KCL.pdf. Expected Git blob SHA: 3bb136d3e0bbd8104bae0ea446a56b6bc437bccc. Do not publish the older PDF as the new CV.
2. Confirm actual GitHub Pages source and site URL (default project URL is https://jayhan4869.github.io/hanzhijie.github.io/).
3. Run quarto render from the repository root and verify generated docs/ pages, portrait, links, PDF and mobile layout. Commit docs/ alongside sources, preserve all other historical resources, then merge and verify the live website.
4. Check the three WeChat announcements against their event titles before assigning individual links. No attendance numbers have been added.

## Updates
Add one dated QMD record per new activity in activities/. The homepage and activity page list it automatically. Update research and publication records only after confirming status. Keep public CV and website consistent with the approved CV master. Keep private drafts and supporting evidence outside the public repository.
