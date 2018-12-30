Jekyll is all about modularity. Therefore, it allows for the themes to be separate from the content. This theme supports three types of installation.

1. As a Ruby Gem
2. As a GitHub remote theme
3. A fork of this repository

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

4. Create two pages, [`about.md`](https://github.com/theramiyer/typographical/blob/master/_pages/about.md) and [`archive.html`](https://github.com/theramiyer/typographical/blob/master/_pages/archive.html) under `_pages`. Copy the code from this repository. Not doing this will result in broken links in the navigation.

Update generally happens through the Gemfile. When you perform a gem update, or bundle install (if you use bundler), gem metadata is fetched from https://rubygems.org. You would notice a Gemfile.lock file created within the home directory of your repository. This file controls the gem version as well. If you would like a certain gem updated, you may have to change the version in this file, or, rather, rename Gemfile.lock to something else, and then run bundle install.

Test the site locally first. This is always recommended. Of course, if you simply use the stock theme, you shouldn't have to worry about the file. You can simply delete it and run bundler.