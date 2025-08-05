ibexa/oss v4.6.22 change log

Changes since v4.6.21

## [ibexa/admin-ui](https://github.com/ibexa/admin-ui) changes between [v4.6.21](https://github.com/ibexa/admin-ui/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/admin-ui/releases/tag/v4.6.22)


### Improvements

- [IBX-10299](https://issues.ibexa.co/browse/IBX-10299): Moved users-with-permission-info endpoint to ibexa/share ([#1631](https://github.com/ibexa/admin-ui/pull/1631))
- [IBX-10204](https://issues.ibexa.co/browse/IBX-10204): Updated create/edit content header ([#1630](https://github.com/ibexa/admin-ui/pull/1630))
- [IBX-9730](https://issues.ibexa.co/browse/IBX-9730): Taxonomy subtree limitation

### Bugs

- [IBX-8316](https://issues.ibexa.co/browse/IBX-8316): Modal for taxonomy entry assignment field displaying not perfectly with page builder ([#1524](https://github.com/ibexa/admin-ui/pull/1524))
- [IBX-10122](https://issues.ibexa.co/browse/IBX-10122): Fixed misspelled IncludedIcon component ([#1577](https://github.com/ibexa/admin-ui/pull/1577))
- [IBX-8561](https://issues.ibexa.co/browse/IBX-8561): Fixed relation list when trying to display unauthorized content ([#1594](https://github.com/ibexa/admin-ui/pull/1594))
- [IBX-6554](https://issues.ibexa.co/browse/IBX-6554): Prevent Twig errors when location is not defined in Location View ([#1517](https://github.com/ibexa/admin-ui/pull/1517))
- [IBX-8697](https://issues.ibexa.co/browse/IBX-8697): ezkeyword invalid state fix ([#1610](https://github.com/ibexa/admin-ui/pull/1610))
- [IBX-9895](https://issues.ibexa.co/browse/IBX-9895): Encoded location search query identifier ([#1611](https://github.com/ibexa/admin-ui/pull/1611))
- [IBX-10217](https://issues.ibexa.co/browse/IBX-10217): Encoded user search query identifier ([#1617](https://github.com/ibexa/admin-ui/pull/1617))
- [IBX-9807](https://issues.ibexa.co/browse/IBX-9807): Introduce date range single component ([#1582](https://github.com/ibexa/admin-ui/pull/1582))
- [IBX-9894](https://issues.ibexa.co/browse/IBX-9894): Prevented invitation form submission with the enter key ([#1607](https://github.com/ibexa/admin-ui/pull/1607))
- [IBX-9852](https://issues.ibexa.co/browse/IBX-9852): [Taggify] Added config flag to prevent adding tag by blur ([#1602](https://github.com/ibexa/admin-ui/pull/1602))
- [IBX-8638](https://issues.ibexa.co/browse/IBX-8638): Ensured last ancestor is valid before comparing paths in TrashItemData ([#1608](https://github.com/ibexa/admin-ui/pull/1608))
- [IBX-10125](https://issues.ibexa.co/browse/IBX-10125): Handled image upload failed request ([#1609](https://github.com/ibexa/admin-ui/pull/1609))
- [IBX-10221](https://issues.ibexa.co/browse/IBX-10221): Fixed 500 error when removing Site skeletons by improving location root checks ([#1625](https://github.com/ibexa/admin-ui/pull/1625))
- [IBX-6657](https://issues.ibexa.co/browse/IBX-6657): Fixed margin in ezauthor field ([#1628](https://github.com/ibexa/admin-ui/pull/1628))
- [IBX-10238](https://issues.ibexa.co/browse/IBX-10238): Unified table headlines in dashboard ([#1634](https://github.com/ibexa/admin-ui/pull/1634))
- [IBX-10240](https://issues.ibexa.co/browse/IBX-10240): Fixed font color in trash creator filter ([#1627](https://github.com/ibexa/admin-ui/pull/1627))
- [IBX-6770](https://issues.ibexa.co/browse/IBX-6770): Fixed "All functions" policy spelling ([#1635](https://github.com/ibexa/admin-ui/pull/1635))
- [IBX-10207](https://issues.ibexa.co/browse/IBX-10207): Fixed dropdown empty state image ([#1637](https://github.com/ibexa/admin-ui/pull/1637))
- [IBX-10338](https://issues.ibexa.co/browse/IBX-10338): Cannot edit content after discarding creation ([#1644](https://github.com/ibexa/admin-ui/pull/1644))
- [IBX-8754](https://issues.ibexa.co/browse/IBX-8754): Fixed label spacing for content type fields options ([#1640](https://github.com/ibexa/admin-ui/pull/1640))
- [IBX-10265](https://issues.ibexa.co/browse/IBX-10265): Introduced extension point to dynamically resolve edit controller ([#1636](https://github.com/ibexa/admin-ui/pull/1636))
- [IBX-9838](https://issues.ibexa.co/browse/IBX-9838): Fixed edit option in three-dot menu remains clickable despite insufficient user permissions ([#1525](https://github.com/ibexa/admin-ui/pull/1525))
- [IBX-10358](https://issues.ibexa.co/browse/IBX-10358): Close icon in AI Assistant is barely visible ([#1653](https://github.com/ibexa/admin-ui/pull/1653))
- [IBX-9978](https://issues.ibexa.co/browse/IBX-9978): Fixed media field checkboxes alignment ([#1639](https://github.com/ibexa/admin-ui/pull/1639))
- [IBX-10079](https://issues.ibexa.co/browse/IBX-10079): Fixed doubled options label ([#1652](https://github.com/ibexa/admin-ui/pull/1652))
- [IBX-9977](https://issues.ibexa.co/browse/IBX-9977): Fixed validation message styles ([#1643](https://github.com/ibexa/admin-ui/pull/1643))
- [IBX-8779](https://issues.ibexa.co/browse/IBX-8779): Fix focus mode button in user menu on Safari ([#1622](https://github.com/ibexa/admin-ui/pull/1622))
- [IBX-8167](https://issues.ibexa.co/browse/IBX-8167): creators list covered by chevron ([#1623](https://github.com/ibexa/admin-ui/pull/1623))
- [IBX-9674](https://issues.ibexa.co/browse/IBX-9674): Fixed value coverage by action btns ([#1626](https://github.com/ibexa/admin-ui/pull/1626))
- [IBX-10064](https://issues.ibexa.co/browse/IBX-10064): Fix notification close removes focus from dropdown ([#1597](https://github.com/ibexa/admin-ui/pull/1597))
- [IBX-10145](https://issues.ibexa.co/browse/IBX-10145): Fixed clickable area for ibexa-toggle ([#1600](https://github.com/ibexa/admin-ui/pull/1600))
- [IBX-7628](https://issues.ibexa.co/browse/IBX-7628): Widen trash & settings content ([#1568](https://github.com/ibexa/admin-ui/pull/1568))
- [IBX-10391](https://issues.ibexa.co/browse/IBX-10391):[UDW] Set white background for tree view ([#1658](https://github.com/ibexa/admin-ui/pull/1658))
- [IBX-10417](https://issues.ibexa.co/browse/IBX-10417): Removed redundant information in header create/edit ([#1663](https://github.com/ibexa/admin-ui/pull/1663))

## [ibexa/admin-ui-assets](https://github.com/ibexa/admin-ui-assets) changes between [v4.6.21](https://github.com/ibexa/admin-ui-assets/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/admin-ui-assets/releases/tag/v4.6.22)


### Improvements

- [IBX-10261](https://issues.ibexa.co/browse/IBX-10261): Enabled special characters plugin in CKE ([#36](https://github.com/ibexa/admin-ui-assets/pull/36))

## [ibexa/content-forms](https://github.com/ibexa/content-forms) changes between [v4.6.21](https://github.com/ibexa/content-forms/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/content-forms/releases/tag/v4.6.22)


No significant changes.

## [ibexa/core](https://github.com/ibexa/core) changes between [v4.6.21](https://github.com/ibexa/core/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/core/releases/tag/v4.6.22)


### Improvements

- [IBX-9060](https://issues.ibexa.co/browse/IBX-9060): Added API to filter notifications ([#520](https://github.com/ibexa/core/pull/520))
- [IBX-9845](https://issues.ibexa.co/browse/IBX-9845): Added test skipping for Solr doesn't support shard URL ([#593](https://github.com/ibexa/core/pull/593))
- [IBX-9060](https://issues.ibexa.co/browse/IBX-9060): Added TypedNotificationRenderer interface for notification type labeling ([#610](https://github.com/ibexa/core/pull/610))
- [IBX-9060](https://issues.ibexa.co/browse/IBX-9060): Updated StatusCriterionHandler to use `in` expression for multi-status support ([#627](https://github.com/ibexa/core/pull/627))

### Bugs

- [IBX-9328](https://issues.ibexa.co/browse/IBX-9328): Added the `users_group_root_subtree_path` config parameter ([#594](https://github.com/ibexa/core/pull/594))
- [IBX-8697](https://issues.ibexa.co/browse/IBX-8697): Added validation for Keyword field type values in content and tests ([#592](https://github.com/ibexa/core/pull/592))
- [IBX-10283](https://issues.ibexa.co/browse/IBX-10283): Added urlAlias $id validation ([#617](https://github.com/ibexa/core/pull/617))
- [IBX-10159](https://issues.ibexa.co/browse/IBX-10159): Corrected generate dfs_database_url parameter for Ibexa Cloud ([#595](https://github.com/ibexa/core/pull/595))
- [IBX-10116](https://issues.ibexa.co/browse/IBX-10116): Fixed `ibexa_render()` not using decorated fragment renders ([#579](https://github.com/ibexa/core/pull/579))
- [IBX-10263](https://issues.ibexa.co/browse/IBX-10263): Allowed hyphens in HostText and UriText siteaccess matchers ([#623](https://github.com/ibexa/core/pull/623))

## [ibexa/core-persistence](https://github.com/ibexa/core-persistence) changes between [v4.6.21](https://github.com/ibexa/core-persistence/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/core-persistence/releases/tag/v4.6.22)


### Improvements

- [IBX-10219](https://issues.ibexa.co/browse/IBX-10219): Fixed handling multiple relationship comparison ([#31](https://github.com/ibexa/core-persistence/pull/31))

## [ibexa/core-search](https://github.com/ibexa/core-search) changes between [v4.6.21](https://github.com/ibexa/core-search/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/core-search/releases/tag/v4.6.22)


No significant changes.

## [ibexa/cron](https://github.com/ibexa/cron) changes between [v4.6.21](https://github.com/ibexa/cron/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/cron/releases/tag/v4.6.22)


No significant changes.

## [ibexa/design-engine](https://github.com/ibexa/design-engine) changes between [v4.6.21](https://github.com/ibexa/design-engine/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/design-engine/releases/tag/v4.6.22)


No significant changes.

## [ibexa/doctrine-schema](https://github.com/ibexa/doctrine-schema) changes between [v4.6.21](https://github.com/ibexa/doctrine-schema/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/doctrine-schema/releases/tag/v4.6.22)


No significant changes.

## [ibexa/fieldtype-matrix](https://github.com/ibexa/fieldtype-matrix) changes between [v4.6.21](https://github.com/ibexa/fieldtype-matrix/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/fieldtype-matrix/releases/tag/v4.6.22)


No significant changes.

## [ibexa/fieldtype-query](https://github.com/ibexa/fieldtype-query) changes between [v4.6.21](https://github.com/ibexa/fieldtype-query/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/fieldtype-query/releases/tag/v4.6.22)


No significant changes.

## [ibexa/fieldtype-richtext](https://github.com/ibexa/fieldtype-richtext) changes between [v4.6.21](https://github.com/ibexa/fieldtype-richtext/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/fieldtype-richtext/releases/tag/v4.6.22)


### Improvements

- [IBX-10261](https://issues.ibexa.co/browse/IBX-10261): Enabled special characters plugin in CKE ([#246](https://github.com/ibexa/fieldtype-richtext/pull/246))

### Bugs

- [IBX-10087](https://issues.ibexa.co/browse/IBX-10087): Left-aligned image overlaps with blocks in Richtext field ([#242](https://github.com/ibexa/fieldtype-richtext/pull/242))
- [IBX-10262](https://issues.ibexa.co/browse/IBX-10262): Renamed and refactored `CustomTagsValidator` to support both Custom Tags and Styles ([#253](https://github.com/ibexa/fieldtype-richtext/pull/253))
- [IBX-10068](https://issues.ibexa.co/browse/IBX-10068): Unified list style for nested lists ([#247](https://github.com/ibexa/fieldtype-richtext/pull/247))

## [ibexa/graphql](https://github.com/ibexa/graphql) changes between [v4.6.21](https://github.com/ibexa/graphql/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/graphql/releases/tag/v4.6.22)


### Bugs

- [IBX-8417](https://issues.ibexa.co/browse/IBX-8417): Added the ability to enable pagination for ezobjectrelationlist field ([#84](https://github.com/ibexa/graphql/pull/84))

## [ibexa/http-cache](https://github.com/ibexa/http-cache) changes between [v4.6.21](https://github.com/ibexa/http-cache/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/http-cache/releases/tag/v4.6.22)


No significant changes.

## [ibexa/i18n](https://github.com/ibexa/i18n) changes between [v4.6.21](https://github.com/ibexa/i18n/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/i18n/releases/tag/v4.6.22)


No significant changes.

## [ibexa/notifications](https://github.com/ibexa/notifications) changes between [v4.6.21](https://github.com/ibexa/notifications/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/notifications/releases/tag/v4.6.22)


No significant changes.

## [ibexa/post-install](https://github.com/ibexa/post-install) changes between [v4.6.21](https://github.com/ibexa/post-install/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/post-install/releases/tag/v4.6.22)


No significant changes.

## [ibexa/rest](https://github.com/ibexa/rest) changes between [v4.6.21](https://github.com/ibexa/rest/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/rest/releases/tag/v4.6.22)


### Bugs

- [IBX-9328](https://issues.ibexa.co/browse/IBX-9328): Implemented dedicated endpoint that handles user group creation under root ([#177](https://github.com/ibexa/rest/pull/177))
- [IBX-10283](https://issues.ibexa.co/browse/IBX-10283): Added urlAliasId route requirements ([#191](https://github.com/ibexa/rest/pull/191))
- [IBX-8677](https://issues.ibexa.co/browse/IBX-8677): Cast location to integer in copying content action ([#178](https://github.com/ibexa/rest/pull/178))
- [EZP-21059](https://issues.ibexa.co/browse/EZP-21059): Fixed infinite redirect loop in Ibexa\Rest\Server\Controller\Content::redirectCurrentVersionRelations 

## [ibexa/search](https://github.com/ibexa/search) changes between [v4.6.21](https://github.com/ibexa/search/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/search/releases/tag/v4.6.22)


### Bugs

- [IBX-9807](https://issues.ibexa.co/browse/IBX-9807): Adjusted date search criteria building ([#60](https://github.com/ibexa/search/pull/60))

## [ibexa/solr](https://github.com/ibexa/solr) changes between [v4.6.21](https://github.com/ibexa/solr/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/solr/releases/tag/v4.6.22)


### Improvements

- [IBX-9845](https://issues.ibexa.co/browse/IBX-9845): Added support for Solr 9.8+ ([#95](https://github.com/ibexa/solr/pull/95))

## [ibexa/standard-design](https://github.com/ibexa/standard-design) changes between [v4.6.21](https://github.com/ibexa/standard-design/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/standard-design/releases/tag/v4.6.22)


No significant changes.

## [ibexa/system-info](https://github.com/ibexa/system-info) changes between [v4.6.21](https://github.com/ibexa/system-info/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/system-info/releases/tag/v4.6.22)


No significant changes.

## [ibexa/twig-components](https://github.com/ibexa/twig-components) changes between [v4.6.21](https://github.com/ibexa/twig-components/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/twig-components/releases/tag/v4.6.22)


No significant changes.

## [ibexa/user](https://github.com/ibexa/user) changes between [v4.6.21](https://github.com/ibexa/user/releases/tag/v4.6.21) and [v4.6.22](https://github.com/ibexa/user/releases/tag/v4.6.22)


No significant changes.
