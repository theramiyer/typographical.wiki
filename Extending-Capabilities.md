The theme comes pre-built with some more features.

1. Google attribution
2. Google Analytics
3. Custom feed with only the first paragraph in case you don't want the feed to include everything.
4. Related posts, based on tags.
5. Read time for each post on the home roll.
6. Facebook, Twitter and podcast links.

All of this configuration can be done in the `_config.yml` file. First, ensure you go through [[Installation|Installation]].

To add Google attribution, replace the value of the `google_plus` key under the author key.

## Google Attribution

```yaml
author:
  name: Iron Man
  url: https://ironman.movie
  google_plus: IronManOfficial
```

## Google Analytics

To add Google Analytics to your site, add a `google_analytics` key to the config.

```yaml
google_analytics: UA-########-#
```

## Adding and customising the feed

The jekyll-feed gem takes care of generating the entire feed for you. If you would like the feed to be automatically generated, there is no need to do anything, as long as you created a `Gemfile` as described in [[Installation|Installation]]. The `Gemfile` contains `jekyll-feed` as one of the gems and this gem will generate a feed XML at the root of your site.

However, the feed that the `jekyll-feed` gem generates contains the complete post. This is not what some of us don't want. We would only like the first paragraph be output in the feed XML. In that case, copy the XML file from this repository and add it to the root of your site. There is no need to edit the `Gemfile`.

If you would like the feed file to be smaller, for some reason, you could limit the number of posts that are output in the feed. To do this, add a new key in `_config.yml`, called, `feedlimit`. This key takes an integer as input and generates that many number of items in the feed.

```yaml
# Limit the number of posts generated in the feed
feedlimit: 10
```

## Related posts

If you are blogging, there is a good chance that you create posts that are related to one another. This theme is capable of showing related posts, based on the tags you use on each of the posts.

For instance, if you have two blog posts such as this:

```yaml
---
layout: post
title: Creating a Jekyll Blog
tags:
  - blogging
  - jekyll
  - programming
---
```

And you have a second post, like so:

```yaml
---
layout: post
title: The Developers' Blog Tour
tags:
  - blogging
  - travel
  - programming
---
```

Chances are, someone who liked reading the first post might be interested in reading the second as well. This theme understands that the two are related, by looking at the tags. In this example, the two posts have two tags in common: `blogging` and `programming`.

If you would like to show the posts at the end of each other, add the following configuration to `_config.yml`.

```yaml
relatedpostsenabled: true # whether you want related posts enabled
tagrelationlevel: 2 # higher number corresponds to narrower targetting
maxrelatedposts: 3
```

The `relatedpostsenabled` key controls whether related posts are to be shown or not. You can change the value to `false` if at some point you decide not to show related posts.

If you want the related posts with the defaults (_two_ common tags, _three_ related posts at a time), only add the `relatedpostsenabled` key and assign `true` to it.

Optionally, you can tweak the way related posts are picked. There are two keys that control this.

1. The `tagrelationlevel` key controls how many tags should be in common between two posts for the other to appear under the one. In our example, the key is set to `2`. If two or more tags are common between two posts, they will be considered related. The default value for this key is `2`.
2. The `maxrelatedposts` key controls how many related posts appear at the end of a blog post. This way, your posts do not show forty related articles because all forty have at least two tags in common. The default value for this key is `3`.

## Read time

Many hosts such as Medium show read time for posts. This is a little UX improvement, which some might like. Read time is calculated based on the average speed of reading. On average, we read at 180 words per minute.

This theme shows the read time in the post list. To enable this feature, add a new key in `_config.yml`, called `wpm`. You can change the value to what you like (be reasonable), or if your blog caters to those with a reading habit, you can set `wpm` to `180`.

```yaml
wpm: 180 # read speed in words per minute
```

## Social links

The theme supports a Facebook link, a Twitter link and a podcast link. These links appear in the site's navigation bar. To enable these links, simply add values to the following keys:

```yaml
author:
    facebook: theramiyer # just the username
    twitter: theramiyer # just the username

podcasturl: `https://anchor.fm/theramiyer` # the entire URL
```

Note that the Twitter link feeds the `jekyll-seo-tag` gem as well. The Twitter handle must be added under the `author` key. Facebook has been moved to this to make sense. The Twitter username can be added to the post as well. Just follow the same YAML configuration. Also, `podcasturl` is an independent key.

### Facebook Instant Articles

This theme is compatible with Facebook Instant Articles. Use the `fbpageid` in your `config.yml` to configure this.

```yaml
fbpageid: "1000454112547845"
```