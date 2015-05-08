We assume that the reader is familiar with git, if you aren't learn the git basics first: http://git-scm.com/doc

# Build an extension
Clone this project to a local directory via https://github.com/sschmidhuber/LibreSymbols.git .

Run `./build` in your LibreSymbols directory. The script will build an extension of all available languages in the same directory.
You can build a specific release by passing the git tag, which specifies a release, as parameter, e. g. `./build v0.2`.

If it doesn't work, make sure your directory is clean, otherwise stash your changes first.

# Specify a new release
To specify a new release, which can be built by the build script, just add a tag to a version. `git tag v1.0` would specify the current version as "v1.0".