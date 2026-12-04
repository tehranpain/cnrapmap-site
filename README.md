# CN Rap Map publishing preview

This repository serves an isolated preview of the public Chinese Rap Map website.
It contains only the deployment workflow. Site releases contain the allowlisted
files already intended for browsers and the public live-data interface. No
development source archive, data collectors, workspace files, or credentials
belong here.

Run the deployment workflow on `main` with the approved release tag and the
SHA-256 of its `public-site.zip` asset. The preview is not intended for indexing
and uses separate browser settings from the production site.
