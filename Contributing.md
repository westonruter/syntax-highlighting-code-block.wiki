## Getting Started

1. Install [`composer`](https://getcomposer.org/doc/00-intro.md).
2. Install [`node`](https://nodejs.org/). If you do so via [`nvm`](https://github.com/nvm-sh/nvm), you'll get the [expected version](../blob/develop/.nvmrc) installed when you do `nvm install`.
3. Install the dependencies: `npm install && composer install`
4. Build the plugin: `npm run build`

## Development Environment

If you aren't using your own development environment, you can use the built-in [wp-env](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/) development environment: 

```bash
npm run wp-env start
```

To ensure that your IDE has the WordPress core files for indexing, you can also create `wp-core` and `wp-tests-phpunit` symlinks:

```bash
npm run symlink-wp-env-install-paths
```
