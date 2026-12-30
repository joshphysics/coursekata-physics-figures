# CourseKata physics figures

This public repository serves finished figures for the CourseKata physics book and notebooks. Anyone can view them without signing in. Publish only assets intended for public use.

| Repository | What belongs there |
| --- | --- |
| Private `coursekata-physics` | Editable TikZ and Python sources, the SVGs used in the book in `diagrams/<chapter>/`. Book text in `<chapter>/<section>.md`. |
| Public `joshphysics/coursekata-physics-figures` (here) | Finished images on `main`, organized by chapter. Drop the leading `diagrams/` from the source path. |

**For authors and agents** — Edit the source in the private book repo, preview locally, then publish the approved image here. A push to this repository can change a figure in every book release that already links to it. For a draft or a release-specific change, use a new filename and test it on the intended book branch first.

## Link a figure in the book or a notebook

These instructions adapt [CourseKata’s example README](https://github.com/coursekata/physics-files#readme) to this repository. Use the raw URL for the file on `main`. A GitHub page containing `/blob/main/` displays a file viewer.

```text
https://raw.githubusercontent.com/joshphysics/coursekata-physics-figures/main/<path-to-file>
```

For a root-level file such as `pendulum.png`, replace `<path-to-file>` with the filename alone. For a nested file, include every folder, e.g. `figures/pendulum.png`. Those paths are illustrative. Match capitalization exactly. Prefer lowercase names with hyphens and encode any spaces as `%20`.

In a Markdown cell in a notebook, or in ordinary Markdown, use an image link. This example uses a published figure.

```markdown
![A heat pump uses work to transfer heat from a cold region to a hot region.](https://raw.githubusercontent.com/joshphysics/coursekata-physics-figures/main/power-cooling-heating/heat-pump-abstract-sketch.svg)
```

In the book, use centered HTML to control the width. Preserve the surrounding section’s style and describe the physics in the alt text. For a fixed width in a notebook, use an attribute such as `width="600"`.

```html
<p align="center" style="text-align: center;"><img src="https://raw.githubusercontent.com/joshphysics/coursekata-physics-figures/main/power-cooling-heating/heat-pump-abstract-sketch.svg" width="50%" alt="A heat pump uses work to transfer heat from a cold region to a hot region." /></p>
```

Static and animated SVGs use the same markup. Keep one readable Markdown file per section. The public URL replaces the old base64 and `.md.in` workflow. A relative path into the private repo will be inaccessible to readers.

## Create or revise a figure

1. In the private repo, check the current branch and working tree. Locate the figure in the section Markdown and search for other uses of the same filename. For a new figure, choose the chapter directory that matches the book.
2. Edit the original `.tex` or Python generator. For a new TikZ drawing, start with a similar figure such as `heat-pump-abstract-sketch.tex`. Keep the black-and-white line style, Montserrat labels, and the book’s math notation. Document the build command and any data sources in the source file.
3. Build the figure and review it at its intended width. Check labels, arrows, contrast, and any animation over a full loop. Share a local preview for review before publishing.

### Build the book figures

From the private book repository root, run `python3 diagrams/build.py` with Python 3.9+ and a TeX installation including TikZ, standalone, Montserrat, `latex` and `dvisvgm`. The script generates intermediate files in a temporary directory and writes finished SVGs to the chapter folders. It does not publish anything.

See `diagrams/README.md` in the private repository for the source files and shared templates. Review both the question and feedback versions after editing the temperature scales. After editing `vapor_flow.py`, check the steam engine and refrigerator animations together.

Keep local previews and unused alternatives out of this public repo. Before removing a figure, check all book branches and any notebooks that might link to it. Previous versions can be recovered from Git history.

## Publish and verify

Use the GitHub upload interface to commit the approved image at the matching path on `main`, or use Git. The following example assumes sibling checkouts and starts at the private book repository root. Adjust the paths for your setup. Confirm the public remote and branch, and resolve any unrelated changes before proceeding.

```sh
figures=../coursekata-physics-figures
file=power-cooling-heating/heat-pump-abstract-sketch.svg
git -C "$figures" remote -v
git -C "$figures" status -sb
git -C "$figures" switch main
git -C "$figures" pull --ff-only
mkdir -p "$figures/$(dirname "$file")"
cp "diagrams/$file" "$figures/$file"
git -C "$figures" add -- "$file"
git -C "$figures" diff --cached --stat -- "$file"
git -C "$figures" commit -m "Publish $file" -- "$file"
git -C "$figures" push origin main
```

1. Open the raw URL signed out. To verify the published bytes against your local file, run the following in the same shell.

   ```sh
   url="https://raw.githubusercontent.com/joshphysics/coursekata-physics-figures/main/$file"
   curl -fsSL "$url" | cmp - "diagrams/$file"
   ```

2. In the private book repo, update the relevant section on the working branch. When replacing a hand-drawn image, preserve the old tag in an HTML comment and leave one active image. If you reused the same path, the URL stays unchanged. Check alt text and nearby explanations. Cached copies can take a few minutes to refresh.
3. Review and commit the book changes, editable sources and associated generated files together on the book branch. Publishing a figure here does not commit or publish the book.
4. Preview the section in CourseKata. Check sizing and motion. For question feedback, test before and after submitting an answer. Images in feedback have previously caused explanations to appear early. A working raw URL alone cannot confirm that feedback stays hidden.
