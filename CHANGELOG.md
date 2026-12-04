# Changelog

All notable changes to opscale-co/nova-api will be documented in this file.

## <small>2.0.1 (2026-12-04)</small>

* fix(migrations): keep FK and index names within MariaDB/MySQL 64-char limit ([73adfeb](https://github.com/opscale-co/notification-center/commit/73adfeb))

## 2.0.0 (2026-11-07)

* feat(laravel): require Laravel 13, drop Laravel 11/12 ([d038568](https://github.com/opscale-co/notification-center/commit/d038568))


### BREAKING CHANGE

* requires the Laravel 13 toolchain; drops Laravel 11/12.

Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>

## 1.3.0 (2026-11-03)

* feat(actions): convert Nova actions to multi-surface Opscale actions ([08e3f13](https://github.com/opscale-co/notification-center/commit/08e3f13))

## <small>1.2.3 (2026-10-05)</small>

* fix(actions): make TrackEvent asListener signature compatible with parent ([f01c120](https://github.com/opscale-co/notification-center/commit/f01c120))

## <small>1.2.2 (2026-10-05)</small>

* fix(deps): update opscale-co/actions to v4 and bump nova-dynamic-resources ([b4db170](https://github.com/opscale-co/notification-center/commit/b4db170))

## <small>1.2.1 (2026-09-10)</small>

* fix(actions): validate delivery_id against correct deliveries table ([7f0cf76](https://github.com/opscale-co/notification-center/commit/7f0cf76))

## 1.2.0 (2026-09-02)

* feat(notifications): add single-profile delivery and notification blueprints ([27debc6](https://github.com/opscale-co/notification-center/commit/27debc6))

## <small>1.1.7 (2026-09-02)</small>

* fix(deps): update all dependencies to latest and adapt to opscale actions v3 ([9cf7646](https://github.com/opscale-co/notification-center/commit/9cf7646))

## <small>1.1.6 (2026-02-19)</small>

* Merge branch 'main' of https://github.com/opscale-co/notification-center ([9adbbdb](https://github.com/opscale-co/notification-center/commit/9adbbdb))
* fix(webpush): fixed service worker compatibility with mobile ([6c97b9c](https://github.com/opscale-co/notification-center/commit/6c97b9c))

## <small>1.1.5 (2026-02-18)</small>

* Merge branch 'main' of https://github.com/opscale-co/notification-center ([7cb4832](https://github.com/opscale-co/notification-center/commit/7cb4832))
* refactor(project): improvements in UX ([34a73f8](https://github.com/opscale-co/notification-center/commit/34a73f8))
* chore(translations): added translations for enums ([1fb0123](https://github.com/opscale-co/notification-center/commit/1fb0123))

## <small>1.1.4 (2026-02-17)</small>

* Merge branch 'main' of https://github.com/opscale-co/notification-center ([01af05b](https://github.com/opscale-co/notification-center/commit/01af05b))
* fix(service worker): chnaged order of permission request ([993eac5](https://github.com/opscale-co/notification-center/commit/993eac5))
* fix(template): fixed uri key hiding dynamic resources templates ([e5772a5](https://github.com/opscale-co/notification-center/commit/e5772a5))

## <small>1.1.3 (2026-02-17)</small>

* fix(notifications): fixed webpush action and whatsapp arguments ([3ac3d03](https://github.com/opscale-co/notification-center/commit/3ac3d03))

## <small>1.1.2 (2026-02-17)</small>

* Merge branch 'main' of https://github.com/opscale-co/notification-center ([d72dfb2](https://github.com/opscale-co/notification-center/commit/d72dfb2))
* fix(webpush): fixed script loading time ([4d0d134](https://github.com/opscale-co/notification-center/commit/4d0d134))

## <small>1.1.1 (2026-02-17)</small>

* Merge branch 'main' of https://github.com/opscale-co/notification-center ([bdd55c0](https://github.com/opscale-co/notification-center/commit/bdd55c0))
* fix(webpush): fixed https issue when subscribing ([a8c04d1](https://github.com/opscale-co/notification-center/commit/a8c04d1))

## 1.1.0 (2026-02-17)

* Merge branch 'main' of https://github.com/opscale-co/notification-center ([ab8a818](https://github.com/opscale-co/notification-center/commit/ab8a818))
* feat(notification): type can be defined in template ([30f18b6](https://github.com/opscale-co/notification-center/commit/30f18b6))

## <small>1.0.2 (2026-02-16)</small>

* Merge branch 'main' of https://github.com/opscale-co/notification-center ([448ed4b](https://github.com/opscale-co/notification-center/commit/448ed4b))
* fix(executenotificationstrategy): update profiles pulling in notification deliveries ([f6b9b29](https://github.com/opscale-co/notification-center/commit/f6b9b29))

## <small>1.0.1 (2026-02-16)</small>

* Merge branch 'main' of https://github.com/opscale-co/notification-center ([5900764](https://github.com/opscale-co/notification-center/commit/5900764))
* fix(audience): added repository for pulling profiles ([00b5319](https://github.com/opscale-co/notification-center/commit/00b5319))

## 1.0.0 (2026-02-12)

* style(phpunit): foxed typo ([e898bc2](https://github.com/opscale-co/notification-center/commit/e898bc2))
* feat(project): first release ([35ff7d3](https://github.com/opscale-co/notification-center/commit/35ff7d3))
* Initial commit ([a996a94](https://github.com/opscale-co/notification-center/commit/a996a94))

# Changelog

All notable changes to `notification-center` will be documented in this file

## 1.0.0 - 2024-XX-XX

- initial release
