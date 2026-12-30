# Joomla ResponsiveMedia

**Retired.** I no longer maintain or distribute this plugin. This repository preserves the code for historical reference.

[Read the original examples and project history](https://geoffrey.run/software/joomla-responsive-media/)

## What it did

I released ResponsiveMedia in 2013 for Joomla 2.5 and 3. The editor could strip an iframe from an article when it was saved. Authors could instead type a short token. The plugin turned it into a responsive embed when Joomla rendered the article.

The [plugin manifest](plugins/content/responsivemedia/responsivemedia.xml) identifies this source as **1.0.0**. It implements the following three token types. Replace `ItemID` with the ID of the video or post.

| Service | Token |
| --- | --- |
| YouTube | `{embed:youtube:ItemID}` |
| Vimeo | `{embed:vimeo:ItemID}` |
| Instagram | `{embed:instagram:ItemID}` |

## Version history

The website also documented later releases, including version 1.5.0 with PHP 7 support, additional providers and a Plus+ edition. The code here does not include those distributions. Compatibility with current versions of Joomla, PHP and the media services has not been verified.

## CSS and HTML credits

The CSS and HTML are based on research and work by Theirry Koblentz, Anders Andersen and Niklaus Gerber. Their work was kindly documented by Jeff Hobbs at http://embedresponsively.com.
