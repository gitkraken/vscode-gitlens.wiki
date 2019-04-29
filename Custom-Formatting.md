# Custom Formatting

GitLens supports rich customization options over how commits and files are displayed within GitLens' views. Many of these flexible customizations are expressed as template strings, which can contain replacement placeholders (tokens). Replacement tokens are indicated by the dollar sign and curly braces: `${expression}`. The set of available replacement tokens is dependent upon what is being formatted, a commit or a file.

Examples:
 - `"${author}"` &rarr; `Eric Amodio`
 - `"${author}, ${date}"` &rarr; `Eric Amodio, Jan, 1, 2019`

## Commit Formatting

Template strings for formatting commits support the following replacement tokens:

 - `${id}` &mdash; commit id (sha)
 - `${author}` &mdash; commit author
 - `${email}` &mdash; commit author e-mail
 - `${message}` &mdash; commit message
 - `${ago}` &mdash; relative commit date (e.g. 1 day ago)
   - Date source (authored vs committed) is controlled by the [`gitlens.defaultDateSource` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${date}` &mdash; formatted commit date
   - Date source (authored vs committed) is controlled by the [`gitlens.defaultDateSource` setting (https://github.com/eamodio/vscode-gitlens#general-settings-)
   - Date formatting is controlled by the [`gitlens.defaultDateFormat` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${agoOrDate}` &mdash; relative or formatted commit date controlled by the [`gitlens.defaultDateStyle` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
   - Date source (authored vs committed) is controlled by the [`gitlens.defaultDateSource` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${authorAgo}` &mdash; relative authored date (e.g. 1 day ago)
 - `${authorDate}` &mdash; formatted authored date
   - Date formatting is controlled by the [`gitlens.defaultDateFormat` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${authorAgoOrDate}` &mdash; relative or formatted authored date controlled by the [`gitlens.defaultDateStyle` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
   - Date formatting is controlled by the [`gitlens.defaultDateFormat` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${avatar}` &mdash; commit author avatar
 - `${changes}` &mdash; a commit indicator of adds, changes, renames, and deletes (e.g. 1 file added, 3 files changed, 1 file deleted)
 - `${changesShort}` &mdash; a shortened commit indicator of adds, changes, renames, and deletes (e.g. +1 ~3 -1)
 - `${commands}` &mdash; a set of commit command "buttons"
 - `${committerAgo}` &mdash; relative committed date (e.g. 1 day ago)
 - `${committerDate}` &mdash; formatted committed date
   - Date formatting is controlled by the [`gitlens.defaultDateFormat` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${committerAgoOrDate}` &mdash; relative or formatted committed date controlled by the [`gitlens.defaultDateStyle` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)

## File Formatting

Template strings for formatting files support the following replacement tokens:

 - `${directory}` &mdash; directory name
 - `${file}` &mdash; file name
 - `${filePath}` &mdash; formatted file name and path (e.g. README.md &bull; src)
 - `${originalPath}` &mdash; full file path of the original file, if renamed
 - `${path}` &mdash; full file path
 - `${status}` &mdash; commit status of the file, if any (e.g. Modified)
 - `${working}` &mdash; working tree status indicator of the file, if any (e.g. ✎ ✓)
   - ✎ &mdash; indicates the file has unstaged changes in the working tree
   - ✓ &mdash; indicates the file has staged changes in the working tree