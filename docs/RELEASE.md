# Release checklist

- [ ] All 45 controls and 92 original embedded WebPs match the asset files.
- [ ] CI passes the six viewport/reduced-motion combinations.
- [ ] Production gallery shows 45/45; manually verify interaction and reversibility.
- [ ] Package all 45 individual archives and one umbrella; actually install each offline.
- [ ] Verify SHA-256 manifest across the 46 archives.
- [ ] Publish immutable GitHub release, then publish to GitHub Packages only.
- [ ] Compare each published package's registry SHA-512 integrity to its released archive.
- [ ] Verify default main is the sole branch.

The root development package is private to guard against accidental publication. Release scripts build distributable packages targeting GitHub Packages. Public npmjs is not part of this release.
