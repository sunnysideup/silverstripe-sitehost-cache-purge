# Sitehost (best hosting company in the world) Cache Purge

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-sitehost-cache-purge.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-sitehost-cache-purge)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-sitehost-cache-purge/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-sitehost-cache-purge/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-sitehost-cache-purge/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-sitehost-cache-purge?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/sitehost-cache-purge/version)](https://packagist.org/packages/sunnysideup/sitehost-cache-purge)
[![License](https://poser.pugx.org/sunnysideup/sitehost-cache-purge/license)](https://packagist.org/packages/sunnysideup/sitehost-cache-purge)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/sitehost-cache-purge/d/monthly)](https://packagist.org/packages/sunnysideup/sitehost-cache-purge)

## TL;DR

1. add the following settings to your `.env` file

    ```.env
    # API KEY: 
    # see: https://cp.sitehost.nz/api/list-keys
    SS_SITEHOST_API_KEY="foo" 

    # CLIENT ID
    # see: https://cp.sitehost.nz/ (top-left of screen)
    SS_SITEHOST_CLIENT_ID=123 

    # SERVER ID
    # see: go to server list https://cp.sitehost.nz/servers/, click on server, 
    # you end up on https://cp.sitehost.nz/servers/manage/server/YYY - YYY is server name. 
    SS_SITEHOST_SERVER="bar"  


    # STACK NAME
    # see: go to the container list https://cp.sitehost.nz/cloud/containers, click on container, 
    # you end up on https://cp.sitehost.nz/cloud/manage-container/server/ch-cyp-cc/stack/ZZZ - ZZZ is stack / container name. 

    SS_SITEHOST_NAME="foobar" # see: 
    ```

    Note you can also set these values using the yml configuration:

    ```yml
    ---
    Name: sitehost-cache-purge-config
    After: 'framework'
    ---    
    Sunnysideup\SitehostCachePurge\Api\SitehostPurgeCache:
      api_key: foo
      client_id: 123
      server_id: bar
      name_id: foobar
    ```

2. to clear/purge the cache, run `/dev/?flush=all`

3. everytime you save **publish** a page, the cache will be cleared/purged.

4. to clear/purge the cache on other `dataobjects`, do this:

   ```yml
    # see https://docs.silverstripe.org/en/developer_guides/configuration/configuration/
    ---
    Name: sitehost-cache-purge-dataobjects
    After: 'framework'
    ---
    MyDataObject:
      extensions:
        - Sunnysideup\SitehostCachePurge\Extensions\SitehostWriteExtension
   ```

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/sitehost-cache-purge
```

### Configuration

In the `_config` folder you will find the `sitehost-cache-purge.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `sitehost-cache-purge.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
