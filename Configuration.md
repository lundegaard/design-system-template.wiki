Configuration exists in `_config.yml` file.

## Site settings

```
# Site settings
title: Design System Template
author: Lundegaard a.s.
email: design-systems@lundegaard.eu
baseurl: "/design-system-template" # the subpath of your site, e.g. /blog
url: "https://lundegaard.github.io/" # the base hostname & protocol for your site
```

## Branding

You can customize style basics directly from `_config.yml` file:

```
branding:
  logo_path: '/assets/logo.svg'
  navigation_background_color: '#eee'
  navigation_link_color: '#444'
  navigation_link_color_hover: 'gray'
  main_background_color: '#fff'
```

## Analytics and Feedback

### Customize design

If you want to make more sophisticated changes, you can customize design directly with styles located in `_sass/` or with main CSS file located in `/assets/css/style-guide.scss`.
