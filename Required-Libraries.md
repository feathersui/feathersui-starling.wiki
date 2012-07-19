Foxhole for Starling requires the following libraries. To find the version of each library that is currently required, always check the [Foxhole for Starling Read-Me](https://github.com/joshtynjala/foxhole-starling/blob/master/README.md).

# Starling Framework

Generally, Foxhole targets the most recent released version of Starling that is available at the official [Starling download page](http://gamua.com/starling/download/). Older versions of Starling may remain compatible with the latest version of Foxhole, but they are not supported.

The latest, bleeding edge code from the Starling Github repository is also not officially supported. Often, it remains compatible. However, if the latest Starling code introduces changes that result in Foxhole compile-time or run-time errors, those errors will probably remain until Starling's changes are officially released in a new version. This is unfortunate, but I do not want to force everyone who wants to use Foxhole to always keep up to date with potentially unstable versions of Starling.

That said, I also reserve the right to change my mind sometimes and require an unreleased version of Starling. If a recent incompatible change to Starling is particularly beneficial, such as a major performance increase, I may choose to require that unreleased version. This happened a couple of times between 1.0 and 1.1, and it could happen again in the future.

The currently required version of Starling, or the specific minimum commit, will always be listed in the [Foxhole for Starling Read-Me](https://github.com/joshtynjala/foxhole-starling/blob/master/README.md).

# GTween

GTween is stable and hasn't been updated in years. It remains a capable animation library that I prefer over the others that I've tried. If a new version of GTween is released, Foxhole will be updated to support it.

# as3-signals

Similarly, as3-signals has not been updated in some time. Currently, Foxhole requires version is 0.9 BETA. I have not encountered any issues with this version, and considering that it has been available for such a long time, I consider it stable rather than beta-quality. Please note that 0.9 has some differences from older versions of as3-signals, and Foxhole relies on them, so older versions are not supported. If as3-signals is updated, Foxhole will continue to support the most recent version.