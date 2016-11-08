# Connecting the app to your CMS
The pattern used to integrate Simplechart with [Simplechart for WordPress](https://github.com/alleyinteractive/wordpress-simplechart) could be applied to any CMS.


## Creating charts
Here's how the WordPress integration works when creating a chart. 

- The plugin creates a new `Chart` custom post type.
- When a user creates a new `Chart`, they are taken to an `Edit Chart` screen, where they can add a title to aide with internal discoverability (the WordPress title is *not* used when rendering the chart as an embed).
- From the `Edit Chart` screen, a user can launch the Simplechart app within an iFrame modal.
- [Simplechart goodness happens here.]
- After the user has configured the Simplechart to their pleasing, clicking the `Save` button within the app will cause the app to use `window.postMessage` to pass the data back to the CMS as **stringified** JSON. By passing the JSON as a string, we reduce the number of times that the data has to be parsed, which can be problematic when done using different languages/tools. [See more about the data model here]().

There are three components to the data model, each of which should be stored discretely in string form (e.g. you should not manipulate the data prior to storage):

- Chart data
- Chart options
- Chart metadata

Simplechart for WordPress also saves the raw data in its own field.

## Inserting charts
The WordPress plugin uses [shortcodes](https://codex.wordpress.org/Shortcode_API) as the means for users to insert a Simplechart into a post. Simplechart shortcode take this form: `[simplechart id="4"]`, where the `id` attribute corresponds to the the WordPress GUID of the `Chart` post.

When the post is viewed, the plugin generates a widget from the shortcode, and generates a URL to the chart data, e.g. `http://simplechart.dev/simplechart/api/4/`.

The specifics of how chart data should be saved, searched, and inserted for CMS other than WordPress are considerations left to the implementor.

## Rendering charts
Here is some example output from the WordPress plugin:

```
<figure
	id='simplechart-widget-4'
	class='simplechart-widget'
	data-url='http://simplechart.dev/simplechart/api/4/'
	data-headers='[]'
>
	<p class='simplechart-title'></p>
	<p class='simplechart-caption'></p>
	<div
		class='simplechart-chart'
		style='height:400px;'
	></div>
	<p class='simplechart-credit'></p>
</figure>
<script>
		if ( ! document.getElementById( 'simplechart-widget-js' ) ) {
			var scriptEl = document.createElement( 'script' ),
			chartEl = document.getElementById( 'simplechart-widget-4' );
			scriptEl.id = 'simplechart-widget-js';
			scriptEl.src = "http:\/\/simplechart.dev\/wp-content\/plugins\/wordpress-simplechart\/js\/app\/widget.6ee3be7.js";
			chartEl.parentNode.appendChild( scriptEl );
		}
</script>
```

The markup of our "template" consists of:

- A containing element (in this case `figure`) with the following **required** additional markup:
 - `id` attribute used internally to identify widget data.
 - `class` attribute with value `simplechart-widget`, plus any of your own classes.
 - A child element with a `class` attribute containing `simplechart-chart`, where the chart itself will be rendered.

The containing element must also also include either a `data-url` attribute that refers to the URL of stringified JSON or a `data-var` attribute with no value, indicating that the data will be loaded through some other synchronous or asynchronous means. [Learn more about Simplechart's data model and advanced loading methods for embeds here]().

Additionally, as the example above shows, child elements of classes `simplechart-title`, `simplechart-caption`, and `simplechart-credit` may be included to receive those strings of metadata.

The JavaScript will check whether Simplechart has been loaded on the site, ensuring that the file is only loaded once per page.

To support Google AMP, the WordPress plugin generates markup as described above in an otherwise blank HTML document, which is then included with an [AMP iFrame element](https://www.ampproject.org/docs/guides/iframes) into the article. 