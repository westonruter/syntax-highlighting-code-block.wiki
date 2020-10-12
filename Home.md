## Advanced Usage

This applies to v1.2.0+.

### Specifying the styles

Any one of [89 styles](https://highlightjs.org/static/demo/) may be enqueued that highlight.php/highlight.js provide. To change the `default` style, you may do so by picking a theme via Customizer in the Colors section. To override the `default` style programmatically, use the `syntax_highlighting_code_block_style` to supply the one of the [style names](https://github.com/scrivo/highlight.php/tree/master/styles), for example `github`:

```php
add_filter(
	'syntax_highlighting_code_block_style',
	function() {
		return 'github';
	}
);
```

When a filter is provided, the theme selector in Customizer is automatically disabled.

### Limiting auto-detection languages

You can now restrict which languages are used for auto-detection using the following filter:

```php
add_filter(
	'syntax_highlighting_code_block_auto_detect_languages',
	function() {
		return [ 'ruby', 'python', 'perl' ];
	}
);
```

This can ensure the right language is used when the source is ambiguous. 

### Change block defaults 

The default block attributes are defined in PHP and can be manipulated with a normal WordPress plugin. For example, if you want all blocks to have wrapped lines and have PHP selected by default, you can do so with this PHP plugin code:

```php
add_action(
	'init',
	function() {
		$block_type = WP_Block_Type_Registry::get_instance()->get_registered( 'core/code' );
		$block_type->attributes['language']['default'] = 'php';
		$block_type->attributes['wrapLines']['default'] = true;
	},
	101 // After \Syntax_Highlighting_Code_Block\init() runs.
);
```

This will affect not only new Code blocks you create but also previous Code blocks which may have been added before activating the Syntax-Highlighting Code Block.