# Changelog

## 8.0 — 2026-11-08

- DC 2.40+
- Use getter methods rather than widget properties as far as possible
- Cope with RTL
- Enforces some verification before registering module

## 7.0 — 2026-08-03

- Add possibility to (pseudo) hide more than one category, closes #2
- Use App::url()-&gt;isType() where it is relevant
- Avoid using magic _get(), _set() methods of MetaRecord (2.39+)
- Avoid using magic methods for user preferences and blog settings (2.39+)
- Use MetaRecord::strField(), MetaRecord::intField() and MetaRecord::boolField() whenever is possible Fav Icon

## 6.2 — 2026-04-09

- DA -&gt; DC

## 6.1 — 2025-09-22

- Use backend services rather than static calls

## 6.0 — 2025-09-07

- DC 2.36 compliance

## 5.4 — 2025-06-01

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.3 — 2024-09-06

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.1 — 2023-10-27

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.0 — 2023-10-24

- Use instanced item constants rather than interface ones
- Avoid magic method as far as possible
- 2.28 compliance

## 4.0 — 2023-08-23

- Dotclear 2.27 compliance, PHP 8.1+

## 3.1.1 — 2023-06-27

- Add local static $init variable

## 3.1 — 2023-06-20

- Use dcCore::app()-&gt;adminurl-&gt;redirect() rather than Http::redirect()

## 3.0.3 — 2023-06-12

- Don't do things in frontend if plugin disabled

## 3.0.2 — 2023-05-24

- Fix frontend widget rendering

## 3.0.1 — 2023-05-24

- Missing settings types

## 3.0 — 2023-05-24

- Forgot these ones
- Switch to namespace
- Prepare 2.26
- Widget adaptation

## 2.2 — 2023-01-10

- Add a category list widget excluding the discrete category if set

## 2.1 — 2022-12-18

- 2.24 compliance

## 2.0 — 2022-11-29

- Avoid notice on new installation

## 1.2 — 2022-11-22

- 2.24 compliance

## 1.1 — 2022-08-15

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 1.0 — 2022-02-16

- Update default branch in _define.php for alternative repository
- Add alternative repository

## 0.6 — 2020-04-08

- Dotclear 2.16 compliance
- Cleanup from HG repo
- short notation for array (array() → [])
- Using dcPage::cssLoad, dcPage::jsLoad and dcPage::getPF is a better way to load plugin resources

## 0.5 — 2013-10-04

- new _define.php
- Cope with new favorites system
- New notices system
- new icons
- Cope with new breadcrumb
- No more $GLOBALS at top level, and various
- Various
- 2.6 compliance
- Autres correctifs et améliorations.

## 0.4.1 — 2013-07-30

- Cosmetic fix

## 0.4 — 2013-07-28

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 0.3 — 2013-07-27

- Hook on coreBlogBeforeGetPosts rather than templateBeforeBlock as some compiled template may be used in differents contexts, with or without category specified (feed for example)
- Add missing files
- Revert to original name and desc in define.php of plugins. Localized versions are not required here.

## 0.2 — 2011-07-22

- Activation et spécif catégorie à rendre discrète via les settings du blog
- Exclusion de la catégorie Photos des flux Home (toute page), RSS et Atom
