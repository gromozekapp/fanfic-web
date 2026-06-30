# fanfic — support pages

Public pages for the [fanfic](https://github.com/gromozekapp/fanfic) iOS app.

| Page | URL |
|------|-----|
| Privacy Policy | https://gromozekapp.github.io/fanfic-web/privacy.html |

## Publishing (GitHub Pages)

This folder is intended for the public repository `gromozekapp/fanfic-web`.

```bash
# one-time setup
gh repo create gromozekapp/fanfic-web --public --description "Privacy policy for fanfic iOS app"
git clone git@github.com:gromozekapp/fanfic-web.git
cp privacy.html index.html fanfic-web/
cd fanfic-web
git add .
git commit -m "Add privacy policy"
git push

# enable Pages: Settings → Pages → Deploy from branch main, folder / (root)
# or:
gh api repos/gromozekapp/fanfic-web/pages -X POST \
  -f 'build_type=legacy' \
  -f 'source[branch]=main' \
  -f 'source[path]=/'
```

Use `https://gromozekapp.github.io/fanfic-web/privacy.html` as the Privacy Policy URL in App Store Connect.
