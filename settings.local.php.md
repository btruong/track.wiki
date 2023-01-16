`<?php`

`/**`
 `* @file`
 `* Local-only Drupal settings.`
 `*/`

`/**`
 `* Load services definition file.`
 `*`
 `* Each developer creates this file as part of the initial local setup. It`
 `* contains additional service definitions, which can override those before it.`
 `* Upon creating your `local.services.yml`, which is typically a copy of`
 `* `developnent.services.yml`, there will be 2 definition files in use locally:`
 `*`
 `* 1. services.yml: The core service container file loaded in settings.php.`
 `* 2. local.services.yml: Your local copy, which merge-overrides services.yml.`
 `*`
 `* On Pantheon servers, the opportunity for environment specific files exists.`
 `* If this becomes necessary, check `settings.pantheon.php` file for naming`
 `* conventions, e.g. `services.pantheon.production.yml`, as well as Pantheon's`
 `* documentation: https://pantheon.io/docs/services-yml/`
 `*/`
`$settings['container_yamls'][] = $app_root . '/' . $site_path . '/local.services.yml';`

`/**`
 `* Trusted host configuration.`
 `* https://www.drupal.org/docs/8/install/trusted-host-settings`
 `*`
 `* Lando any other development server URLs that you use, such as BrowserSync`
 `* need to be whitelisted, or you will be presented with errors when trying to`
 `* load the site locally.`
 `*/`
`$settings['trusted_host_patterns'] = array(`
    `// This will be the same, assuming you use the Lando configuration provided in`
    `// the root of this repository.`
    `'^reher.lndo\.site',`
    `// Common localhost entries`
    `'^localhost$',`
    `'^127\.0\.0\.1$',`
    `// BrowserSync Local`
    `// The port may be different on your local instance depending on how many`
    `// BrowserSync instances you currently have runnung. For example, if you have`
    `// two runing, the port used might be 3002, etc. When `npm run gulp` is`
    `// executed, this information will be displayed as part of the startup output.`
    `'^localhost:3000$',`
    `// BrowserSync External`
    `// The IP and potentially the port will most likely be different for you!`
    `// When `npm run gulp` is executed, this information will be displayed as part`
    `// of the startup output.`
    `'^192\.168\.1.\12:3000$',`
`);`

`/**`
 `* Disabling Caches`
 `*`
 `* IMPORTANT NOTE: The local.services.yml creates the `cache.backend.null``
 `* service definition. This must be created FIRST, before you are able use it.`
 `* Ensure that you clear the cache on your local instance BEFORE uncommenting`
 `* either of these lines.`
 `*`
 `* Note: You should test with Render Cache enabled, to ensure the correct`
 `* cacheability metadata is present (and hence the expected behavior). However,`
 `* in the early stages of development, and while working with templates`
 `* you may want to disable it.`
 `*/`
`#$settings['cache']['bins']['render'] = 'cache.backend.null';`
`#$settings['cache']['bins']['dynamic_page_cache'] = 'cache.backend.null';`

`/**`
 `* Configuration Overrides`
 `* https://www.drupal.org/docs/8/api/configuration-api/configuration-override-system`
 `*`
 `* The following settings are overrides for the settings defined in the site`
 `* configuration.`
 `*`
 `* Note: These changes will NOT be reflected in the administrative interface. If`
 `* you check there, it will appear as though these settings have not changed.`
 `* However, the code below does in fact override that configuration.`
 `*/`

`// Database Logging`
`// Overrides https://discoverla.lndo.site/admin/config/development/logging`
`$config['system.logging']['error_level'] = 'verbose';`
`$config['dblog.settings']['row_limit'] = 1000;`

`// Performance settings`
`// Overrides https://discoverla.lndo.site/admin/config/development/performance)`
`$config['system.performance']['cache']['page']['use_internal'] = FALSE;`
`$config['system.performance']['response']['gzip'] = FALSE;`
`$config['system.performance']['css']['preprocess'] = FALSE;`
`$config['system.performance']['css']['gzip'] = FALSE;`
`$config['system.performance']['js']['preprocess'] = FALSE;`
`$config['system.performance']['js']['gzip'] = FALSE;`

`// File settings`
`// Overrides https://reher.lndo.site//admin/config/media/file-system`
`$config['system.file']['path']['temporary'] = '/tmp';`

`/**`
 `* Salt for one-time login links, cancel links, form tokens, etc.`
 `*`
 `* This variable is set to be set to a random value by the installer. The site`
 `* is already installedm but Drupal 8 will not run without a hash salt. This`
 `* value doesn't need to be the same one set on the Pantheon platform. Any`
 `* sufficiently long random string will do.`
 `*/`
`$settings['hash_salt'] = 'WHATEVER';`

`// Stage file Proxy`
`$config['stage_file_proxy.settings']['origin'] = 'http://dev-reher.pantheonsite.io';`

`$settings['skip_permissions_hardening'] = TRUE;`