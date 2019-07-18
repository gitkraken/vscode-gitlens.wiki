GitLens supports rich customization options over how commits and files are displayed within GitLens' views. Many of these flexible customizations are expressed as template strings, which can contain replacement placeholders (tokens). Replacement tokens are indicated by the dollar sign and curly braces: `${token}`. The set of available replacement tokens is dependent upon what is being formatted, a [commit](#commit-tokens) or a [file](#file-tokens). Any spaces in the template strings will be preserved.

**Examples:** (spaces are shown as `·`)
 - `"${author}"`
   - &rarr; `Eric·Amodio`
 - `"${author},··${date}"`
   - &rarr; `Eric·Amodio,··Jan,·1,·2019`

### Token Formatting

Template string tokens can additionally contain non-word characters surrounding the token within the token expression, e.g. `${ token!}`. This allows for both conditional spacing and formatting, since the additional characters are only included if the token itself isn't empty. Also, just as with spaces in the template strings themselves, any spaces in the token expression will be preserved.

**Examples:** (spaces are shown as `·`)
 - `"${directory}${··←··originalPath}"`
   - &rarr; `src/app`
   - &rarr; `src/app··←··src/index.html`
 - `"${changes··•··}${author},·${agoOrDate}"`
   - &rarr; `+1·~3·-0··•··Eric Amodio,·1·day·ago`
   - &rarr; `Eric·Amodio,·1·day·ago`

#### Formatting Directives

Template string tokens expressions can also contain a formatting directive. A directive must be preceeded by a vertical bar `|` and use the structure `${token|number?-}`:
 - `number` &mdash; specifies the length of the replacement string; the string will be truncated or padded as needed
 - `?` &mdash; indicates that whitespace can be reclaimed between this token and the next one
 - `-` &mdash; specifies left-padding instead of the default right-padding

Note, `?` and `-` cannot be used within the same token.

In the example below, the _commit message_ will be truncated or right-padded to `40` characters and _relative commit date_ will be truncated or left-padded to around `14` characters. Because of the `?` any whitespace between the two tokens can be reclaimed so that the _relative commit date_ could expand beyond `14` characters, if needed and the _commit message_ was less than `40` characters. Overall the combined length will always be `55` characters (40 + 1 + 14), but how much whitespace can be reclaimed is dependent on the actual length of the tokens.

**Example:** (spaces are shown as `·`)
 - `${message|40?}·${ago|14-}`
   - &rarr; `Uncommitted Changes···················a few seconds ago`
   - &rarr; `A long commit message describing the ch…······1 day ago`
   - &rarr; `A long commit message describing the ch…·over 10 years…`

## Commit Tokens

Template strings for formatting commits support the following replacement tokens:

 - `${id}` &mdash; commit id (sha)
 - `${author}` &mdash; commit author
 - `${email}` &mdash; commit author e-mail
 - `${message}` &mdash; commit message
 - `${ago}` &mdash; relative commit or authored date (e.g. 1 day ago)
   - Date source (authored vs committed) is controlled by the [`gitlens.defaultDateSource` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${date}` &mdash; formatted commit or authored date
   - Date source (authored vs committed) is controlled by the [`gitlens.defaultDateSource` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
   - Date formatting is controlled by the [`gitlens.defaultDateFormat` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${agoOrDate}` &mdash; relative or formatted commit or authored date controlled by the [`gitlens.defaultDateStyle` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
   - Date source (authored vs committed) is controlled by the [`gitlens.defaultDateSource` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${authorAgo}` &mdash; relative authored date (e.g. 1 day ago)
 - `${authorDate}` &mdash; formatted authored date
   - Date formatting is controlled by the [`gitlens.defaultDateFormat` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${authorAgoOrDate}` &mdash; relative or formatted authored date controlled by the [`gitlens.defaultDateStyle` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
   - Date formatting is controlled by the [`gitlens.defaultDateFormat` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${committerAgo}` &mdash; relative committed date (e.g. 1 day ago)
 - `${committerDate}` &mdash; formatted committed date
   - Date formatting is controlled by the [`gitlens.defaultDateFormat` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${committerAgoOrDate}` &mdash; relative or formatted committed date controlled by the [`gitlens.defaultDateStyle` setting](https://github.com/eamodio/vscode-gitlens#general-settings-)
 - `${tips}` &mdash; an indicator if the commit is a tip of any branches or tags
 - `${changes}` &mdash; a commit indicator of adds, changes, renames, and deletes (e.g. +1 ~3 -0) &mdash; not always available
 - `${changesShort}` &mdash; a shortened commit indicator of adds, changes, renames, and deletes (e.g. +1~3) &mdash; not always available
 - `${avatar}` &mdash; commit author avatar &mdash; only available in hovers
 - `${commands}` &mdash; a set of commit command buttons &mdash; only available in hovers

## File Tokens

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