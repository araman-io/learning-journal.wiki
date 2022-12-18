# Summary / Fundamental rules 
Given a version number MAJOR.MINOR.PATCH, increment the:
* __MAJOR__ version when you make incompatible API changes,
* __MINOR__ version when you add functionality in a backwards compatible manner, and
* __PATCH__ version when you make backwards compatible bug fixes.

Dont be evil. If a version semantics has been inadvertently broken (e.g. introduced a breaking change and only changed the minor version); release a minor version to fix it. 

_from_ [[https://semver.org/#summary]]

# Deprecation
* Target follows a model where the last 2 consumers of a tobe deprecated service become the defacto owners of the service
