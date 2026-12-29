# Third-party notices

This repository redistributes the following third-party material. It is **not** covered by the MIT licence in
[`LICENSE`](LICENSE); each item keeps its own licence.

## Fonts (SIL Open Font License 1.1)

The site serves a self-hosted Latin subset of the Inter variable font, obtained through [Fontsource](https://fontsource.org).
The licence texts sit in `static/fonts/` and are served with the site.

| Font | Copyright | Licence text |
|------|-----------|--------------|
| Inter | Copyright (c) 2016 The Inter Project Authors (https://github.com/rsms/inter) | [`static/fonts/OFL-Inter.txt`](static/fonts/OFL-Inter.txt) |
| Space Grotesk | Copyright 2020 The Space Grotesk Project Authors (https://github.com/floriankarsten/space-grotesk) | [`static/fonts/OFL-Space-Grotesk.txt`](static/fonts/OFL-Space-Grotesk.txt) |

Space Grotesk is not served as a font. The "K" in the favicon is an outline taken from Space Grotesk Bold and is
distributed under the same licence.

## Icons: Bootstrap Icons (MIT)

The GitHub, LinkedIn, envelope and RSS icons in `assets/icons/` come from [Bootstrap Icons](https://icons.getbootstrap.com/)
v1.11.3, Copyright (c) 2019-2024 The Bootstrap Authors, MIT licence: [`assets/icons/LICENSE`](assets/icons/LICENSE).
GitHub and LinkedIn are trademarks of their respective owners; the icons are used only to link to the owner's own
profiles.

## Diagrams: AWS Architecture Icons

The diagrams in `assets/diagrams/` embed three icons (Amazon CloudFront, Amazon S3, AWS Identity and Access Management)
from the [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/), Copyright (c) Amazon Web Services, Inc.,
embedded unmodified and scaled only. AWS states on that page that it allows customers and partners to use these assets
to create architecture diagrams, and its [trademark guidelines](https://aws.amazon.com/trademark-guidelines/) ask that the
logos are not altered and that use does not imply endorsement. The icons remain AWS's property and are not covered by any
licence in this repository. AWS, Amazon S3, Amazon CloudFront and AWS Identity and Access Management are trademarks
of Amazon.com, Inc. or its affiliates. This site is not affiliated with or endorsed by AWS.

## AWS Certification badges

The badge images `assets/images/aws-*.png` are the site owner's own AWS Certification digital badges, issued through
[Credly](https://www.credly.com/), unmodified and scaled only. Each one links to its public Credly page. They remain the
property of Amazon Web Services, Inc. and are not covered by any licence in this repository: please don't reuse them.

## Build and infrastructure tools (not redistributed)

[Hugo](https://gohugo.io/) (Apache-2.0), Terraform and its providers, and the GitHub Actions used by the workflow are
run at build or deploy time and are not included in this repository.
