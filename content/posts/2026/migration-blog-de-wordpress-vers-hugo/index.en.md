---
title: 'Migrating from WordPress to Hugo: 14 years of blogging converted in 2 weeks'
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2026/07/migrating-a-blog-from-wordpress-to-hugo/
author: Antoine Rey
categories:
  - experience-report
date: "2026-07-12T09:03:02+02:00"
toc: true
usePageBundles: true
thumbnail: hugo-logo-wide.svg
featureImage: banniere-wordpress-vers-hugo.svg
featureImageAlt: "Migrating from WordPress to Hugo"
summary: |-
  After **14 years on WordPress**, I migrated the **Java & Moi** blog to **[Hugo](https://gohugo.io/)**, a static site generator written in Go.
  In two weeks, the **114 articles**, the **175 comments** and the **taxonomies** were migrated.
  The **[wp2hugo](https://github.com/ashishb/wp2hugo)** tool served as a starting point, then **GitHub Copilot** assisted me throughout the process:
  generating migration/data backfill scripts, customizing the theme and writing the documentation.

  In this post, I share my experience of this migration: the motivations, the steps, the pitfalls I ran into
  and the role the coding agent played in this project.

  ![The new Java & Moi site on Hugo](/2026/07/migration-blog-de-wordpress-vers-hugo/banniere-wordpress-vers-hugo.svg)
tags:
  - hugo
  - wordpress
  - github-copilot
  - github-pages

---

After **14 years** of good and faithful service **on WordPress**, in April 2026 I migrated my blog **[Java & Moi](https://javaetmoi.com/)**
to **[Hugo](https://gohugo.io/)**, a static site generator written in **Go**.

In two weeks, the **114 articles** were migrated.
The **[wp2hugo](https://github.com/ashishb/wp2hugo)** tool served as a starting point, then **GitHub Copilot** helped me complete this migration:
generating migration scripts, backfilling missing data, customizing the Hugo theme and fixing bugs.

In this post, I share my experience of this migration: the motivations, the steps, the pitfalls I ran into and the final result.

The Java & Moi blog on WordPress before the migration:
![screenshot-javaetmoi-wordpress.png](screenshot-javaetmoi-wordpress.png)

The Java & Moi blog after the migration to Hugo:
![screenshot-javaetmoi-hugo.png](screenshot-javaetmoi-hugo.png)

<!--more-->

## Why leave WordPress?

![WordPress logo:left](logo-wordpress.png)

The Java & Moi blog has been around since **February 2012**. Back then, WordPress was the go-to blogging platform.
I had picked it because it was easy, without giving much thought to the choice of tech stack.
I was very happy with it all those years. My only complaint was perhaps having to be online to draft my articles.
Making the most of my long regional train rides through mobile dead zones (no remote work at the time), I would write each article
in a Word document, which I then imported into WordPress using a plugin.
It was a bit tedious, but it worked.

At the end of 2025, I attended a training course on the eco-design of digital services, given by Frédéric Bordage.
When Frédéric brought up the JAMStack and **static sites**, something clicked: why keep using WordPress when I didn't need all its features?
My site is a simple **blog**: I publish technical articles for developers.
The only advanced feature was probably the built-in comments.

While keeping up with tech news, I had already come across blog authors who had started on, or migrated to, more recent static site technologies.
I am thinking for example of **David Lacourt**, who created [the lacourt.dev blog](https://lacourt.dev/) in 2019
with **[Gatsby](https://www.gatsbyjs.com/docs/)**, then quickly migrated to **Sapper** and later **[SvelteKit](https://svelte.dev/docs/kit/introduction)**.
Or **Brice Dutheil**, who told us in 2020 about migrating [the arkey blog](https://blog.arkey.fr/)
from **WordPress** to **[Jekyll](https://jekyllrb.com/)** and then **[Hugo](https://gohugo.io/)**.
Last year, **Adrien Garandel** started [the Dralagen blog](https://dralagen.fr/) on **[Quartz 5](https://quartz.jzhao.xyz/)**, which I had never heard of.

Another highlight of 2025 was my discovery of **Obsidian**, which I already told you about in my previous post
[Revolutionize your note-taking: from the Bullet Journal to Obsidian](/en/2025/10/revolutionize-your-note-taking-from-bullet-journal-to-obsidian/).
I now use Obsidian to organize my personal notes. The native format of Obsidian notes is **Markdown**.
Being able to easily turn my Obsidian Markdown notes into a Markdown blog post would make my life easier.

One last point: **LLMs** speak fluent Markdown. Even though I insist on writing (almost) every sentence of my articles myself,
I frequently call on LLMs for spelling corrections, rewording, adding metadata or
generating illustrations.

## Choosing Hugo

My WordPress site was hosted on an OVH shared server.
![Hugo logo:right](logo-hugo.png)
To keep hosting costs down and make my life simpler, I wanted to host my blog on **[GitHub Pages](https://docs.github.com/fr/pages)**.
When the GitHub repo is public, hosting is **free**. And for a low-traffic personal blog (100 views a day), that was enough.
Hugo quickly emerged as the obvious choice. It is renowned for its speed, and the result speaks for itself: to generate 623 pages,
the local build time on my MacBook is around one second (roughly 800 ms to 1.8 s depending on the cache).

I already had some personal experience with Jekyll, which I had used in 2018 to create the site of
[the Spring Petclinic organization](https://spring-petclinic.github.io/).
I wanted a change. Hugo's ecosystem is mature and comprehensive: themes, modules, shortcodes, templating,
multilingual support (should I ever decide to translate my articles), categories, taxonomies, tags...

As for the theme, I chose **[Hugo Clarity](https://github.com/chipzoller/hugo-clarity)** (the one by Chip Zoller) for its clean design,
its handling of tags and categories, its table of contents in the sidebar, its image handling and its built-in search bar.

In the following sections, I walk you through the main steps of the migration.


## Step 1 - Initial conversion with wp2hugo

The **[wp2hugo](https://github.com/ashishb/wp2hugo)** tool converts a WordPress export (XML file + media download) into a Hugo site.
It generates:

- One Markdown file per article with the YAML front matter (title, date, categories, tags)
- The WordPress metadata (`post_id`, `guid`, `_edit_last`...) preserved in the front matter
- The images referenced in the articles, downloaded into `static/wp-content/uploads/` (which I then moved into the page bundles).

The raw output of wp2hugo then required substantial cleanup and reformatting.
As is often the case, these automatic conversion tools do the bulk of the work (probably 90% here).
But some manual tasks remain to fix the imperfections and artifacts of the automatic conversion:

- Badly formatted **HTML tables**, later converted to Markdown syntax
- **Code blocks** with incorrect or empty language tags
- **Double curly braces** `{{ }}` generated by wp2hugo for line breaks and replaced with `<br>`
- Broken **hyperlinks** in the summaries
- `wp-content/uploads/` **image paths** to fix (relative and absolute URLs)

## Step 2 - Configuring the Hugo Clarity theme

The **[Hugo Clarity](https://github.com/chipzoller/hugo-clarity)** theme was installed as a **Git submodule**. Very handy.

The theme is configured in the various [TOML](https://en.wikipedia.org/wiki/TOML) files located in the `config/_default/` directory:
- Site name and RSS feed activation in `hugo.toml`
- Menus and links to social networks (GitHub, Twitter/X, LinkedIn) in `menus/menu.fr.toml`
- Activation of the **search bar**, the **table of contents** and the **featured posts** in `params.toml`

The Hugo Clarity theme was then adapted to:
- Add the **Java & Moi banner** above the navigation bar, with a partial override of the header in `layouts/partials/header.html`
  and a CSS adjustment in `assets/sass/_custom.sass`
- Customize the **sidebar** with the **Devoxx France** and **Java Blogs** widgets, through a partial override of the sidebar in `layouts/partials/sidebar.html`
- Set up the **favicon** ☕ (very important)

## Step 3 - Restructuring the content

### Organizing into page bundles

WordPress stored all the images in the `wp-content/uploads/YYYY/MM/` subdirectory.
![Hugo project tree:right](arborescence-projet-hugo-part1.png)
![Hugo project tree:right](arborescence-projet-hugo-part2.png)
In Hugo, I adopted **[page bundles](https://gohugo.io/content-management/page-bundles/)** for most of the posts:
each article that references images becomes a directory containing an `index.md` (the article's content) and its co-located images.

Generated by GitHub Copilot, the shell script
[`migrate_to_page_bundles.sh`](https://github.com/arey/javaetmoi/blob/v1.0.0/scripts/migrate_to_page_bundles.sh) automates this conversion:

1. Creating the bundle directory
2. Running `git mv` from the `.md` file to `index.md` (to preserve the Git history)
3. Copying the images from `static/wp-content/` to the bundle
4. Replacing the `wp-content/uploads/...` paths with just the file name
5. Fixing the image paths in the `summary` (absolute paths are required for rendering on the home page)
6. Adding `usePageBundles: true` to the Markdown front matter

In the end, **93 articles** use page bundles and **21 articles** without images remain as flat `.md` files.

I am deliberately keeping this script for readers of this post who would like to migrate their WordPress blog to Hugo.

### Organizing by year

The 114 articles were moved into subdirectories matching their year of publication (e.g. `content/posts/2012/`, `content/posts/2026/`).
This layout makes it easier for me to find my way around the "source code".

## Step 4 - Proofreading the articles

Each article has been (or will be) proofread individually to fix the artifacts of this automatic migration:

- Replacing the `{{</* figure src="image.png" alt="alternative text" */>}}` syntax with the standard Markdown syntax `![alt](image.png)`
- Converting the inline code syntax (Markdown backticks)
- Checking the cover images (`featureImage`) and the thumbnails (`thumbnail`)
- Cleaning up multi-line summaries in the front matter
- Updating image descriptions for **accessibility** (`alt` attribute)

## Step 5 - Migrating the comments to Giscus

WordPress stored the comments in a MySQL database.
![Giscus logo:right](logo-giscus.png)
A static site necessarily needs an external solution.
I settled on **[Giscus](https://giscus.app/)**, which uses (hijacks?) **GitHub Discussions** to store comments.

The Python script [`import_comments_to_giscus.py`](https://github.com/arey/javaetmoi/blob/v1.0.0/scripts/import_comments_to_giscus.py)
was generated to automate the import:
- Reading the comments exported from WordPress (YAML file)
- Creating one **GitHub Discussion** per article through GitHub's GraphQL API
- Importing each comment as a **reply** to the discussion, with the original author's name and the date
- Supporting **nested replies** (comments on comments)
- **Resuming after an error** thanks to a JSON state file (`import_state.json`)

In total, **175 comments** were imported into **44 GitHub discussions**.
The only downside: the comments are posted under my GitHub username and not under the original author's name.

Once again, I am deliberately keeping this script for readers of this post who would like to migrate their WordPress comments to Giscus.

## Step 6 - Redirecting the WordPress URLs

A 14-year-old blog means hundreds of URLs indexed by Google. I made sure that no existing link would end up as a 404.

### Article URLs

The article URLs were kept exactly the same thanks to the `url` field of the Hugo front matter:

```yaml
url: /2025/06/de-spring-data-jpa-a-jooq/
```

### Taxonomies

A few adjustments were needed.
WordPress used `/tag/` and `/category/` (singular) whereas Hugo uses `/tags/` and `/categories/` (plural).
In addition, WordPress stripped the accents from category slugs whereas Hugo keeps them.

The Python script
[`generate_wordpress_taxonomy_redirects.py`](https://github.com/arey/javaetmoi/blob/main/scripts/generate_wordpress_taxonomy_redirects.py)
generates **static HTML redirect pages** with `<meta http-equiv="refresh">`:

```html
<meta http-equiv="refresh" content="0; url=/categories/retour-dexpérience/">
```
Since GitHub Pages does not support server-side redirects (no `.htaccess` or `nginx.conf`),
these client-side HTML redirect pages are the only option I found.
I'm open to any suggestion for improving this mechanism.

## Step 7 - Deploying to GitHub Pages

Deployment was configured with the [hugo.yaml](https://github.com/arey/javaetmoi/blob/v1.0.0/.github/workflows/hugo.yaml) **GitHub Actions workflow**.
On every Git push to the `main` branch, the workflow:

1. Clones the repository with the theme submodule
2. Installs Hugo Extended (required for SASS compilation)
3. Runs `hugo --minify` to generate the site in the `public/` directory
4. Deploys the content to GitHub Pages

The site was temporarily available at [https://arey.github.io/javaetmoi/](https://arey.github.io/javaetmoi/).


## Step 8 - Switching the DNS

The last step was to reconfigure the DNS records of the `javaetmoi.com` domain, hosted at OVH, to point to GitHub Pages.

Before using the `javaetmoi.com` domain name, GitHub recommends proving ownership through a dedicated **TXT** record
(`_github-pages-challenge-arey.javaetmoi.com`) generated from the GitHub account settings.
This verification prevents another GitHub user from taking over the domain for their own site.

Next comes the configuration of the DNS records.
An apex domain (without a subdomain) such as `javaetmoi.com` cannot use a simple **CNAME**.
You first have to link the domain to an IP address.
GitHub Pages requires you to declare **4 A records** pointing to its official IP addresses
(be sure to add all 4 addresses, not just the first one as I initially did):
```text
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

You can then link the domain name `www.javaetmoi.com` to another domain name, `arey.github.io`, with a **CNAME** record.

The [GitHub Pages documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
describes the full procedure.

Once the DNS changes have propagated (within a few minutes in my case, but it can take up to 24 hours),
GitHub automatically generates the HTTPS certificate and
the URL `https://arey.github.io/javaetmoi/` now redirects to `https://javaetmoi.com/`.


## The role of GitHub Copilot

![GitHub Copilot logo:right](github-copilot.svg)

As an open source developer, I get a GitHub Copilot Pro license from Microsoft free of charge.
I took advantage of a week off to embark on this migration work, on which I wanted to spend
as little time as possible. Being able to count on GitHub Copilot's **agent mode** at any time to
help me through the various steps is what got me to take the plunge.

Speaking of water, I tracked neither the number of Premium requests (the billing model in force at the time)
nor the number of tokens. But I do wonder whether the resources saved by decommissioning my WordPress site
and moving to more frugal hosting will offset the inference of the LLMs used during this migration.
That is the great unknown.

As you will have noticed in the various migration steps, Copilot assisted me in 3 areas:

### Large-scale content fixes

After the initial conversion by **wp2hugo**, the content needed many fixes and adjustments to:
- Convert the remaining HTML tables to Markdown syntax
- Fix the code blocks (language, indentation)
- Replace the double curly braces with `<br>`
- Normalize the hyperlinks

### Writing scripts

The shell and Python migration scripts were generated by Copilot:
- [import_comments_to_giscus.py](https://github.com/arey/javaetmoi/blob/v1.0.0/scripts/import_comments_to_giscus.py):
  imports the WordPress comments into GitHub Discussions through the GraphQL API
- [generate_wordpress_taxonomy_redirects.py](https://github.com/arey/javaetmoi/blob/v1.0.0/scripts/generate_wordpress_taxonomy_redirects.py):
  generates the redirects for the old WordPress taxonomy URLs
- [migrate_to_page_bundles.sh](https://github.com/arey/javaetmoi/blob/v1.0.0/scripts/migrate_to_page_bundles.sh):
  converts flat `.md` files into Hugo page bundles

### Customizing the theme

I asked Copilot to help me adapt the visual identity and override the templates of the Hugo Clarity theme:
- Override of `header.html` for the banner and the sticky navigation
- Override of `sidebar.html` for the custom widgets
- Override of `image.html` to support page bundles and SVGs
- Custom SASS styles in `_custom.sass`

## Conclusion

Migrating my WordPress blog to Hugo was a success. That's one thing off my plate.
Writing a new article now boils down to writing a Markdown file in IntelliJ, committing it and pushing it to GitHub. Nothing could be simpler.
Because it is static, the blog is **faster**, **cheaper to host** (I only pay for the domain name) and,
in my opinion, **more pleasant to maintain** for a dev.

Personally, it allowed me to build up my Hugo skills.
With [PR #522](https://github.com/chipzoller/hugo-clarity/pull/522), I was even able to **contribute to the Hugo Clarity theme** by fixing a bug with SVG images.

**GitHub Copilot** played a decisive role in this migration.
I probably wouldn't have embarked on this adventure at that point without it.
Its ability to handle repetitive tasks across a large number of files, write automation scripts and
customize Hugo templates makes it a valuable ally for this kind of project.
With or without AI, automating repetitive and tedious tasks saves a considerable amount of time.

**Since the migration, I have published 4 articles on the blog**.
I haven't needed to **update Hugo** yet, but it's something I need to plan and perhaps even automate.

If you are considering migrating your own WordPress blog to Hugo, I hope you will find this experience report useful.
The complete source code of the blog is available on GitHub: [arey/javaetmoi](https://github.com/arey/javaetmoi).

## Resources

- [Hugo - Official documentation](https://gohugo.io/documentation/)
- [Hugo Clarity - GitHub theme](https://github.com/chipzoller/hugo-clarity)
- [wp2hugo - WordPress to Hugo migration tool](https://github.com/ashishb/wp2hugo)
- [Giscus - Comment system based on GitHub Discussions](https://giscus.app/)
- [GitHub Pages - Documentation](https://docs.github.com/en/pages)
- [GitHub Copilot - Documentation](https://docs.github.com/en/copilot)
