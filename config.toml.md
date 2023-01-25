The `config.toml` is the main source of theme customization for all Hugo themes. For *Hugo Future Imperfect Slim*, this file is split into five (5) distinct areas.

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Hugo Parameters](#hugo-parameters)
- [Theme Parameters](#theme-parameters)
	- [`[params]`](#params)
	- [`[params.meta]`](#paramsmeta)
	- [`[params.header]`](#paramsheader)
	- [`[params.intro]`](#paramsintro)
	- [`[params.sidebar]`](#paramssidebar)
	- [`[params.footer]`](#paramsfooter)
	- [`[params.staticman]`](#paramsstaticman)
- [Menu Parameters](#menu-parameters)
- [Language Parameters](#language-parameters)
- [Social Parameters](#social-parameters)

<!-- /TOC -->

# Hugo Parameters

These are parameters that are native to Hugo. For an extensive list, please reference the [Hugo Documentation on Configuration Settings](https://gohugo.io/getting-started/configuration/#all-configuration-settings).

The `config.toml` for *Hugo Future Imperfect Slim* defines the following parameters:

```toml
baseurl                 = "example.com"
DefaultContentLanguage  = "en"
title                   = "Hugo Future Imperfect Slim"
theme                   = "hugo-future-imperfect-slim"
paginate                = 3
disqusShortname         = ""
googleAnalytics         = ""
pluralizeListTitles     = false
disableLanguages        = []

[markup.goldmark.renderer]
  unsafe                = true

[outputs]
  home                  = ["html", "json"]
```

<dl>
  <dt>baseurl</dt>
  <dd>Defines the path to the root directory on your server.</dd>
  <dt>DefaultContentLanguage</dt>
  <dd>Defines the default language for the site. Any undefined languages will take this ISO 639-1 language code.</dd>
  <dt>title</dt>
  <dd>Defines the site meta title.</dd>
  <dt>theme</dt>
  <dd>Defines the site theme. The default location is <code>/themes/THEMENAME/</code>.</dd>
  <dt>paginate</dt>
  <dd>Defines the number of items to display per list page.</dd>
  <dt>disqusShortname</dt>
  <dd>Defines your Disqus shortname for comments hosted by Disqus.</dd>
  <dt>googleAnalytics</dt>
  <dd>Defines your Google Analytics tracking ID.</dd>
  <dt>pluralizeListTitles</dt>
  <dd>Sets titles on list pages to be plural. Example: <code>Post -> Posts</code></dd>
  <dt>disableLanguages</dt>
  <dd>Defines languages to disable when building the site.</dd>
	<dt>[markup.goldmark.renderer]unsafe</dt>
	<dd>A parameter that allows for inline HTML.</dd>
	<dt>[outputs]home</dt>
	<dd>A parameter that allows for search functionality.</dd>
</dl>

----

Hugo Parameters beyond these can still be implemented as you see fit. Simply add them below `disableLangages` like so:

```toml
disableLanguages        = []
enableEmoji             = true
```

# Theme Parameters

These are parameters that are native to the *Hugo Future Imperfect Slim* theme. These parameters are divided based on the location they effect on the theme.

## `[params]`

```toml
[params]
  enableCDN             = false
  cssFiles              = ["default"]
  jsFiles               = ["default"]
  highlightjs           = true
  highlightjsTheme      = "default"
  highlightjsLang       = []
  viewMorePostsLink     = "/blog/"
  readingTime           = true
  imageStrech           = ""
  socialShare           = ["twitter", "facebook", "reddit", "linkedin", "pinterest", "email"]
```

<dl>
  <dt>enableCDN</dt>
  <dd>Sets whether libraries are accessed from a CDN or locally. <i>Note:</i> If the theme selected below is not <code>default</code>, CDN will be used to load that theme file even if this is disabled.</dd>
  <dt>cssFiles and jsFiles</dt>
  <dd>Defines what CSS and JavaScript files are loaded into the theme. The variable is an array, so feel free to load multiple files, as needed. <code>default</code> loads all base theme files, including <code>add-on.css</code> and <code>add-on.js</code>.</dd>
  <dt>highlightjs</dt>
  <dd>Sets whether to utilize Highlight.js for syntax highlighting.</dd>
  <dt>highlightjsTheme</dt>
  <dd>Defines the <a href="https://highlightjs.org/static/demo/">Highlight.js theme</a>. By default, the theme is "default." <i>Note:</i> If you wish to use theme files locally, you will need to download them and replace the <code>default.css</code> file.</dd>
  <dt>highlightjsLang</dt>
  <dd>Defines the extended languages to load for Highlight.js syntax highlighting. By default, the <a href="https://highlightjs.org/download/">common languages</a> are included.</dd>
  <dt>viewMorePostsLink</dt>
  <dd>Defines where "See More" buttons link to.</dd>
        <dd><img src="https://user-images.githubusercontent.com/21353028/214511749-c13e5b0b-c8ae-4f28-9219-c14f1d10c810.jpg"></dd>
  <dt>readingTime</dt>
  <dd>Sets whether estimated reading time is added to post headers.</dd>
	<dd><img src="https://user-images.githubusercontent.com/21353028/214512501-1adede18-15f0-4206-a85e-66887b6cd77b.jpg"></dd>
  <dt>imageStretch</dt>
  <dd>Defines a sitewide default stretch parameter for header images. Supported values are "horizontal" or "h", and "vertical" or "v".</dd>
	<dd><code>horizontal</code><br><img src="https://user-images.githubusercontent.com/21353028/214512566-6f5ffa2f-740a-4ea8-aa62-670691962623.jpg" width="50%"><img src="https://user-images.githubusercontent.com/21353028/214512751-c1675bc4-78fb-44cb-97f9-cfab1e477723.jpg" width="50%"></dd>
	<dd><code>vertical</code><br><img src="https://user-images.githubusercontent.com/21353028/214512860-4db438cc-a7d5-4f5b-94fa-4158b58ba370.jpg" width="50%"><img src="https://user-images.githubusercontent.com/21353028/214512866-8912969b-fcdd-43b8-a19f-4ca5bd37bf74.jpg" width="50%"></dd>
  <dt>socialShare</dt>
  <dd>Defines which social media share links appear. Options are twitter, facebook, reddit, linkedin, pinterest, and email.</dd>
	<dd><img src="https://user-images.githubusercontent.com/21353028/214513895-f70b8841-33e9-4812-9bff-609ef95206c6.jpg"></dd>
</dl>

## `[params.meta]`

```toml
[params.meta]
	description         = "A theme by HTML5 UP, ported by Julio Pescador. Slimmed and enhanced by Patrick Collins. Multilingual by StatnMap. Powered by Hugo."
	author              = "HTML5UP and Hugo"
	favicon             = false
	svg                 = true
	faviconVersion      = "1"
	msColor             = "#ffffff"
	iOSColor            = "#ffffff"
```

<dl>
  <dt>description</dt>
  <dd>Defines the site meta description.</dd>
  <dt>author</dt>
  <dd>Defines the site meta author.</dd>
  <dt>favicon</dt>
  <dd>Sets whether their is comprehensive favicon support beyond a root directory <code>favicon.ico</code> file. The theme's naming scheme is based on the favicons generated by <a href="https://realfavicongenerator.net">https://realfavicongenerator.net</a>.</dd>
  <dt>svg</dt>
  <dd>Sets whether there is an SVG favicon</dd>
  <dt>faviconVersion</dt>
  <dd>Defines the current version of the favicon.</dd>
  <dt>msColor and iOSColor</dt>
  <dd>Defines the background color for when the site is represented by an app tile. It is recommended to copy this directly from <a href="https://realfavicongenerator.net">https://realfavicongenerator.net</a> after generating your favicon.</dd>
</dl>

## `[params.header]`

```toml
[params.header]
	navbarTitle         = "Future Imperfect"
	dynamicTitles       = true
	searchMenu          = true
	shareMenu           = true
	languageMenu        = true
```

<dl>
  <dt>navbarTitle</dt>
  <dd>Defines the title in the navbar.</dd>
	<dd><img src="https://user-images.githubusercontent.com/21353028/214513087-3755cd02-d02a-4746-9e6f-d8c6907a046e.jpg"></dd>
  <dt>dynamicTitles</dt>
  <dd>Sets whether the navbarTitle adjusts to page.</dd>
	<dd><img src="https://user-images.githubusercontent.com/21353028/214513143-43c8711e-1d72-4529-8f18-0e1656a27edf.jpg"></dd>
  <dt>searchMenu</dt>
  <dd>Sets whether there is a search menu globally accessible from the navbar.</dd>
	<dd><img src="https://user-images.githubusercontent.com/21353028/214513326-a9e4c35f-53a5-4659-ae25-50f007a76c62.jpg"></dd>
  <dt>shareMenu</dt>
  <dd>Sets whether there is a share menu globally accessible from the navbar.</dd>
	<dd><img src="https://user-images.githubusercontent.com/21353028/214513327-fe80d82c-f96d-41bf-a70a-34868f6b53a3.jpg"></dd>
  <dt>languageMenu</dt>
  <dd>Sets whether there is a language menu globally accessible from the navbar.</dd>
	<dd><img src="https://user-images.githubusercontent.com/21353028/214513321-c8bf6dd5-0e26-4511-b339-f1a2cdd74c98.jpg"></dd>
</dl>

## `[params.intro]`

These are optional parameters related to the sidebar of the site. They are recommended, but not required for the theme to function properly. HTML **is** supported within the parameters.

![Intro](https://user-images.githubusercontent.com/21353028/214513566-34d053ba-8c88-4f46-b2b4-e42c9de1c665.jpg)

```toml
[params.intro]
	header                = "Hugo Future Imperfect Slim"
	paragraph             = "Another fine, responsive site template by <a href='http://html5up.net'>HTML5 UP</a>."
	rssIntro              = true
	socialIntro           = true
	hideWhenSingleColumn  = false
	alwaysOnHomepage      = false

	[params.intro.pic]
		src                 = "/img/main/logo.jpg"
		shape               = "circle"
		width               = ""
		alt                 = "Hugo Future Imperfect Slim"
```

<dl>
  <dt>header</dt>
  <dd>Defines the title for the site intro.</dd>
  <dt>paragraph</dt>
  <dd>Defines the subtitle for the site intro.</dd>
  <dt>rssIntro</dt>
  <dd>Sets whether an RSS icon is displayed for the site intro.</dd>
  <dt>socialIntro</dt>
  <dd>Sets whether social media icons are displayed for the site intro.</dd>
  <dt>hideWhenSingleColumn</dt>
  <dd>Sets whether the site intro hides itself on mobile displays.</dd>
  <dt>alwaysOnHomepage</dt>
  <dd>Sets whether the site intro remains visible on the homepage, even when hidden on mobile displays.</dd>
  <dt>src</dt>
  <dd>Defines the path to the picture for the site intro.</dd>
  <dt>shape</dt>
  <dd>Defines the image mask to use for the site intro image. Supported masks are triangle, trapezoid, parallelogram, rhombus, pentagon, hexagon, heptagon, octagon, nonagon, decagon, bevel, rabbet, left-arrow, right-arrow, left-point, right-point, left-cheveron, right-cheveron, star, cross, message, close, circle, vertical-ellipse, and horizontal-ellipse. To see each of these masks, please visit <a href="https://bennettfeely.com/clippy/">https://bennettfeely.com/clippy/</a></dd>
  <dt>width</dt>
  <dd>Defines the width to use for the site intro image. The theme is designed for widths of 100px or less.</dd>
  <dt>alt</dt>
  <dd>Defines the alt text to use for the site intro image.</dd>
</dl>

## `[params.sidebar]`

```toml
[params.sidebar]
  about               = "This theme was developed for Hugo static site generator."
  postAmount          = 5
  categories          = true
  categoriesByCount   = true
```

<dl>
  <dt>about</dt>
  <dd>Defines text in the "About" area of the sidebar.</dd>
	<dd><img src="https://user-images.githubusercontent.com/21353028/214514089-0a0aa4f8-8f88-40b6-858f-d874e995c50f.jpg"></dd>
  <dt>postAmount</dt>
  <dd>Defines the number of posts to display in the "Recent Posts" area of the sidebar.</dd>
	<dd><img src="https://user-images.githubusercontent.com/21353028/214514093-1f548e38-8337-4688-b7f7-376f3df3adad.jpg"></dd>
  <dt>categories</dt>
  <dd>Sets whether to display the "Categories" area of the sidebar.</dd>
	<dd><img src="https://user-images.githubusercontent.com/21353028/214514091-2ebf36d6-746c-4172-8687-7c0d1a99c466.jpg"></dd>
  <dt>categoriesByCount</dt>
  <dd>Sets whether to sort the categories by count.</dd>
</dl>

## `[params.footer]`

![Footer](https://user-images.githubusercontent.com/21353028/214514231-e0ad386c-b8fb-4daf-8f94-d02763a42d93.jpg)

```toml
[params.footer]
  rssFooter           = true
  socialFooter        = true
```

<dl>
	<dt>rssIntro</dt>
	<dd>Sets whether an RSS icon is displayed for the site footer.</dd>
	<dt>socialIntro</dt>
	<dd>Sets whether social media icons are displayed for the site footer.</dd>
</dl>

## `[params.staticman]`

*Hugo Future Imperfect Slim* comes with [Staticman](github.com/eduardoboucas/staticman) integration built-in. If Disque is enabled, it will take priority of Staticman. Feel free to check out both and decide which makes the most sense for your site. Please check [`staticman.yml`](staticman.yml) for additional settings.

![Staticman](https://user-images.githubusercontent.com/21353028/214514404-6bec39e2-ce66-4e1c-95f7-c09e85eacf32.jpg)

```toml
[params.staticman]
  enabled             = false
  api                 = ""  # No Trailing Slash
  gitProvider         = "github"
  username            = ""
  repo                = ""
  branch              = ""

  [params.staticman.recaptcha]
    siteKey           = ""
    encryptedKey      = ""
```

<dl>
	<dt>enabled</dt>
	<dd>Sets whether to use Staticman for comments.</dd>
	<dt>api</dt>
	<dd>Defines link to Staticman API.</dd>
	<dt>gitProvider, username, repo, & branch</dt>
	<dd>Defines the path to post comments to.</dd>
	<dt>siteKey & encryptedKey</dt>
	<dd>Defines the keys required for reCAPTCHA to work. Please see the <a href="staticman.yml.md">Staticman documentation</a> for additional information.</dd>
</dl>

# Menu Parameters

![Menu](https://user-images.githubusercontent.com/21353028/214514451-f0672b69-70f8-48e1-a258-20a00194ddeb.jpg)

```toml
[menu]

	[[menu.main]]
		name              = "Home"
		identifier        = "home"
		url               = "/"
		pre               = "<i class='fa fa-home'></i>"
		weight            = 1

	[[menu.main]]
		name              = "About"
		identifier        = "about"
		url               = "/about/"
		pre               = "<i class='far fa-id-card'></i>"
		weight            = 2
```

<dl>
	<dt>name</dt>
	<dd>Defines the text of the menu item.</dd>
	<dt>identifier</dt>
	<dd>Defines the menu item to Hugo. Used for sub-menus, which is in development.</dd>
	<dt>url</dt>
	<dd>Defines the link of the menu item.</dd>
	<dt>pre</dt>
	<dd>Defines an object (such as a FontAwesome icon) or text to prepend to the menu item.</dd>
	<dt>weight</dt>
	<dd>Defines the order of the menu item.</dd>
</dl>

# Language Parameters

**This section is exclusively for multilingual sites. If you do not need this functionality, feel free to delete everything from wtihin this section.**

The parameters here are exactly the same as parameters throughout the theme, and serve as a way to translate or modify the theme for other languages. Currently, the theme has native support for the following languages:

- German
- English
- Spanish
- French
- Japanese
- Polish
- Portuguese
- Traditional Chinese
- Simplified Chinese

If your language is not supported, we encourage you to create the apporiate language menues in the `config.toml`, a `i18n` file similar to the others in the theme, and then create a pull request!

```toml
[Languages]

	[Languages.en]
		LanguageCode        = "en"
		LanguageName        = "English"
		weight              = 1

	[Languages.fr]
		LanguageCode        = "fr"
		LanguageName        = "Français"
		title               = "Hugo Future Imperfect Slim en français"
		description         = "Un thème par HTML5 UP, porté par Julio Pescador. Simplifié et amélioré par Patrick Collins. Multilingue par StatnMap. Propulsé par Hugo."
		weight              = 2

		[[Languages.fr.menu.main]]
		name              = "Accueil"
		identifier        = "home"
		url               = "/"
		pre               = "<i class='fas fa-home'></i>"
		weight            = 1
```

# Social Parameters

These parameters create a link to your social media accounts. You should use your username unless another value is requested. There are affected by `socialAppearAtTop` and `socialAppearAtBottom`.

![Social Parameters](https://user-images.githubusercontent.com/21353028/214514478-4d94e6e5-cdee-4ffa-92d1-a3cbc76f5502.jpg)

```toml
[social]
	# Coding Communities
	github                = "pacollins/hugo-future-imperfect-slim"
	gitlab                = ""
	stackoverflow         = "" # User Number
	bitbucket             = ""
```
