# dreamvu.github.io

Keeps the old apt address `https://dreamvu.github.io/ppa/` working after `DreamVu/ppa` moved to
`DreamVu-AI/ppa` (29 Dec 2026). Holds only the apt index, KEY.gpg, dreamvu.list and .deb files.
Large model/engine files are not here: package scripts fetch them from github.com/DreamVu/ppa/blob/...,
which redirects to DreamVu-AI/ppa. Do not create a repo named DreamVu/ppa (it would break that redirect).
