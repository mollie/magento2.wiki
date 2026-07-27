> ⚠️ **These docs are for version 2 of the Mollie extension for Magento® 2.**
> Are you using version 3? Then we recommend reading [Composer Reports a Higher Version on Packagist](https://github.com/mollie/magento2/blob/master/docs/en/INSTALLATION.md#composer-reports-a-higher-version-on-packagist) instead.

When installing the Mollie Magento 2 extension, you might run into this error:

```cli
Higher matching version X.X.X of mollie/magento2 was found in public repository packagist.org
than X.X.X in private https://repo.magento.com. Public package might've been taken over by a malicious entity,
please investigate and update package requirement to match the version from the private repository.
```

# Why is this happening?

A typical `composer.json` from a Magento installation includes two or more repositories:

- Packagist.org, including unless manually disabled.
- repo.magento.com, under the repositories attribute.

_There can be more repositories from different vendors in the `composer.json`, but these two are included in the default Magento installation._

This error is happening because the Magento extension for Magento 2 is available on both repositories: It is available on [Packagist](https://packagist.org/packages/mollie/magento2) and on the [Magento Marketplace](https://marketplace.magento.com/mollie-magento2.html).

Because of the lengthy review process of the Magento Marketplace, it can occur that the latest version is not yet present. In rare cases, hackers have registered the private namespaces on Packagist to get malicious code installed by the automatic process. This is called a [Dependency Confusion Attack](https://support.magento.com/hc/en-us/articles/4410675867917-Composer-plugin-against-Dependency-Confusion-attacks). Composer now warns you to investigate if this is the case.

# How to solve this?

There are a few ways to solve this problem.

## Exclude Mollie (recommended)

The easiest way is to exclude Mollie from the check:

```json
"repo.magento.com": {
    "url": "https://repo.magento.com/",
    "exclude": ["mollie/*"]
}
```

## Match the repo.magento.com version (not recommended)

Open your `composer.json` and find the `mollie/magento2` entry. Change the required version to match the lowest version from the error message.

## Temporarily remove the repo.magento.com repository (recommended)

Open your `composer.json`, and remove the `repo.magento.com` entry from the `repositories` attribute. Install the Mollie Magento 2 extension using this Composer:

```cli
composer require mollie/magento2
```

When that command is finished, you can restore the `repo.magento.com` entry.
