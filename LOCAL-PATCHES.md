# Local patches to calibre

This branch is calibre **9.16.0** with a small set of local changes, one commit
per change, so that

    git diff v9.16.0 local-patches

shows exactly what has been changed and nothing else.

They are used by the fetcher image in the `misc-econ` repository, which installs
this exact calibre release and then runs calibre with `CALIBRE_DEVELOP_FROM`
pointing at a source tree with these commits applied — upstream's own mechanism
for running calibre from source.

## The patches

**1. Route the camoufox browser through a proxy named by `CALIBRE_CAMOUFOX_PROXY`**

The news pipeline gives camoufox no way to use a proxy, so a recipe's requests
always leave from the machine calibre runs on. The variable, of the form
`socks5://host:port`, is passed to the browser both as the browser context
proxy and as Firefox user prefs; the latter matters because the browser's own
background requests and DNS lookups are made outside the context and would
otherwise go out directly. With the variable unset, behaviour is upstream's.

**2. No navigation bars, no "downloaded by calibre" footer**

Upstream wraps every article of a downloaded news issue in navigation bars:
at the top "Next | Section menu | Main menu | Previous", and at the bottom
"Section menu | Main menu" followed by "This article was downloaded by calibre
from <url>". The periodical's own section and article menus already provide
navigation, so neither the classic nor the touchscreen navbar template renders
a bar any more, and `news.py` inserts one only when the template renders one.

**3. The Economist recipe reads interactive articles**

Upstream's recipe gives up on every article whose URL contains `/interactive/`
and emits "This article is supposed to be read in a browser". Those pages are
SvelteKit apps: they carry no `__NEXT_DATA__` blob, but the browser has
rendered the whole article into the DOM, and the recipe now picks the headline,
standfirst, dateline, paragraphs, crossheads, pull-quotes, figures and
scrollytelling steps out of it. Ordinary articles are parsed as before.

## Bringing this forward to a newer calibre

Each patch is a few lines. Cherry-pick these commits onto the new tag,
or re-apply them by hand.
