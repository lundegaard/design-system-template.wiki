# Usage

You have two variants how to use the template. You can directly copy this repository or use it as Jekyll theme.

## Direct use

1. [Install Jekyll](https://jekyllrb.com/docs/installation/)
2. Download or clone the files from the [repository on Github](https://github.com/lundegaard/design-system-template). If you starting with GIT see [this simple guide](http://rogerdudler.github.io/git-guide/), you can use [GitHub desktop client](https://desktop.github.com/)
3. In the command line, navigate to the root of the project and run the `bundle exec jekyll serve` command. This will build the static site and watch for changes.
3. Visit `http://127.0.0.1:4000/` in your browser to see the style guide.

## Use as Jekyll theme

You can use Design System Template as Jekyll theme. Future propagation of changes and bugfixes from theme to your site will be easier. You can override any of the theme defaults with your own site content. To replace any part of theme just make a copy of the specific file you wish to modify, or create the file from scratch giving it the same name as the file you wish to override.

1. Create new Jekyll site `https://jekyllrb.com/docs/quickstart/`

2. Add the following to your Gemfile

  ```ruby
  gem "jekyll-remote-theme"
  ```

  and run `bundle install` to install the plugin

3. Add the following to your site's `_config.yml` to activate the plugin

  ```yml
  plugins:
    - jekyll-remote-theme
  ```
  Note: If you are using a Jekyll version less than 3.5.0, use the `gems` key instead of `plugins`.

4. Add the following to your site's `_config.yml` to choose your theme

  ```yml
  remote_theme: lundegaard/design-system-template
  ```

  Note: You may also optionally specify a branch, tag, or commit to use by appending an `@` and the Git ref (e.g., `lundegaard/design-system-template@v1.0.0`). If you don't specify a Git ref, the `master` branch will be used.
