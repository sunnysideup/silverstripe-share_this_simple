# Silverstripe share this simple module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-share_this_simple.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-share_this_simple)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-share_this_simple/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-share_this_simple/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-share_this_simple/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-share_this_simple?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/share_this_simple/version)](https://packagist.org/packages/sunnysideup/share_this_simple)
[![License](https://poser.pugx.org/sunnysideup/share_this_simple/license)](https://packagist.org/packages/sunnysideup/share_this_simple)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/share_this_simple/d/monthly)](https://packagist.org/packages/sunnysideup/share_this_simple)


## TL;DR

Add Share This links to your Pages...

Options are:

- FacebookShareLink
- BlueSkyShareLink
- TwitterShareLink
- TumblrShareLink
- PinterestShareLink
- RedditShareLink
- LinkedInShareLink
- EmailShareLink
- SmsShareLink
- WhatsAppShareLink
- SnapchatShareLink
- SignalShareLink
- PrintPageLink


### Install

As per usual - nothing special.

### Usage

Try this:

```
<% include Sunnysideup/ShareThisSimple/Includes/ShareThisLinks %>
```

OR

in template within context of a page:

```html
    <a href="$ShareThisSimpleProvider.FacebookShareLink" $ShareThisSimpleProvider.WindowPopupHtml>Share on Facebook</a>
```

Note that we you can add a nice old school pop-up as Facebook does not allow iframe.

OR

```html
    <a href="$ShareThisSimpleProvider.TwitterShareLink" >Share on Twitter</a>
```

OR

```html
<% loop $ShareThisSimpleProvider.ShareThisLinks %>
    <a href="$Link" class="$Class">add icon here using class ...</a>
<% end_loop %>
```

#### Images

```yml
SilverStripe\Assets\Image:
  extensions:
    - Sunnysideup\ShareThisSimple\Model\FileExtension
```

```html
                <a href="$MyImage.PinterestLink" >Share on pinterest</a>
```

#### you can also add the following to the config:

```yml

MyModelObject:
  extensions:
    - ShareThisSimpleExtension

```

The object will need to have a `Link` method...


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/share_this_simple
```

### Configuration



In the `_config` folder you will find the `share_this_simple.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `share_this_simple.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
