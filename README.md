# Martin Saveski's Website

## Blog

Posts live in `_posts/` and use `_layouts/blog.html`. Add a dated Markdown file with `title`, `description`, `date`, and `permalink` in its front matter. The homepage Blog section and `/blog/` both use `_includes/blog_list.html` and automatically list the posts.

The English RSearch article is at `/blog/rsi-is-search/`. Its approved illustration panels and provenance are under `assets/blog/rsearch/`.

To preview with the pinned dependencies:

```sh
bundle install
bundle exec jekyll serve
```

The site timezone is `Asia/Shanghai`, so locally dated posts are not inadvertently hidden as future posts by a UTC build.

## Updates guide
Change one of the files in `_data`, unless you are changing the look of the website.

Test changes with:
```
jekyll serve
```

Push to the ML web directory:
```
rm -rf public_html
mkdir public_html
```
```
./__deploy.sh
```

More info on the [Media Lab wiki](http://wiki.media.mit.edu/view/Necsys/WebPagePersonal).

**Stanford links**
- Use fetch!
- [Basic WWW for Individual Users](https://uit.stanford.edu/service/web/centralhosting/howto_user)
- [AFS File Transfer](https://uit.stanford.edu/service/afs/file-transfer/macintosh)


## External Libraries
- Framework: [Jekyll](http://jekyllrb.com/)
- CSS
  - [Skeleton](getskeleton.com)
  - Tabs: [Skeleton Tabs](https://github.com/nathancahill/skeleton-tabs)
  - Experience: [Timeline](https://codepen.io/NilsWe/pen/FemfK)
  - Icons: [Font Awesome](http://fontawesome.io/)
- JS
  - [Jquery (3.1.1)](https://jquery.com/)
