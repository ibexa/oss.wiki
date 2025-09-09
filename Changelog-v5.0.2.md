ibexa/oss v5.0.2 change log

Changes since v5.0.1

## [ibexa/admin-ui](https://github.com/ibexa/admin-ui) changes between [v5.0.1](https://github.com/ibexa/admin-ui/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/admin-ui/releases/tag/v5.0.2)


### Improvements

- [IBX-10507](https://issues.ibexa.co/browse/IBX-10507): Added PHP 8.4 to CI testing matrix ([#1677](https://github.com/ibexa/admin-ui/pull/1677))
- [IBX-9837](https://issues.ibexa.co/browse/IBX-9837): Add more options to SearchNoResults React component: noResultsHints, extraClasses and searchText is no longer required ([#1680](https://github.com/ibexa/admin-ui/pull/1680))
- [IBX-10558](https://issues.ibexa.co/browse/IBX-10558): Added --watch option to ibexa:encore:compile ([#1671](https://github.com/ibexa/admin-ui/pull/1671))
- [IBX-9727](https://issues.ibexa.co/browse/IBX-9727): Added type-hints and adapted codebase to PHP8+ ([#1690](https://github.com/ibexa/admin-ui/pull/1690))
- [IBX-9727](https://issues.ibexa.co/browse/IBX-9727): Added typehints and adapted forms-related code to PHP8 ([#1692](https://github.com/ibexa/admin-ui/pull/1692))
- [IBX-9727](https://issues.ibexa.co/browse/IBX-9727): Refactored Form Types and limitation-related code to be aligned with PHP8 ([#1694](https://github.com/ibexa/admin-ui/pull/1694))
- [IBX-9060](https://issues.ibexa.co/browse/IBX-9060): Revamp notifications ([#1529](https://github.com/ibexa/admin-ui/pull/1529))
- [IBX-10440](https://issues.ibexa.co/browse/IBX-10440): Changed base icon size ([#1687](https://github.com/ibexa/admin-ui/pull/1687))

### Bugs

- [IBX-10454](https://issues.ibexa.co/browse/IBX-10454):[UDW] Error when open bookmarks ([#1678](https://github.com/ibexa/admin-ui/pull/1678))
- [IBX-9855](https://issues.ibexa.co/browse/IBX-9855): Added `isHidden` property to ContentTree Node ([#1675](https://github.com/ibexa/admin-ui/pull/1675))
- [IBX-10414](https://issues.ibexa.co/browse/IBX-10414): Drop save action from forms ([#1666](https://github.com/ibexa/admin-ui/pull/1666))
- [IBX-10426](https://issues.ibexa.co/browse/IBX-10426): [User] Header inconsistency when editing user in UDW ([#1683](https://github.com/ibexa/admin-ui/pull/1683))
- [IBX-10089](https://issues.ibexa.co/browse/IBX-10089): App window is greyed out when clicking Share button when content was sent to review ([#1691](https://github.com/ibexa/admin-ui/pull/1691))
- [IBX-10412](https://issues.ibexa.co/browse/IBX-10412): COTF - fixed confirm label ([#1689](https://github.com/ibexa/admin-ui/pull/1689))
- [IBX-10362](https://issues.ibexa.co/browse/IBX-10362): No validation of matrix field without columns when creating content type ([#1686](https://github.com/ibexa/admin-ui/pull/1686))
- [IBX-8753](https://issues.ibexa.co/browse/IBX-8753): Improved ModifyFieldDefinitions logic ([#1614](https://github.com/ibexa/admin-ui/pull/1614))
- [IBX-10567](https://issues.ibexa.co/browse/IBX-10567): [Share dialog] Modal backdrop fade is not removed ([#1700](https://github.com/ibexa/admin-ui/pull/1700))
- [IBX-10617](https://issues.ibexa.co/browse/IBX-10617): Allowed nullable field type identifier within `ModifyFieldDefinitionsCollectionTypeExtension` ([#1702](https://github.com/ibexa/admin-ui/pull/1702))

## [ibexa/admin-ui-assets](https://github.com/ibexa/admin-ui-assets) changes between [v5.0.1](https://github.com/ibexa/admin-ui-assets/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/admin-ui-assets/releases/tag/v5.0.2)


### Improvements

- [IBX-10352](https://issues.ibexa.co/browse/IBX-10352): Escape output printed in GitHub Actions

### Bugs

- [IBX-10552](https://issues.ibexa.co/browse/IBX-10552): [CKEditor] Packages version bump ([#39](https://github.com/ibexa/admin-ui-assets/pull/39))

## [ibexa/content-forms](https://github.com/ibexa/content-forms) changes between [v5.0.1](https://github.com/ibexa/content-forms/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/content-forms/releases/tag/v5.0.2)


### Bugs

- [IBX-10420](https://issues.ibexa.co/browse/IBX-10420): Reloaded content as it is out of date after going through action dispatcher ([#100](https://github.com/ibexa/content-forms/pull/100))

## [ibexa/core](https://github.com/ibexa/core) changes between [v5.0.1](https://github.com/ibexa/core/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/core/releases/tag/v5.0.2)


### Improvements

- [IBX-10507](https://issues.ibexa.co/browse/IBX-10507): Updated method signatures to use nullable type hints for improved code readability and consistency. ([#636](https://github.com/ibexa/core/pull/636))

### Bugs

- [IBX-10428](https://issues.ibexa.co/browse/IBX-10428): Added `siteaccess` option to application definition, instead of per command ([#635](https://github.com/ibexa/core/pull/635))
- [IBX-10534](https://issues.ibexa.co/browse/IBX-10534): Ensured CriteriaConverter instances are lazy to prevent early connection initialization

## [ibexa/core-persistence](https://github.com/ibexa/core-persistence) changes between [v5.0.1](https://github.com/ibexa/core-persistence/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/core-persistence/releases/tag/v5.0.2)


No significant changes.

## [ibexa/core-search](https://github.com/ibexa/core-search) changes between [v5.0.1](https://github.com/ibexa/core-search/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/core-search/releases/tag/v5.0.2)


No significant changes.

## [ibexa/cron](https://github.com/ibexa/cron) changes between [v5.0.1](https://github.com/ibexa/cron/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/cron/releases/tag/v5.0.2)


No significant changes.

## [ibexa/design-engine](https://github.com/ibexa/design-engine) changes between [v5.0.1](https://github.com/ibexa/design-engine/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/design-engine/releases/tag/v5.0.2)


No significant changes.

## [ibexa/doctrine-schema](https://github.com/ibexa/doctrine-schema) changes between [v5.0.1](https://github.com/ibexa/doctrine-schema/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/doctrine-schema/releases/tag/v5.0.2)


No significant changes.

## [ibexa/fieldtype-matrix](https://github.com/ibexa/fieldtype-matrix) changes between [v5.0.1](https://github.com/ibexa/fieldtype-matrix/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/fieldtype-matrix/releases/tag/v5.0.2)


### Improvements

- [IBX-10440](https://issues.ibexa.co/browse/IBX-10440): Changed base icon size ([#78](https://github.com/ibexa/fieldtype-matrix/pull/78))

### Bugs

- [IBX-10362](https://issues.ibexa.co/browse/IBX-10362): Fixed validation of matrix field without columns when creating content type ([#77](https://github.com/ibexa/fieldtype-matrix/pull/77))

## [ibexa/fieldtype-query](https://github.com/ibexa/fieldtype-query) changes between [v5.0.1](https://github.com/ibexa/fieldtype-query/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/fieldtype-query/releases/tag/v5.0.2)


No significant changes.

## [ibexa/fieldtype-richtext](https://github.com/ibexa/fieldtype-richtext) changes between [v5.0.1](https://github.com/ibexa/fieldtype-richtext/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/fieldtype-richtext/releases/tag/v5.0.2)


### Improvements

- [IBX-10440](https://issues.ibexa.co/browse/IBX-10440): Changed base icon size ([#259](https://github.com/ibexa/fieldtype-richtext/pull/259))

### Bugs

- [IBX-10316](https://issues.ibexa.co/browse/IBX-10316): Fixed editing linked embed image ([#261](https://github.com/ibexa/fieldtype-richtext/pull/261))
- [IBX-10404](https://issues.ibexa.co/browse/IBX-10404): Special Character plugin has bootstrap's tooltips displayed ([#262](https://github.com/ibexa/fieldtype-richtext/pull/262))

## [ibexa/graphql](https://github.com/ibexa/graphql) changes between [v5.0.1](https://github.com/ibexa/graphql/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/graphql/releases/tag/v5.0.2)


No significant changes.

## [ibexa/http-cache](https://github.com/ibexa/http-cache) changes between [v5.0.1](https://github.com/ibexa/http-cache/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/http-cache/releases/tag/v5.0.2)


No significant changes.

## [ibexa/i18n](https://github.com/ibexa/i18n) changes between [v5.0.1](https://github.com/ibexa/i18n/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/i18n/releases/tag/v5.0.2)


No significant changes.

## [ibexa/notifications](https://github.com/ibexa/notifications) changes between [v5.0.1](https://github.com/ibexa/notifications/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/notifications/releases/tag/v5.0.2)


### Improvements

- [IBX-9060](https://issues.ibexa.co/browse/IBX-9060): Implemented support for typed system notifications and dynamic template extension ([#24](https://github.com/ibexa/notifications/pull/24))

## [ibexa/post-install](https://github.com/ibexa/post-install) changes between [v5.0.1](https://github.com/ibexa/post-install/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/post-install/releases/tag/v5.0.2)


No significant changes.

## [ibexa/rest](https://github.com/ibexa/rest) changes between [v5.0.1](https://github.com/ibexa/rest/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/rest/releases/tag/v5.0.2)


No significant changes.

## [ibexa/search](https://github.com/ibexa/search) changes between [v5.0.1](https://github.com/ibexa/search/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/search/releases/tag/v5.0.2)


No significant changes.

## [ibexa/solr](https://github.com/ibexa/solr) changes between [v5.0.1](https://github.com/ibexa/solr/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/solr/releases/tag/v5.0.2)


No significant changes.

## [ibexa/standard-design](https://github.com/ibexa/standard-design) changes between [v5.0.1](https://github.com/ibexa/standard-design/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/standard-design/releases/tag/v5.0.2)


No significant changes.

## [ibexa/system-info](https://github.com/ibexa/system-info) changes between [v5.0.1](https://github.com/ibexa/system-info/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/system-info/releases/tag/v5.0.2)


### Improvements

- [IBX-10440](https://issues.ibexa.co/browse/IBX-10440): Changed base icon size ([#80](https://github.com/ibexa/system-info/pull/80))

## [ibexa/twig-components](https://github.com/ibexa/twig-components) changes between [v5.0.1](https://github.com/ibexa/twig-components/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/twig-components/releases/tag/v5.0.2)


No significant changes.

## [ibexa/user](https://github.com/ibexa/user) changes between [v5.0.1](https://github.com/ibexa/user/releases/tag/v5.0.1) and [v5.0.2](https://github.com/ibexa/user/releases/tag/v5.0.2)


### Bugs

- [IBX-10414](https://issues.ibexa.co/browse/IBX-10414): Dropped update and edit button from settings page ([#117](https://github.com/ibexa/user/pull/117))
