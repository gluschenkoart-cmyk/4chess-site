# 4chess — public website

Static pages of [4chess](https://gluschenkoart-cmyk.github.io/4chess-site/), the four-player chess game:

| Page | Address |
| --- | --- |
| Home | https://gluschenkoart-cmyk.github.io/4chess-site/ |
| Privacy Policy | https://gluschenkoart-cmyk.github.io/4chess-site/privacy/ |
| Terms of Use | https://gluschenkoart-cmyk.github.io/4chess-site/terms/ |
| Delete account | https://gluschenkoart-cmyk.github.io/4chess-site/delete-account/ |

These addresses are used by the app and by its Google Play listing, so keep them stable.

The pages are generated — do not edit them by hand. The source is `site/build.py` in the
private game repository; to update:

```bash
python3 site/build.py ../4chess-site https://gluschenkoart-cmyk.github.io/4chess-site/
```

All links inside the pages are relative, so a custom domain can be connected later
(Settings → Pages → Custom domain) without changing the files; only the base URL
argument and the app's links change.

Contact: gluschenko.art@gmail.com
