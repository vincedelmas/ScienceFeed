# Changelog

## [1.6.0](https://github.com/vincedelmas/ScienceFeed/compare/v1.5.0...v1.6.0) (2026-12-04)


### Features

* match author keywords using Crossref metadata ([1d76ef7](https://github.com/vincedelmas/ScienceFeed/commit/1d76ef701371f9d60b59c15234ec52c2299355f2))

## [1.5.0](https://github.com/vincedelmas/ScienceFeed/compare/v1.4.1...v1.5.0) (2026-11-20)


### Features

* add DOI copying and Crossref author fallback across feeds ([42decfa](https://github.com/vincedelmas/ScienceFeed/commit/42decfa73505d24dab49950a6aede2ab50aadb73))

## [1.4.1](https://github.com/vincedelmas/ScienceFeed/compare/v1.4.0...v1.4.1) (2026-11-19)


### Bug Fixes

* correct keyword confirmation dialog spacing ([352706a](https://github.com/vincedelmas/ScienceFeed/commit/352706a2b4dcb28d8a9c646bea7871094b35bf3c))

## [1.4.0](https://github.com/vincedelmas/ScienceFeed/compare/v1.3.1...v1.4.0) (2026-11-19)


### Features

* **articles:** refine dashboard layout and improve article previews ([0bcd174](https://github.com/vincedelmas/ScienceFeed/commit/0bcd174e502ef97e1e8638fc764cc96093492935))
* display authors on article cards ([dc8e8da](https://github.com/vincedelmas/ScienceFeed/commit/dc8e8da2ec5401f498642bf10c9330372a15ab52))


### Bug Fixes

* skip RSS refresh cooldown in development ([7017c37](https://github.com/vincedelmas/ScienceFeed/commit/7017c37d5d38b516f7d54d91109e5f448f5b20c6))
* sort trash items by deletion time ([a556016](https://github.com/vincedelmas/ScienceFeed/commit/a556016bacb9ad63bb6ee1d4ba8f42b6d4ab9bb3))


### Code Refactoring

* **articles:** extract dashboard bulk actions ([b17c218](https://github.com/vincedelmas/ScienceFeed/commit/b17c218715d47d2b37d4bc1bd45fdc0469502e7c))
* **articles:** extract dashboard filters and refresh status ([5fa64ca](https://github.com/vincedelmas/ScienceFeed/commit/5fa64ca9c55b4d82d28bc5799be4c67d4efb431f))
* **articles:** move titles, queries, and filters into routing ([19e5e75](https://github.com/vincedelmas/ScienceFeed/commit/19e5e7561ac724104232bed70741fbf70ec6c847))

## [1.3.1](https://github.com/vincedelmas/ScienceFeed/compare/v1.3.0...v1.3.1) (2026-11-09)


### Bug Fixes

* **rss:** parse Nature RDF feeds and update Physics feed URL ([353023c](https://github.com/vincedelmas/ScienceFeed/commit/353023c5cadeac665c2a37767b6a6c5e14ea637f))

## [1.3.0](https://github.com/vincedelmas/ScienceFeed/compare/v1.2.0...v1.3.0) (2026-11-05)


### Features

* show live feed refresh progress ([ffaa016](https://github.com/vincedelmas/ScienceFeed/commit/ffaa0166b0fe21a3a6b3b31a7b7aae35565d6dad))


### Bug Fixes

* speed up ACS refresh and show loading feedback ([09d5570](https://github.com/vincedelmas/ScienceFeed/commit/09d5570cc15ace575c895357e409b7c44bd7e500))
* update ACS RSS URLs and migrate existing feeds ([64abebd](https://github.com/vincedelmas/ScienceFeed/commit/64abebd5b37dc4692a823920923fe21a5b85f045))


### Code Refactoring

* adopt cn package and split utility helpers ([ffaa016](https://github.com/vincedelmas/ScienceFeed/commit/ffaa0166b0fe21a3a6b3b31a7b7aae35565d6dad))

## [1.2.0](https://github.com/vincedelmas/ScienceFeed/compare/v1.1.1...v1.2.0) (2026-11-05)


### Features

* refresh homepage and unify app branding ([c2b2eaa](https://github.com/vincedelmas/ScienceFeed/commit/c2b2eaa26d6eb6428aac6080d32c5b80ba7740df))


### Bug Fixes

* handle sign-in loading state and document production OAuth setup ([c2b2eaa](https://github.com/vincedelmas/ScienceFeed/commit/c2b2eaa26d6eb6428aac6080d32c5b80ba7740df))


### Code Refactoring

* unify sidebar navigation and route breadcrumbs ([c2b2eaa](https://github.com/vincedelmas/ScienceFeed/commit/c2b2eaa26d6eb6428aac6080d32c5b80ba7740df))

## [1.1.1](https://github.com/vincedelmas/ScienceFeed/compare/v1.1.0...v1.1.1) (2026-10-24)


### Bug Fixes

* include UI components and CSS in Knip analysis ([4430a62](https://github.com/vincedelmas/ScienceFeed/commit/4430a62ebfe0d3fe730d6ca3214cde426a978049))


### Performance Improvements

* reduce Docker runtime image size ([7cb9539](https://github.com/vincedelmas/ScienceFeed/commit/7cb953966dcf432a98b977e0a2893925ae6b22ee))


### Code Refactoring

* migrate to Base UI with Nova style ([09a7973](https://github.com/vincedelmas/ScienceFeed/commit/09a7973fe5e4e3af2e197d83931807e18a984c94))

## [1.1.0](https://github.com/vincedelmas/ScienceFeed/compare/v1.0.0...v1.1.0) (2026-10-23)


### Features

* add Docker deployment support ([34c37ab](https://github.com/vincedelmas/ScienceFeed/commit/34c37ab740575d6db707967473b6f0db7f9c5272))

## 1.0.0 (2026-10-23)


### Features

* Can add new RRS Feeds ([c9ef3a4](https://github.com/vincedelmas/ScienceFeed/commit/c9ef3a4c4043f96e8d2f75424daf0419b02ba9b2))
* initialize automated releases ([3f3f59e](https://github.com/vincedelmas/ScienceFeed/commit/3f3f59e8d1dff93db7a2db837f218ed144bf720a))
