# Changelog

## NEXT RELEASE

## v1.0

* **BREAKING** PHP 8.3 or higher is now required (previously PHP 8.1)
* **BREAKING** Symfony 6.4 support is dropped, this bundle requires Symfony 7 or 8 now
* **BREAKING** `nesbot/carbon` was upgraded to `^3.0` (previously `^2.73`)
* **BREAKING** The `EFrane\TusBundle\Bundle\` namespace prefix was removed. All classes moved up
  one level, e.g. the bundle class is now `EFrane\TusBundle\TusBundle` instead of
  `EFrane\TusBundle\Bundle\TusBundle`. Update any class references, service definitions and
  `use` statements accordingly.
* **BREAKING** All bundle classes are now `final` and can no longer be extended. If you
  extended `TusController`, `ServerBridge`, `RouteLoader` or any other bundle class, you need
  to use composition instead of inheritance.
* **BREAKING** `TusController::tusAction()` was replaced by `__invoke()`. The registered routes
  now point to `EFrane\TusBundle\Controller\TusController` directly, so any custom routing or
  controller override referencing `tusAction` must be updated.
* **BREAKING** `ServerBridge::$server` is now `private` instead of `protected`.
* Added an e2e test setup based on Playwright
* Extended the test suite around the cache stores
* Fixed the file cache store being registered in the container even when it has no class
* Migrated the docs to VitePress
* Updated dev tooling: PHPStan 2 at level 9, PHPUnit 11+ configuration, PHP-CS-Fixer with PHP 8.3 rules
* Ignored the two `predis/predis` advisories (PKSA-f9j7-4qg7-xnh7, PKSA-b567-hr8h-6y87) in the
  audit config: `ankitpokhrel/tus-php` 2.4 pins `predis/predis` to `^2.0.3` and no fixed 2.x
  release exists. The vulnerable code paths (cluster/replication connections, MONITOR parsing)
  are not used by the standalone `RedisStore` this bundle bridges to.

## v0.6

* **BREAKING** Symfony 4 and 5 support is dropped, this bundle requires Symfony 6 now
* **BREAKING** It is no longer possible to not define any package configuration
* **BREAKING** The `cache_dir` config no longer exists. Caching has been rewritten to allow
  bridging the native Symfony cache in addition to all the cache stores `tus-php` provides.
  
  If you want to keep the old behaviour, you need to change your config from
  
  ```yaml
  tus:
    cache_dir: 'your_value'
  ```
  
  to
 
  ```yaml
  tus:
    cache_type:
      file:
        dir: 'your_value'
  ```

  However, starting with this release, it is recommended to use the native cache instead:

  ```yaml
  tus:
    cache_type:
      native:
        enabled: true
  ```

## v0.5.1

* Minor autowiring fixes

## v0.5

First release.
