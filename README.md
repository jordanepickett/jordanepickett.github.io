# Portfolio

A single static page. No dependencies or build step.

## Preview

Open `index.html` in a browser, or run from this directory:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Content

Edit the name, introduction, and project descriptions in `index.html`.
There is a marked spot for contact links below the introduction.

For each demo, replace its `.demo-placeholder` element with the commented
`<video>` element immediately below it. Create a `media/` directory and add
`engine.mp4` and `clustering.mp4` (H.264 MP4 for broad browser support).
The video controls allow visitors to pause the looping demos.

## Resume

Replace `resume.pdf` to update the resume. The homepage links to `resume/`,
which displays the PDF and includes direct open and download links.

## GitHub Pages

Push the contents of this folder to a GitHub repository. In the repository's
**Settings → Pages**, choose **Deploy from a branch**, then select your branch
and **/ (root)**. Relative asset paths also work for project sites hosted under
`username.github.io/repository/`.
