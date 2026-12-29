## 0.12.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.7.2. Depends on minilib-common@0.17.0.

## 0.11.1
### Changed
- Reorganized imports using `fix edit explicit-import`.
- Incorporated `TEST[...]` syntax for some tests.
- Added some doctests.
- Updated benchmark results.
- Minilib.Collection.Internal.PatTree: Optimized using `count_leading_zeros`.

## 0.11.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.7.0. Depends on minilib-common@0.16.0.
- Added some doctests.

## 0.10.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.6.0. Depends on minilib-common@0.15.0.
- Updated several files to reflect the specification changes in Fix v1.6.0.
  - rbtree.fix: Changed `_Debug` to `__Debug`.
  - treap_map.fix, pattree.fix: Omitted redundant field names in structure
    pattern matchings and constructions. Reduced warnings.

## 0.9.1
### Changed
- Added indirect dependencies.
- Upgraded to hashmap@2.1.0.
- Changed a testcase of OrderedMap.
- Fixed typo in CHANGELOG.md.

## 0.9.0
### Changed
- Merged PR#2 (thanks to tttmmmyyyy san).
  - Migrate to the unboxed-Array standard library.
  - fixproj.toml: Bumped `fix_version` to 1.5.0.
- Upgraded to minilib-common@0.14.0.

## 0.8.2
### Changed
- Upgraded to minilib-common@0.13.2.
- Added `DEPRECATED` pragmas to following functions.
  - `TreeMap::find_range`
  - `TreeSet::find_range`
  - `TreeSet::find_range_descending`
- Modified some code to remove the deprecation warnings.
- Renamed `get_size` to `@size`.
- Added `get_size` functions with `DEPRECATED` pragmas for backward compatibility.

## 0.8.1
### Changed
- Upgraded to minilib-common@0.13.1, hashmap@2.0.0.

## 0.8.0
### ** BREAKING CHANGES **
- The following functions now return an Iterator of opaque types.
  - `OrderedMap::to_iter`
- The following type aliases are now removed.
  - `OrderedMapIterator`
- The following trait methods now return an Iterator of opaque types.
  - `Set::to_iter`
  - `Map::to_iter`
  - `SortedSetIF::select_range`
  - `SortedMapIF::select_range`
- The following associated types are now removed.
  - `Set::SetIterator`
  - `Map::MapIterator`
- The following trait methods are moved to the parent traits, since they use associated types of the parent traits.
  - `SortedSet::select_range` -> `Set::select_range`
  - `SortedMap::select_range` -> `Map::select_range`
- `SortedSet` and `SortedMap` are now empty. These are used to indicate that `select_range` is correctly defined.
### Changed
- Utilized minilib-common@0.13.0.

## 0.7.1
### Added
- Minilib.Collection.TreapSet: Added `from_iter`, `from_iter_kc`.
### Fixed
- Fixed problems which were found by `fix check` command. (Thanks to tttmmm san)

## 0.7.0
### ** BREAKING CHANGES **
- These modules use traits such as `Set` and `Map` defined in `Minilib.Collection.Trait`.
  If you use these modules, you should also import `Minilib.Collection.Trait`.
    - `Minilib.Collection.TreeSet`
    - `Minilib.Collection.TreeMap`
- The signature of `Map::insert` is now `(k, v) -> map -> map`
  instead of `k -> v -> map -> map` to avoid ambiguity with `Set::insert`.
- Moved `Minilib.Collection.RBTree` to `Minilib.Collection.Internal.RBTree`.
### Added
- Added following modules:
  * `Minilib.Collection.PTreeMap`
  * `Minilib.Collection.PTreeSet`
  * `Minilib.Collection.TreapMap`
  * `Minilib.Collection.TreapSet`
  * `Minilib.Collection.Trait`
  * `Minilib.Collection.Internal.PatTree`
### Changed
- fixproj.toml: Bumped `fix_version` to 1.3.0. Depends on minilib-common@0.12.0. Moved random to test_dependencies.

## 0.6.6
### Changed
- fixproj.toml: change versions of dependencies to be fixed again

## 0.6.5
### Changed
- fixproj.toml: change versions of dependencies to "*"
