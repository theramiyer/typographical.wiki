Jekyll is all about modularity. Therefore, it allows for the themes to be separate from the content. This theme supports three types of installation.

1. As a Ruby Gem
2. As a GitHub remote theme
3. A fork of this repository

In the interest of simplicity, we assume that you are starting a fresh blog.

## Install as a Ruby Gem

This is the recommended method, not only because it is highly straight-forward, but also because all the updates made to the theme can automatically flow to your site.

1. Add this line to your Jekyll site's `Gemfile`:

```ruby
gem "typographical"
```

2. Install the gems and dependencies:

```bash
$ bundle
```

3. And add this line to your Jekyll site's `_config.yml`:

```yaml
theme: typographical

permalink: /:year-:month-:day/:title
paginate: 5
```

Remove any other `theme:` lines in your `_config.yml`

4. Create two pages, `about.md` and `archive.md` under `_pages` with empty YAML. Not doing this will result in broken links in the navigation bar.

Update generally happens through the Gemfile. When you perform a gem update, or bundle install (if you use bundler), gem metadata is fetched from https://rubygems.org. You would notice a Gemfile.lock file created within the home directory of your repository. This file controls the gem version as well. If you would like a certain gem updated, you may have to change the version in this file, or, rather, rename Gemfile.lock to something else, and then run bundle install.

Test the site locally first. This is always recommended. Of course, if you simply use the stock theme, you shouldn't have to worry about the file. You can simply delete it and run bundler.

## Install as a remote theme

GitHub Pages supports remote themes. That is, you can directly link theme files from a repository without having to worry about designing the site or setting up the theme.

The only requirement here is that your blog should be hosted off of GitHub Pages.

1. Add the following lines to your `Gemfile`:

```bash
gem "jekyll-remote-theme"
gem "jekyll-paginate"
```

2. Install the gems:

```bash
$ bundle
```

3. In your `_config.yml`, add the following:

```bash
remote_theme: theramiyer/typographical

permalink: /:year-:month-:day/:title
paginate: 5

plugins:
  - jekyll-paginate
  - jekyll-remote-theme
```

4. Remove any other `theme:` or `remote_theme:` lines.
5. Create two pages, `about.md` and `archive.html` under `_pages`. Copy the code from this repository. Not doing this will result in broken links in the navigation.

## Install as a fork

The traditional method is to fork the theme repository and then tweak it the way we want it. If you have some experience with Jekyll or know how it works, you should be comfortable doing this.

1. Fork the repository.
2. Delete the typographical.gemspec file.
3. Configure the `Gemfile`. You should basically copy the names of the gems from the `gemspec` file and add them to the `Gemfile` in the appropriate format.

Here is a sample `Gemfile`.

```
source "https://rubygems.org"

gem "jekyll"
gem "jekyll-sitemap"
gem "jekyll-gist"
gem 'jekyll-mentions'
gem 'jekyll-feed'
gem 'jekyll-seo-tag'
gem 'jekyll-paginate'
```

Also, here is a sample `_config.yml`:

```yaml
# Site settings
title:          My Site
description:    "A collection of stories."
url:            "https://my.doma.in"

future: false

# Author
author:
  name:         My Name
  url:          https://doma.in
  email:
  google_plus:  +MyPlusId

# Build settings
markdown:       kramdown
include:
  - _pages

theme: typographical

# Permalinks
permalink:      /:year/:month-:day-:title/
paginate:       5

# Social
facebook:
twitter: mytwitterid
podcasturl:
```
