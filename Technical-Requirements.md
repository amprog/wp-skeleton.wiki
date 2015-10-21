## Design
The site must follow responsive web design principles, utilizing at least four breakpoints to resize responsively for desktops (min 940px), tablets (min 768px), phablets/small tablets (min 412px), and smaller mobile device screens (min 320px). The design should be built mobile-first and must perform uniformly across both desktop and mobile versions of Chrome, Firefox, Safari, IE11, and MS Edge.

### Hosting
CAP’s web properties run on a multi-node cluster with the latest version of Amazon Linux, served by Nginx and PHP-FPM, cached with CloudFront and Redis. Code should be entirely server agnostic and should not require Apache or any other particular server software. Because of this multi-node configuration, files cannot be stored or edited locally; any kind of state management, configuration settings, or storage must take place in the database. Images are pushed from the WordPress media library to S3 and removed from the server.
We host our code on [GitHub][amprog]. Contractors will collaborate with us in those repositories and must be familiar with Git.

### Plugins
CAP will provide a comprehensive plugin library to support a wide array of functions:
- [Facebook Comments][comments]
- [Advanced Custom Fields Pro][acf]
- [Gravity Forms][gravity]
- [Related content sections][related]
- [Author taxon, bio pages, and post bylines][bylines]
- [Image captioning and credits][imagebox]
- [Footnotes][footnotes]
- [Rich media content blocks for use in posts][contentblocks]
- [Shortcode handling][shortcodes]
- [Optimized image uploads][ewww]
- [Social media integrations for sharing images and text on Facebook and Twitter][highlighter]
- [SEO optimization][seo]
- [AWS CloudFront CDN and S3 integration][aws]
- [Email through AWS SES][email]
- [Redis object caching][redis]
- [Popups][toaster]
- [Splash Screens][overlay]
- [Podcasts][podcasts]
- [Short URLs][shorturls]

You can make life easy by starting from our [wp-skeleton repo][skeleton].

**Additional plugins must be approved by CAP developers. We also welcome pull requests!**

### Code Standards
CAP developers will review and sign-off on code to ensure it adheres to well-established standards for adaptability, portability, and resiliency. The site must be developed in keeping with standard [Codex guidelines for theme development][theme], favoring [core WordPress functionality][core], including [navigation menus][nav], [sidebars][sidebars], and [widgets][widgets] rather than third-party plugins.
- No code may modify core WordPress files except through the use of [hooks and actions][hooks]; all code must integrate with the CAP plugin library with no namespace conflicts or JavaScript errors.
- Non-core functions should be enclosed in an if-exists which degrades gracefully.
- Code must be documented [in-line][documentation]. Custom code must make use of the guidelines for [Site Design &amp; Layout][design] and language-specific best practices: [PHP][php]; [JS][js]; [HTML][html]; [CSS][css]. Stylesheets and scripts must be [enqueued][enqueue] properly.
- [Template tags][temptags] should be used wherever possible and templates must fit in the [template hierarchy][hierarchy].
- Standard [post types][types] should be used with [post formats][formats] for customization; **custom post types must be approved by CAP developers**.
- Post organization should adhere to [standard taxonomies][taxonomies] plus the Person taxonomy implemented by the CAP Bylines Plugin. Custom taxonomies should be preferred over custom fields in postmeta.
- Create stylesheets with [Sass][sass], optionally augmented with [Bootstrap 4][bootstrap], [Bourbon][bourbon], and/or [Neat][neat], and compile them with [Grunt][grunt] or [Gulp][gulp]. **We do not support any other preprocessors or frameworks.**
- [Editor-style.css][editor] should be implemented, at minimum, to replicate front-end typographic styling.

[amprog]:https://github.com/amprog
[comments]:https://developers.facebook.com/docs/plugins/comments
[acf]:http://www.advancedcustomfields.com/pro/
[gravity]:http://www.gravityforms.com/
[related]:https://www.relatedpostsforwp.com/
[bylines]:https://github.com/amprog/cap-byline
[imagebox]:https://github.com/amprog/cap-image-box
[footnotes]:https://wordpress.org/plugins/fd-footnotes/
[contentblocks]:https://github.com/amprog/cap-content-blocks
[shortcodes]:https://wordpress.org/plugins/shortcode-ui/
[ewww]:https://wordpress.org/plugins/ewww-image-optimizer/
[highlighter]:https://github.com/amprog/cap-social-highlighter
[seo]:https://wordpress.org/plugins/wordpress-seo/
[aws]:https://wordpress.org/plugins/amazon-s3-and-cloudfront/
[email]:https://wordpress.org/plugins/wp-ses/
[redis]:https://github.com/tillkruss/Redis-Object-Cache
[toaster]:https://github.com/amprog/cap-toaster
[overlay]:https://github.com/amprog/cap-overlay
[podcasts]:https://github.com/amprog/cap-podcaster
[shorturls]:https://github.com/amprog/cap-short-urls
[skeleton]:https://github.com/amprog/wp-skeleton
[theme]:https://codex.wordpress.org/Theme_Development
[core]:https://developer.wordpress.org/themes/functionality/
[nav]:https://developer.wordpress.org/themes/functionality/navigation-menus/
[sidebars]:https://developer.wordpress.org/themes/functionality/sidebars/
[widgets]:https://developer.wordpress.org/themes/functionality/widgets/
[hooks]:https://developer.wordpress.org/plugins/hooks/
[documentation]:https://make.wordpress.org/core/handbook/best-practices/inline-documentation-standards/
[design]:https://codex.wordpress.org/Site_Design_and_Layout#Theme_Design
[php]:https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/
[js]:https://make.wordpress.org/core/handbook/best-practices/coding-standards/javascript/
[html]:https://make.wordpress.org/core/handbook/best-practices/coding-standards/html/
[css]:https://make.wordpress.org/core/handbook/best-practices/coding-standards/css/
[enqueue]:https://developer.wordpress.org/themes/basics/including-css-javascript/
[temptags]:https://developer.wordpress.org/themes/basics/template-tags/
[hierarchy]:https://developer.wordpress.org/themes/basics/template-hierarchy/
[types]:https://developer.wordpress.org/themes/basics/post-types/
[formats]:https://developer.wordpress.org/themes/functionality/post-formats/
[taxonomies]:https://developer.wordpress.org/themes/basics/categories-tags-custom-taxonomies/
[sass]:http://sass-lang.com/
[bootstrap]:http://v4-alpha.getbootstrap.com/
[bourbon]:http://bourbon.io/
[neat]:http://neat.bourbon.io/
[grunt]:http://gruntjs.com/
[gulp]:http://gulpjs.com/
[editor]:https://codex.wordpress.org/Editor_Style