## Advanced Usage

This applies to v1.3.0+.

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

Supported attributes:

- `language`
- `highlightedLines`
- `showLineNumbers`
- `wrapLines`

### Suppress all plugin styles

If you don't want any of the plugin's styles to be added to the frontend, since perhaps you want to use your own instead, you can do so with the `syntax_highlighting_code_block_styling` filter. For example, this PHP plugin code:

```php
add_filter( 'syntax_highlighting_code_block_styling', '__return_false' );
```

### Display code language

If you want to display the language that a given Code block is displaying, you have a couple options. Given a code block that is normally rendered as:

![JS code example](https://user-images.githubusercontent.com/134745/97349154-59e9ae80-184c-11eb-9159-a32f971fa218.png) 

This results in the following HTML markup being added to the page:

```html
<pre class="wp-block-code" aria-describedby="shcb-language-3" data-shcb-language-name="JavaScript" data-shcb-language-slug="javascript"><div><code class="hljs language-javascript shcb-code-table"><span class='shcb-loc'><span><span class="hljs-keyword">if</span> ( a &lt; b ) {
</span></span><mark class='shcb-loc'><span>   alert( <span class="hljs-string">'A is less than B!'</span> );
</span></mark><span class='shcb-loc'><span>}
</span></span></code></div><small class="shcb-language" id="shcb-language-3"><span class="shcb-language__label">Code language:</span> <span class="shcb-language__name">JavaScript</span> <span class="shcb-language__paren">(</span><span class="shcb-language__slug">javascript</span><span class="shcb-language__paren">)</span></small></pre>
```

Notice the `small.shcb-language` element at the end which is not shown. This is an accessibility description that includes the language name and slug. If the plugin's styles are removed then the element is displayed:

![Styles removed](https://user-images.githubusercontent.com/134745/97349078-3fafd080-184c-11eb-8e9d-3d240ab75401.png)

You can override the default styles that hide the overall label to instead just display the part you want in the location you want. So if you want to display the language alone as follows:

![Label added](https://user-images.githubusercontent.com/134745/97353352-2f4e2480-1851-11eb-9c04-60591d9165c4.png)

You can do so with the following CSS:

```css
.wp-block-code {
	position: relative;
}

.wp-block-code .shcb-language {
	clip: initial;
	width: auto;
	height: auto;
	margin: auto;
	clip-path: none;

	top: 6px;
	right: 6px;
	line-height: 1em;
	white-space: normal;
	font-family: sans-serif;
	font-size: 12px;
	font-weight: bold;
}

.wp-block-code .shcb-language__label,
.wp-block-code .shcb-language__paren,
.wp-block-code .shcb-language__slug {
	display: none;
}
```

Alternatively, you could write CSS that targets the `data-shcb-language-name="JavaScript"` or `data-shcb-language-slug="javascript"` attributes on the `pre` element, to use the attribute value in generated content. For example:

```css
pre.wp-block-code {
    position: relative;
}
pre.wp-block-code::after {
    content: attr(data-shcb-language-slug);
    font-weight: bold;
    top: 0px;
    right: 5px;
}
```

## Syntax Highlighting in Comments

By default the plugin does not add syntax highlighting to code in comments (i.e. replies to a post/page). If you'd like to make that possible, you can activate the [Syntax-highlighting Code Comments](https://gist.github.com/westonruter/d35a909df087d90e0100d111eed77faa) extension plugin. This plugin automatically wraps `<code>...</code>` inside of `<pre>` when it appears on a separate line, and then it adds the markup for syntax highlighting. For more, see [syntax-highlighting-code-block#24](https://github.com/westonruter/syntax-highlighting-code-block/issues/24).