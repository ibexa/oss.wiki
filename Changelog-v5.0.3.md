ibexa/oss v5.0.3 change log

Changes since v5.0.2

## [ibexa/admin-ui](https://github.com/ibexa/admin-ui) changes between [v5.0.2](https://github.com/ibexa/admin-ui/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/admin-ui/releases/tag/v5.0.3)


### Improvements

- [IBX-9727](https://issues.ibexa.co/browse/IBX-9727): Aligned library code with PHP8+ and added missing strict types ([#1697](https://github.com/ibexa/admin-ui/pull/1697))
- [IBX-10473](https://issues.ibexa.co/browse/IBX-10473): Refactor custom URL form styles and templates to match the design and improve maintainability and consistency. ([#1707](https://github.com/ibexa/admin-ui/pull/1707))

### Bugs

- [IBX-10635](https://issues.ibexa.co/browse/IBX-10635): Fixed 'allowInput' flag in flatpickr ([#1705](https://github.com/ibexa/admin-ui/pull/1705))
- [IBX-10651](https://issues.ibexa.co/browse/IBX-10651): Fixed user name size in user menu ([#1712](https://github.com/ibexa/admin-ui/pull/1712))
- [IBX-9981](https://issues.ibexa.co/browse/IBX-9981): Added file-arrow icon ([#1704](https://github.com/ibexa/admin-ui/pull/1704))
- [IBX-10406](https://issues.ibexa.co/browse/IBX-10406): Adjust UI components to use small button and dropdown styles, update font size for content type selector list. ([#1715](https://github.com/ibexa/admin-ui/pull/1715))
- [IBX-10406](https://issues.ibexa.co/browse/IBX-10406): Include custom.scss in _content.type.selector.list.scss to apply shared styles ([#1721](https://github.com/ibexa/admin-ui/pull/1721))
- [IBX-10427](https://issues.ibexa.co/browse/IBX-10427): Fixed date and datetime filters clearing ([#1713](https://github.com/ibexa/admin-ui/pull/1713))
- [IBX-10274](https://issues.ibexa.co/browse/IBX-10274): Added fallback handling for invalid previewLanguageCode
- [IBX-10659](https://issues.ibexa.co/browse/IBX-10659): Added verification if headerBottomRowNode is not null ([#1722](https://github.com/ibexa/admin-ui/pull/1722))
- [IBX-10607](https://issues.ibexa.co/browse/IBX-10607): Fixed dot color in unread notification ([#1723](https://github.com/ibexa/admin-ui/pull/1723))
- [IBX-10429](https://issues.ibexa.co/browse/IBX-10429): [Collaboration] UI improvements for the header ([#1682](https://github.com/ibexa/admin-ui/pull/1682))
- [IBX-10450](https://issues.ibexa.co/browse/IBX-10450): No tooltips for edit join icons on Draft conflict modal ([#1709](https://github.com/ibexa/admin-ui/pull/1709))
- [IBX-10489](https://issues.ibexa.co/browse/IBX-10489): Fixed disabled state in content tree translation modal ([#1729](https://github.com/ibexa/admin-ui/pull/1729))
- [IBX-10738](https://issues.ibexa.co/browse/IBX-10738): Fixed taggifyInput selector for ezkeyword.js ([#1733](https://github.com/ibexa/admin-ui/pull/1733))
- [IBX-10648](https://issues.ibexa.co/browse/IBX-10648): flatpicrk has default select on safari ([#1734](https://github.com/ibexa/admin-ui/pull/1734))
- [IBX-10286](https://issues.ibexa.co/browse/IBX-10286): Fix Multilevel Popup Menu  XSS

### Misc

- [IBX-9630](https://issues.ibexa.co/browse/IBX-9630): [Behat] Added search in trash coverage ([#1695](https://github.com/ibexa/admin-ui/pull/1695))

## [ibexa/admin-ui-assets](https://github.com/ibexa/admin-ui-assets) changes between [v5.0.2](https://github.com/ibexa/admin-ui-assets/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/admin-ui-assets/releases/tag/v5.0.3)


### Bugs

- [IBX-10749](https://issues.ibexa.co/browse/IBX-10749): Add ids-core to assets ([#41](https://github.com/ibexa/admin-ui-assets/pull/41))

## [ibexa/content-forms](https://github.com/ibexa/content-forms) changes between [v5.0.2](https://github.com/ibexa/content-forms/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/content-forms/releases/tag/v5.0.3)


### Bugs

- [IBX-9758](https://issues.ibexa.co/browse/IBX-9758): Used draft owner instead of logged user as Author default ([#101](https://github.com/ibexa/content-forms/pull/101))
- [IBX-9917](https://issues.ibexa.co/browse/IBX-9917): Added event for disabling autosave in content edit form ([#103](https://github.com/ibexa/content-forms/pull/103))

## [ibexa/core](https://github.com/ibexa/core) changes between [v5.0.2](https://github.com/ibexa/core/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/core/releases/tag/v5.0.3)


### Improvements

- [IBX-10458](https://issues.ibexa.co/browse/IBX-10458): Implemented new Content Type search PHP API ([#633](https://github.com/ibexa/core/pull/633))

### Bugs

- [IBX-9446](https://issues.ibexa.co/browse/IBX-9446): Fixed updating new non-translatable field value ([#533](https://github.com/ibexa/core/pull/533))
- [IBX-10657](https://issues.ibexa.co/browse/IBX-10657): Fixed invalid IO services definitions ([#651](https://github.com/ibexa/core/pull/651))
- [IBX-10669](https://issues.ibexa.co/browse/IBX-10669): Fixed accessing `isContainer` property for CT drafts ([#653](https://github.com/ibexa/core/pull/653))
- [IBX-10597](https://issues.ibexa.co/browse/IBX-10597): Fixed accessing uninitialized image variation properties when switching to the original variation ([#652](https://github.com/ibexa/core/pull/652))

## [ibexa/core-persistence](https://github.com/ibexa/core-persistence) changes between [v5.0.2](https://github.com/ibexa/core-persistence/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/core-persistence/releases/tag/v5.0.3)


No significant changes.

## [ibexa/core-search](https://github.com/ibexa/core-search) changes between [v5.0.2](https://github.com/ibexa/core-search/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/core-search/releases/tag/v5.0.3)


No significant changes.

## [ibexa/cron](https://github.com/ibexa/cron) changes between [v5.0.2](https://github.com/ibexa/cron/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/cron/releases/tag/v5.0.3)


No significant changes.

## [ibexa/design-engine](https://github.com/ibexa/design-engine) changes between [v5.0.2](https://github.com/ibexa/design-engine/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/design-engine/releases/tag/v5.0.3)


### Improvements

- [IBX-10507](https://issues.ibexa.co/browse/IBX-10507): Allowed nullable type declarations for method parameters across the codebase ([#40](https://github.com/ibexa/design-engine/pull/40))

## [ibexa/doctrine-schema](https://github.com/ibexa/doctrine-schema) changes between [v5.0.2](https://github.com/ibexa/doctrine-schema/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/doctrine-schema/releases/tag/v5.0.3)


### Improvements

- [IBX-10507](https://issues.ibexa.co/browse/IBX-10507): Allowed nullable type declarations for method parameters across the codebase ([#37](https://github.com/ibexa/doctrine-schema/pull/37))

## [ibexa/fieldtype-matrix](https://github.com/ibexa/fieldtype-matrix) changes between [v5.0.2](https://github.com/ibexa/fieldtype-matrix/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/fieldtype-matrix/releases/tag/v5.0.3)


No significant changes.

## [ibexa/fieldtype-query](https://github.com/ibexa/fieldtype-query) changes between [v5.0.2](https://github.com/ibexa/fieldtype-query/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/fieldtype-query/releases/tag/v5.0.3)


No significant changes.

## [ibexa/fieldtype-richtext](https://github.com/ibexa/fieldtype-richtext) changes between [v5.0.2](https://github.com/ibexa/fieldtype-richtext/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/fieldtype-richtext/releases/tag/v5.0.3)


### Improvements

- [IBX-10507](https://issues.ibexa.co/browse/IBX-10507): Allowed nullable type declarations for method parameters across the codebase ([#265](https://github.com/ibexa/fieldtype-richtext/pull/265))

### Bugs

- [IBX-9981](https://issues.ibexa.co/browse/IBX-9981): Added go to and edit image ([#264](https://github.com/ibexa/fieldtype-richtext/pull/264))
- [IBX-9981](https://issues.ibexa.co/browse/IBX-9981): Added go to and edit image
- [IBX-10402](https://issues.ibexa.co/browse/IBX-10402): Missing hover state on richtext field ([#263](https://github.com/ibexa/fieldtype-richtext/pull/263))
- [IBX-10661](https://issues.ibexa.co/browse/IBX-10661): Fixed selector on focus ([#266](https://github.com/ibexa/fieldtype-richtext/pull/266))
- [IBX-10288](https://issues.ibexa.co/browse/IBX-10288): Fix XSS in custom tags

## [ibexa/graphql](https://github.com/ibexa/graphql) changes between [v5.0.2](https://github.com/ibexa/graphql/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/graphql/releases/tag/v5.0.3)


### Improvements

- [IBX-10507](https://issues.ibexa.co/browse/IBX-10507): Allowed nullable type declarations for method parameters across the codebase ([#94](https://github.com/ibexa/graphql/pull/94))

## [ibexa/http-cache](https://github.com/ibexa/http-cache) changes between [v5.0.2](https://github.com/ibexa/http-cache/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/http-cache/releases/tag/v5.0.3)


No significant changes.

## [ibexa/i18n](https://github.com/ibexa/i18n) changes between [v5.0.2](https://github.com/ibexa/i18n/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/i18n/releases/tag/v5.0.3)


No significant changes.

## [ibexa/notifications](https://github.com/ibexa/notifications) changes between [v5.0.2](https://github.com/ibexa/notifications/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/notifications/releases/tag/v5.0.3)


No significant changes.

## [ibexa/post-install](https://github.com/ibexa/post-install) changes between [v5.0.2](https://github.com/ibexa/post-install/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/post-install/releases/tag/v5.0.3)


No significant changes.

## [ibexa/rest](https://github.com/ibexa/rest) changes between [v5.0.2](https://github.com/ibexa/rest/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/rest/releases/tag/v5.0.3)


### Improvements

- [IBX-10366](https://issues.ibexa.co/browse/IBX-10366): Provided Edition Badges to REST API reference ([#197](https://github.com/ibexa/rest/pull/197))
- [IBX-10507](https://issues.ibexa.co/browse/IBX-10507): Allowed nullable type declarations for method parameters across the codebase ([#199](https://github.com/ibexa/rest/pull/199))
- [IBX-10527](https://issues.ibexa.co/browse/IBX-10527): Exposed Content Type Search API ([#196](https://github.com/ibexa/rest/pull/196))
- [IBX-10527](https://issues.ibexa.co/browse/IBX-10527): Prefixed content type criterion parsers ([#202](https://github.com/ibexa/rest/pull/202))

## [ibexa/search](https://github.com/ibexa/search) changes between [v5.0.2](https://github.com/ibexa/search/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/search/releases/tag/v5.0.3)


### Improvements

- [IBX-10507](https://issues.ibexa.co/browse/IBX-10507): Allowed nullable type declarations for method parameters across the codebase ([#64](https://github.com/ibexa/search/pull/64))

## [ibexa/solr](https://github.com/ibexa/solr) changes between [v5.0.2](https://github.com/ibexa/solr/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/solr/releases/tag/v5.0.3)


### Improvements

- [IBX-10507](https://issues.ibexa.co/browse/IBX-10507): Allowed nullable type declarations for method parameters across the codebase ([#104](https://github.com/ibexa/solr/pull/104))

## [ibexa/standard-design](https://github.com/ibexa/standard-design) changes between [v5.0.2](https://github.com/ibexa/standard-design/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/standard-design/releases/tag/v5.0.3)


No significant changes.

## [ibexa/system-info](https://github.com/ibexa/system-info) changes between [v5.0.2](https://github.com/ibexa/system-info/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/system-info/releases/tag/v5.0.3)


### Improvements

- [IBX-10507](https://issues.ibexa.co/browse/IBX-10507): Allowed nullable type declarations for method parameters across the codebase

## [ibexa/twig-components](https://github.com/ibexa/twig-components) changes between [v5.0.2](https://github.com/ibexa/twig-components/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/twig-components/releases/tag/v5.0.3)


### Improvements

- [IBX-10507](https://issues.ibexa.co/browse/IBX-10507): Allowed nullable type declarations for method parameters across the codebase ([#21](https://github.com/ibexa/twig-components/pull/21))

## [ibexa/user](https://github.com/ibexa/user) changes between [v5.0.2](https://github.com/ibexa/user/releases/tag/v5.0.2) and [v5.0.3](https://github.com/ibexa/user/releases/tag/v5.0.3)


### Improvements

- [IBX-10507](https://issues.ibexa.co/browse/IBX-10507): Allowed nullable type declarations for method parameters across the codebase ([#119](https://github.com/ibexa/user/pull/119))

### Bugs

- [IBX-10654](https://issues.ibexa.co/browse/IBX-10654): Made authorization error messages less verbose
