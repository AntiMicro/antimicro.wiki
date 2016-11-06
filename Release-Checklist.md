The following checklists should be followed for every new release.

# Pre-Release #
1. Merge all code changes into master
1. Alert all translators. Create a new issue for each translation that will be included in next release.
1. Update Changelog
1. Update version number in other/antimicro.1

# Release #
1. Update version number in ./CMakeLists.txt
1. Tag master (be sure to sign it!)
1. Add a brief summary to release
1. Alert packagers
1. Build Windows binaries
  1. Standard x86 MSI
  1. Standard x86 Portable .ZIP
  1. No-SSE x86 MSI
  1. No-SSE x86 Portable .ZIP
1. Upload binaries

