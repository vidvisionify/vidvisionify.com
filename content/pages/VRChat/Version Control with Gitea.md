---
publish: true
draft: "true"
created: 2026-07-15T02:19:08.409-05:00
modified: 2026-11-16T03:40:55.061-06:00
published: 2026-11-16T03:40:55.061-06:00
tags:
  - VRChat
---

https://gummidot.notion.site/Local-Unity-Project-Backups-with-Git-20c23187a37780b1b035d9484099b711

[https://wiki.virtualabs.cloud/guides/VRChat/vrchat-version-control-guide](https://web.archive.org/web/20251105041005/https://wiki.virtualabs.cloud/guides/VRChat/vrchat-version-control-guide)

On my [[TARDIS NAS|NAS]] I setup Gitea to start running version control on my Unity projects.
This requires a big ol' .gitignore

New project process:

- New repository in Gitea
- Use Github Desktop to create a folder
- Update .gitignore and .gitattributes
- Copy project files into new local folder
  - Assets
  - Packages
  - ProjectSettings
- Commit files and push.

Making changes:

- Start a new branch

'Releases' are Uploaded, and backups
