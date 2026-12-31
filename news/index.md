# Changelog

## ggsegArslan 3.0.2

- The package describes itself as part of the ggsegverse

## ggsegArslan 3.0.1

- `region` drops the tokens that name no structure – a hemisphere left
  inside the name, and generic filler like `region`, `parcel` and
  `7networks`. Where the hemisphere was in the name, `region` now groups
  the two sides instead of splitting them
- Auto-derived `display` names are readable: separators become spaces
  and the result is title-cased. Acronyms and designations keep the
  source’s own casing, and a curated `display` is untouched
- `label` is unchanged, so anything keyed on it – as it should be – is
  unaffected

## ggsegArslan 3.0.0

- `arslan` is rebuilt with the current ggseg.extra pipeline as an S7
  `ggseg_atlas`; `region` now follows the label/region/display contract
  and `display` keeps the source spelling. The geometry is also polished
  (simplified and smoothed), which makes the package markedly smaller.
  Requires ggseg.formats \>= 0.0.4.9073.

## ggsegArslan 2.0.2

- Atlas 2D geometry migrated to the sf-optional `brain_polygons` format
  (`ggseg.formats` 0.0.3). The atlases now render without `sf` and its
  GDAL/GEOS/PROJ system libraries, enabling wasm and air-gapped
  installs. Plots are unchanged.

## ggsegArslan 2.0.0

### Breaking changes

- `arslan` is now a `ggseg_atlas` object (from ggseg.formats) containing
  both 2D and 3D data. The separate `arslan_3d` object has been removed.

- Use `ggplot() + ggseg::geom_brain(atlas = arslan)` for 2D plots and
  `ggseg3d::ggseg3d(atlas = arslan)` for 3D plots — both from the same
  object.

- `ggseg.formats` is now a hard dependency (in Depends).

- Package URLs updated from `LCBC-UiO` to `ggseg` GitHub organisation.
