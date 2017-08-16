Version `1.1` is a backward compatible extension to the [schema `1.0`](../wiki/ReleaseBuilder-Schema-1.0).

# Global settings

## RELEASE_NAME_FREE_FORMAT

Formatting string with the positional arguments for a release package file name. It's similar to the
[`RELEASE_NAME_FMT`](../wiki/ReleaseBuilder-Schema-1.0#release_name_fmt) and
[`RELEASE_NAME_WITH_BUILD_FMT`](../wiki/ReleaseBuilder-Schema-1.0#release_name_fmt) settings, but
gives more flexibility. The important difference is that the free format uses the position placeholders:
* `{0}` - major version component.
* `{1}` - minor version component.
* `{2}` - patch version component.
* `{3}` - build version component.

If this setting is specified, then the legacy formatting parameters are ignored.

_Default_: None.