ibexa/oss v5.0.7 change log

Changes since v5.0.6

## [ibexa/admin-ui](https://github.com/ibexa/admin-ui) changes between [v5.0.6](https://github.com/ibexa/admin-ui/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/admin-ui/releases/tag/v5.0.7)


### Improvements

- [IBX-10827](https://ibexa.atlassian.net/browse/IBX-10827): Added extensibility point to richtext config ([#1816](https://github.com/ibexa/admin-ui/pull/1816))
- [IBX-11279](https://ibexa.atlassian.net/browse/IBX-11279): Added the addTagsFromString function to split the string from the paste ([#1832](https://github.com/ibexa/admin-ui/pull/1832))
- [IBX-11273](https://ibexa.atlassian.net/browse/IBX-11273): Fixed anchor links with translations enabled ([#1829](https://github.com/ibexa/admin-ui/pull/1829))
- [IBX-11260](https://ibexa.atlassian.net/browse/IBX-11260): Fixed dropdown lazy initialization for dynamically populated translation selects ([#1834](https://github.com/ibexa/admin-ui/pull/1834))
- [IBX-11391](https://ibexa.atlassian.net/browse/IBX-11391): Handled deleted creator for trash item when listing items ([#1837](https://github.com/ibexa/admin-ui/pull/1837))
- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#1851](https://github.com/ibexa/admin-ui/pull/1851))
- [IBX-10834](https://ibexa.atlassian.net/browse/IBX-10834): Handled display custom product tours ([#1820](https://github.com/ibexa/admin-ui/pull/1820))
- [IBX-11440](https://ibexa.atlassian.net/browse/IBX-11440): Rendering glitch ([#1857](https://github.com/ibexa/admin-ui/pull/1857))
- [IBX-11458](https://ibexa.atlassian.net/browse/IBX-11458): Other customers Have also seen product menu displays Go to content ([#1853](https://github.com/ibexa/admin-ui/pull/1853))
- [IBX-11370](https://ibexa.atlassian.net/browse/IBX-11370): Added parameter offset for tooltips ([#1845](https://github.com/ibexa/admin-ui/pull/1845))
- [IBX-11492](https://ibexa.atlassian.net/browse/IBX-11492): Added content edit translation selector extension point ([#1858](https://github.com/ibexa/admin-ui/pull/1858))
- [IBX-10602](https://ibexa.atlassian.net/browse/IBX-10602): Refactored `NodeFactory` to fetch translations for n first items with a new endpoint fetching translated names ([#1777](https://github.com/ibexa/admin-ui/pull/1777))
- [IBX-10602](https://ibexa.atlassian.net/browse/IBX-10602): Merged branch `4.6` ([#1863](https://github.com/ibexa/admin-ui/pull/1863))
- [IBX-10943](https://ibexa.atlassian.net/browse/IBX-10943): [Behat] Fixed change password button name ([#1867](https://github.com/ibexa/admin-ui/pull/1867))
- [IBX-11289](https://ibexa.atlassian.net/browse/IBX-11289): Added dropdown in tables for action cell if there are more… ([#1855](https://github.com/ibexa/admin-ui/pull/1855))
- [IBX-11437](https://ibexa.atlassian.net/browse/IBX-11437): Passed target language when creating new content draft during translation ([#1856](https://github.com/ibexa/admin-ui/pull/1856))
- [IBX-11501](https://ibexa.atlassian.net/browse/IBX-11501): Handle left position in popup menu ([#1861](https://github.com/ibexa/admin-ui/pull/1861))
- [IBX-11127](https://ibexa.atlassian.net/browse/IBX-11127): Datepicker is always in english despite BO language change ([#1806](https://github.com/ibexa/admin-ui/pull/1806))

## [ibexa/admin-ui-assets](https://github.com/ibexa/admin-ui-assets) changes between [v5.0.6](https://github.com/ibexa/admin-ui-assets/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/admin-ui-assets/releases/tag/v5.0.7)


No significant changes.

## [ibexa/content-forms](https://github.com/ibexa/content-forms) changes between [v5.0.6](https://github.com/ibexa/content-forms/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/content-forms/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#108](https://github.com/ibexa/content-forms/pull/108))

## [ibexa/core](https://github.com/ibexa/core) changes between [v5.0.6](https://github.com/ibexa/core/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/core/releases/tag/v5.0.7)


### Improvements

- [IBX-11259](https://ibexa.atlassian.net/browse/IBX-11259): Fixed download file by id by additionally handling queries version and language ([#718](https://github.com/ibexa/core/pull/718))
- [IBX-3035](https://ibexa.atlassian.net/browse/IBX-3035): [Twig] Allowed passing parameters to `ibexa render` function ([#674](https://github.com/ibexa/core/pull/674))
- [IBX-11401](https://ibexa.atlassian.net/browse/IBX-11401): Fixed embedding default model inheritance and added field name fallback prefixes ([#719](https://github.com/ibexa/core/pull/719))
- [IBX-11179](https://ibexa.atlassian.net/browse/IBX-11179): Updated PHP versions in CI configuration with 8.3 and 8.4 ([#724](https://github.com/ibexa/core/pull/724))
- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#709](https://github.com/ibexa/core/pull/709))
- [IBX-11383](https://ibexa.atlassian.net/browse/IBX-11383): Hash image file in a deterministic way during storing to avoid pilling up duplicates ([#725](https://github.com/ibexa/core/pull/725))
- [IBX-11437](https://ibexa.atlassian.net/browse/IBX-11437): Implemented reference aware external storage ([#730](https://github.com/ibexa/core/pull/730))
- [IBX-11474](https://ibexa.atlassian.net/browse/IBX-11474): Added `ibexa/cloud` existence check for the existing projects ([#741](https://github.com/ibexa/core/pull/741))
- [IBX-11437](https://ibexa.atlassian.net/browse/IBX-11437): Merged branch `4.6` ([#743](https://github.com/ibexa/core/pull/743))
- [IBX-11489](https://ibexa.atlassian.net/browse/IBX-11489): Added attributes from access_control to request into _access_control_attributes

## [ibexa/core-persistence](https://github.com/ibexa/core-persistence) changes between [v5.0.6](https://github.com/ibexa/core-persistence/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/core-persistence/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#36](https://github.com/ibexa/core-persistence/pull/36))

## [ibexa/core-search](https://github.com/ibexa/core-search) changes between [v5.0.6](https://github.com/ibexa/core-search/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/core-search/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#20](https://github.com/ibexa/core-search/pull/20))

## [ibexa/cron](https://github.com/ibexa/cron) changes between [v5.0.6](https://github.com/ibexa/cron/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/cron/releases/tag/v5.0.7)


No significant changes.

## [ibexa/design-engine](https://github.com/ibexa/design-engine) changes between [v5.0.6](https://github.com/ibexa/design-engine/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/design-engine/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#42](https://github.com/ibexa/design-engine/pull/42))

## [ibexa/doctrine-schema](https://github.com/ibexa/doctrine-schema) changes between [v5.0.6](https://github.com/ibexa/doctrine-schema/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/doctrine-schema/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#39](https://github.com/ibexa/doctrine-schema/pull/39))

## [ibexa/fieldtype-matrix](https://github.com/ibexa/fieldtype-matrix) changes between [v5.0.6](https://github.com/ibexa/fieldtype-matrix/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/fieldtype-matrix/releases/tag/v5.0.7)


### Improvements

- [IBX-11179](https://ibexa.atlassian.net/browse/IBX-11179): Updated PHP versions in CI configuration with 8.3 and 8.4 ([#81](https://github.com/ibexa/fieldtype-matrix/pull/81))
- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#84](https://github.com/ibexa/fieldtype-matrix/pull/84))
- [IBX-11606](https://ibexa.atlassian.net/browse/IBX-11606): Replaced deprecated `@=resolver` GraphQL syntax ([#88](https://github.com/ibexa/fieldtype-matrix/pull/88))

## [ibexa/fieldtype-query](https://github.com/ibexa/fieldtype-query) changes between [v5.0.6](https://github.com/ibexa/fieldtype-query/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/fieldtype-query/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#50](https://github.com/ibexa/fieldtype-query/pull/50))
- [IBX-11606](https://ibexa.atlassian.net/browse/IBX-11606): Replaced deprecated `@=resolver` GraphQL syntax ([#51](https://github.com/ibexa/fieldtype-query/pull/51))

## [ibexa/fieldtype-richtext](https://github.com/ibexa/fieldtype-richtext) changes between [v5.0.6](https://github.com/ibexa/fieldtype-richtext/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/fieldtype-richtext/releases/tag/v5.0.7)


### Improvements

- [IBX-10827](https://ibexa.atlassian.net/browse/IBX-10827): Added option to extend ezpublish.rng schema ([#281](https://github.com/ibexa/fieldtype-richtext/pull/281))
- [IBX-11099](https://ibexa.atlassian.net/browse/IBX-11099): Added checks if configValue is Element ([#285](https://github.com/ibexa/fieldtype-richtext/pull/285))
- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#286](https://github.com/ibexa/fieldtype-richtext/pull/286))

## [ibexa/graphql](https://github.com/ibexa/graphql) changes between [v5.0.6](https://github.com/ibexa/graphql/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/graphql/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#97](https://github.com/ibexa/graphql/pull/97))
- [IBX-11606](https://ibexa.atlassian.net/browse/IBX-11606): Bumped `overblog/graphql-bundle` and resolved deprecations ([#98](https://github.com/ibexa/graphql/pull/98))

## [ibexa/http-cache](https://github.com/ibexa/http-cache) changes between [v5.0.6](https://github.com/ibexa/http-cache/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/http-cache/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#77](https://github.com/ibexa/http-cache/pull/77))

## [ibexa/i18n](https://github.com/ibexa/i18n) changes between [v5.0.6](https://github.com/ibexa/i18n/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/i18n/releases/tag/v5.0.7)


No significant changes.

## 

## [ibexa/messenger](https://github.com/ibexa/messenger) changes between [v5.0.6](https://github.com/ibexa/messenger/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/messenger/releases/tag/v5.0.7)


No significant changes.

## [ibexa/notifications](https://github.com/ibexa/notifications) changes between [v5.0.6](https://github.com/ibexa/notifications/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/notifications/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#28](https://github.com/ibexa/notifications/pull/28))

## [ibexa/post-install](https://github.com/ibexa/post-install) changes between [v5.0.6](https://github.com/ibexa/post-install/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/post-install/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#104](https://github.com/ibexa/post-install/pull/104))
- [IBX-11474](https://ibexa.atlassian.net/browse/IBX-11474): Deprecated `IbexaSetupCommand` in favor of `ibexa/cloud` package existence check ([#105](https://github.com/ibexa/post-install/pull/105))

## [ibexa/rest](https://github.com/ibexa/rest) changes between [v5.0.6](https://github.com/ibexa/rest/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/rest/releases/tag/v5.0.7)


### Improvements

- [IBX-10396](https://ibexa.atlassian.net/browse/IBX-10396): Added support for x-ibexa-example-file in request files ([#212](https://github.com/ibexa/rest/pull/212))
- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#215](https://github.com/ibexa/rest/pull/215))

## [ibexa/search](https://github.com/ibexa/search) changes between [v5.0.6](https://github.com/ibexa/search/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/search/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#67](https://github.com/ibexa/search/pull/67))

## [ibexa/solr](https://github.com/ibexa/solr) changes between [v5.0.6](https://github.com/ibexa/solr/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/solr/releases/tag/v5.0.7)


### Improvements

- [IBX-11401](https://ibexa.atlassian.net/browse/IBX-11401): Added generic dense vector dynamic fields for dimension-based embedding suffixes ([#111](https://github.com/ibexa/solr/pull/111))
- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#114](https://github.com/ibexa/solr/pull/114))
- [IBX-9650](https://ibexa.atlassian.net/browse/IBX-9650): Used tagged iterator to inject criterion and sort clause visitors  ([#112](https://github.com/ibexa/solr/pull/112))

## [ibexa/standard-design](https://github.com/ibexa/standard-design) changes between [v5.0.6](https://github.com/ibexa/standard-design/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/standard-design/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#34](https://github.com/ibexa/standard-design/pull/34))

## [ibexa/system-info](https://github.com/ibexa/system-info) changes between [v5.0.6](https://github.com/ibexa/system-info/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/system-info/releases/tag/v5.0.7)


No significant changes.

## [ibexa/twig-components](https://github.com/ibexa/twig-components) changes between [v5.0.6](https://github.com/ibexa/twig-components/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/twig-components/releases/tag/v5.0.7)


### Improvements

- [IBX-10990](https://ibexa.atlassian.net/browse/IBX-10990): Introduced `ibexa.Table` component
- [IBX-10990](https://ibexa.atlassian.net/browse/IBX-10990): Introduced `ibexa.Table` component ([#28](https://github.com/ibexa/twig-components/pull/28))

## [ibexa/user](https://github.com/ibexa/user) changes between [v5.0.6](https://github.com/ibexa/user/releases/tag/v5.0.6) and [v5.0.7](https://github.com/ibexa/user/releases/tag/v5.0.7)


### Improvements

- [IBX-11247](https://ibexa.atlassian.net/browse/IBX-11247): Bumped `symfony/*` to 7.4 LTS ([#121](https://github.com/ibexa/user/pull/121))
