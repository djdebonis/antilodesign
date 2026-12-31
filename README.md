# antilodesign
Website for Antilo Design


## Local development

This repository is a Hugo site using [Pico Corp](https://github.com/PhantomPixelDev/hugo-theme-pico-corp)
as a Git submodule at `themes/hugo-theme-pico-corp`. The layout, content,
data, and images start from the theme's `exampleSite`.

Requires **Hugo 0.146.0 or newer**; standard edition is sufficient. No Node
or Sass toolchain is needed. Verified with Hugo 0.165.0 extended.

After cloning, initialize the pinned theme:

```sh
git submodule update --init --recursive
```

Build production output in `public/`:

```sh
hugo --environment production --minify --cacheDir /tmp/antilo-hugo-cache
```

Start a local preview:

```sh
hugo server --bind 127.0.0.1 --baseURL http://localhost:1313/ --disableFastRender --cacheDir /tmp/antilo-hugo-cache
```

If a running preview reports a `slice bounds out of range` error after content edits,
stop it with Ctrl+C and restart it with the command above. A fresh build can
confirm whether the error is limited to the preview process. `--disableFastRender`
enables full page rebuilds on changes; it does not change production output.

Open http://localhost:1313/. The explicit temporary cache directory also works
inside restricted development environments. Generated output is ignored by Git.
Production configuration remains `https://antilodesign.com/` in `hugo.toml`.

## Demo content and deployment

The site now contains starter copy for Antilo, a Denver, Colorado design and
marketing agency focused on websites, digital and print marketing, SEO, and local
SEO. The example layout is retained. See [DEMO-CONTENT.md](DEMO-CONTENT.md) for
remaining placeholders and the editing guide. Project concepts are illustrative;
team details and testimonials still need real, approved content.

There were no GitHub Actions workflows in the parent repository at setup time.
No deployment workflow has been added. If one is added later, its checkout
step must include `with: { submodules: recursive }` so the theme is available.
No deployment or DNS changes were made.

## Changing prices and the offer name

Every price lives in one file: `data/prices.yaml`. Change it there and it updates on the homepage, services pages, pricing cards, FAQ, and top banner.

1. Open `data/prices.yaml` and change the number. Write it plain: `1500` shows up as `$1,500`.
2. Run `hugo server` and check `/` and `/services/`.
3. Commit and push.

To rename the offer, change the `offer` line in the same file. When the offer ends, set it to `"starting prices"` and the sentences that use it still read correctly.

"Monthly plans from ..." always shows the lowest `monthly_` price, so there is nothing extra to update.

To show a price in new copy, use its name from the file instead of typing the number:

| Where you're writing | Price | Offer name |
| --- | --- | --- |
| Service page, homepage, or services page front matter; `data/faq.yaml`, `data/pricing.yaml`, `data/service_path.yaml`; the banner in `hugo.toml` | `{price:website}` | `{offer}` |
| The body text of any page or post | `{{< price website >}}` | `{{< price offer >}}` |

To add a new price, add a line under `prices` and use its name the same way. If a name is misspelled, the build stops and tells you which one.

The words "introductory price" next to the reviews and UGC videos are ordinary copy, so search for them when you raise those prices. Example budgets in blog posts and client results in case studies are not Antilo prices and stay where they are.

## The free call and your booking link

"Book a free 20-minute call" is the first step across the site. Every one of those buttons leads to the booking box on the Contact page (`/contact/#book`).

To connect your calendar, paste your event link into `url` under `[params.booking]` in `hugo.toml`. The Contact page then shows a "Pick a time" button. While it is empty, the page asks people to fill out the form instead.

The call's length is written in the copy, so search for `20-minute` if you change it.

## Journal posts: featured image and byline

Each post in `content/blog/` has its own featured image. It shows on the Journal page, at the top of the post, and in link previews when someone shares it.

1. Save the image in `assets/images/`. Use 3:2 (1800x1200 is ideal, at least 1200px wide).
2. In the post's front matter, set `image: "images/my-cover.jpg"` and describe it in `imageAlt`.

The byline comes from `author` in the post plus the role in `data/authors.yaml`. Change the role there and every post updates.

## Adding people to the Team page

The Team page (`/team/`) lists everyone in `data/team.yaml`, in file order.

1. Put the person's photo in `assets/images/`, for example `jane-doe.jpg`
   (portrait, at least 800px wide). Without a photo, their initials show.
2. Add an entry to the end of `data/team.yaml`:

   ```yaml
   - name: "Jane Doe"
     role: "Designer"
     image: "images/jane-doe.jpg"
     imageAlt: "Jane Doe, Designer at Antilo"
     bio: "Two or three sentences about Jane."
   ```

3. Optional: for a longer story like David's, create `content/team/jane-doe.md`
   with a `title` and `description` at the top, and add `page: "/team/jane-doe"`
   to their entry. The Team page then links to it.

To remove someone, delete their entry (and their story page, if they have one).

## Founder story layout

David's story lives in `content/team/david-debonis.md` (`/team/david-debonis/`).


Personal photos retain their original filenames in `assets/images/`. Their alt
text and placement notes live in `data/personal_photos.json`. Insert one with
`{{< personal-photo "david_debonis_studious.JPG" >}}` on its own line between
paragraphs. This uses the existing responsive image pipeline, preserves the full
composition, and limits tall photos to a comfortable reading height. The
opening portrait is configured separately in `data/team.yaml`.

Story pages support a portrait beside an introduction, followed by a centered
reading column below both. Place `{{< body-break >}}` on its own line between
Markdown blocks in `content/team/david-debonis.md` to choose where the introduction ends.
Everything after it becomes the lower body; the marker displays no text. Do not
place it inside a list, quote, or other Markdown block. Use one marker per page.
Without a marker, the entire biography remains beside the portrait as before.
Other templates can opt into the same behavior through `utils/split-body.html`,
which returns `intro` and `body` HTML. The theme itself is not modified.

## Contact form behavior

The contact form uses native HTML POST to the Formspree endpoint configured in
`params.contactForm.action` in `hugo.toml`. The local override is
`layouts/_partials/contact-form.html`; no React, server runtime, or third-party
JavaScript is needed. Formspree handles the response and hosted confirmation.
The endpoint is a public form identifier, not an API secret.

Before launch, submit a test inquiry with an email you control and check both
the Formspree dashboard and destination inbox. Verify required-field validation,
confirmation, and any configured spam protection. Dashboard settings and email
delivery are not verified by a local Hugo build.
