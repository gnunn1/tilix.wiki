Meson is the preferred build tool to be used for building release builds of Tilix for distros. Previously autotools was used however that will be deprecated and eventually removed from this repo in favor of Meson.

To build Tilix with meson, the following steps are required:

1. First fetch the dependencies that Tilix requires using the D tool ```dub```. Note that this step is required due to a bug in Meson 0.48, it is expected that this step will be eliminated with the next release of Meson.

```

```