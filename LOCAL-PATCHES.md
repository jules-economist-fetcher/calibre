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

**2. No "downloaded by calibre" footer**

Upstream ends every article of every downloaded news issue with
"This article was downloaded by calibre from <url>". Neither the classic nor
the touchscreen navbar template adds it any more.

## Bringing this forward to a newer calibre

Both patches are a few lines each. Cherry-pick these commits onto the new tag,
or re-apply them by hand.
