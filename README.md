# BambuStudio

This Flatpak tries to stick as close to possible to the versions required
by BambuStudio's build scripts. We, however, will update dependencies if
it fixes build problems.

# Common issues

- Window Manager titlebar is visible in addition to app titlebar ([upstream issue](https://github.com/bambulab/BambuStudio/issues/3313))
- Lack of Wayland support ([upstream issue](https://github.com/bambulab/BambuStudio/issues/2595))
- Huge amount of GTK warnings on startup ([upstream issue](https://github.com/bambulab/BambuStudio/issues/3315))
- Slow/stuttering Online Models (MakerWorld) browser ([upstream issue](https://github.com/bambulab/BambuStudio/issues/11435), [memory growth](https://github.com/bambulab/BambuStudio/issues/12599)) — WebKit DMA-BUF rendering is disabled by default while on X11 (override with `WEBKIT_DISABLE_DMABUF_RENDERER=0`); browsing MakerWorld in your regular browser and clicking "Open in Bambu Studio" also works cleanly

# Reporting problems

Unless problems don't occur with the [BambuLab-provided AppImage](https://github.com/bambulab/BambuStudio/releases), please
[file bugs directly with the upstream project](https://github.com/bambulab/BambuStudio/issues).

# Saying thanks

Note that the initial version of this Flatpak took a couple of week-ends,
and many, many evenings to fix and upstream the 150+ patches necessary to
get it building and most of the expected functionality working.

If you're using BambuStudio from Flathub, and want to make sure I need
to keep it up-to-date, I've set up a [Ko-Fi page](https://ko-fi.com/hadessuk).
