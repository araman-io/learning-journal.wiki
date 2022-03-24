# Summary / Fundamental rules 
Given a version number MAJOR.MINOR.PATCH, increment the:
* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards compatible manner, and
* PATCH version when you make backwards compatible bug fixes.

Dont be evil. If a version semantics has been inadvertently broken (e.g. introduced a breaking change and only changed the minor version); release a minor version to fix it. 

_from_ [[https://semver.org/#summary]]