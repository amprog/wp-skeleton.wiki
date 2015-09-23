## Design
The site must follow responsive web design principles, utilizing at least four breakpoints to resize responsively for desktops (min 940px), tablets (min 768px), phablets/small tablets (min 412px), and smaller mobile device screens (min 320px). The design should be built mobile-first and must perform uniformly across both desktop and mobile versions of Chrome, Firefox, Safari, IE11, and MS Edge.

### Hosting
CAP’s web properties run on a multi-node cluster with the latest version of Amazon Linux, served by Nginx and PHP-FPM, cached with CloudFront and Redis. Code should be entirely server agnostic and should not require Apache or any other particular server software. Because of this multi-node configuration, files cannot be stored or edited locally; any kind of state management, configuration settings, or storage must take place in the database. Images are pushed from the WordPress media library to S3 and removed from the server.
We host our code on [GitHub][0]. Contractors will collaborate with us in those repositories and must be familiar with Git.

### Plugins
CAP will provide a comprehensive plugin library to support a wide array of functions:
- [Facebook Comments][1]
- [Advanced Custom Fields Pro][2]
- [Gravity Forms][3]
- [Related content sections][4]
- [Author taxon, bio pages, and post bylines][5]
- [Image captioning and credits][6]
- [Footnotes][7]
- [Rich media content blocks for use in posts][8]
- [Shortcode handling][9]
- [Optimized image uploads][10]
- [Social media integrations for sharing images and text on Facebook and Twitter][11]
- [SEO optimization][12]
- [AWS CloudFront CDN and S3 integration][13]
- [Email through AWS SES][14]
- [Redis object caching][15]
- [Popups][16]
- [Splash Screens][17]
- [Podcasts][18]
- [Short URLs][19]

**Additional plugins must be approved by CAP developers. We also welcome pull requests!**

### Code Standards
CAP developers will review and sign-off on code to ensure it adheres to well-established standards for adaptability, portability, and resiliency. The site must be developed in keeping with standard [Codex guidelines for theme development][20], favoring [core WordPress functionality][21], including [navigation menus][22], [sidebars][23], and [widgets][24] rather than third-party plugins.
- No code may modify core WordPress files except through the use of [hooks and actions][25]; all code must integrate with the CAP plugin library with no namespace conflicts or JavaScript errors.
- Code must be documented [in-line][26]. Custom code must make use of the guidelines for [Site Design &amp; Layout][27] and language-specific best practices: [PHP][28]; [JS][29]; [HTML][30]; [CSS][31]. Stylesheets and scripts must be [enqueued][32] properly.
- [Template tags][33] should be used wherever possible and templates must fit in the [template hierarchy][34].
- Standard [post types][35] should be used with [post formats][36] for customization; **custom post types must be approved by CAP developers**.
- Post organization should adhere to [standard taxonomies][37] plus the Person taxonomy implemented by the CAP Bylines Plugin. Custom taxonomies should be preferred over custom fields in postmeta.
- Create stylesheets with [Sass][38], optionally augmented with [Bootstrap 4][39], [Bourbon][40], and/or [Neat][41], and compile them with [Grunt][42] or [Gulp][43]. **We do not support any other preprocessors or frameworks.**
- [Editor-style.css][44] should be implemented, at minimum, to replicate front-end typographic styling.

[0]:https://github.com/amprog
[1]:https://developers.facebook.com/docs/plugins/comments
[2]:http://www.advancedcustomfields.com/pro/
[3]:http://www.gravityforms.com/
[4]:https://www.relatedpostsforwp.com/
[5]:https://github.com/amprog/cap-byline
[6]:https://github.com/amprog/cap-image-box
[7]:https://wordpress.org/plugins/fd-footnotes/
[8]:https://github.com/amprog/cap-content-blocks
[9]:https://wordpress.org/plugins/shortcode-ui/
[10]:https://wordpress.org/plugins/ewww-image-optimizer/
[11]:https://github.com/amprog/cap-social-highlighter
[12]:https://wordpress.org/plugins/wordpress-seo/
[13]:https://wordpress.org/plugins/amazon-s3-and-cloudfront/
[14]:https://wordpress.org/plugins/wp-ses/
[15]:https://github.com/tillkruss/Redis-Object-Cache
[16]:https://github.com/amprog/cap-toaster
[17]:https://github.com/amprog/cap-overlay
[18]:https://github.com/amprog/cap-podcaster
[19]:https://github.com/amprog/cap-short-urls
[20]:https://codex.wordpress.org/Theme_Development
[21]:https://developer.wordpress.org/themes/functionality/
[22]:https://developer.wordpress.org/themes/functionality/navigation-menus/
[23]:https://developer.wordpress.org/themes/functionality/sidebars/
[24]:https://developer.wordpress.org/themes/functionality/widgets/
[25]:https://developer.wordpress.org/plugins/hooks/
[26]:https://make.wordpress.org/core/handbook/best-practices/inline-documentation-standards/
[27]:https://codex.wordpress.org/Site_Design_and_Layout#Theme_Design
[28]:https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/
[29]:https://make.wordpress.org/core/handbook/best-practices/coding-standards/javascript/
[30]:https://make.wordpress.org/core/handbook/best-practices/coding-standards/html/
[31]:https://make.wordpress.org/core/handbook/best-practices/coding-standards/css/
[32]:https://developer.wordpress.org/themes/basics/including-css-javascript/
[33]:https://developer.wordpress.org/themes/basics/template-tags/
[34]:https://developer.wordpress.org/themes/basics/template-hierarchy/
[35]:https://developer.wordpress.org/themes/basics/post-types/
[36]:https://developer.wordpress.org/themes/functionality/post-formats/
[37]:https://developer.wordpress.org/themes/basics/categories-tags-custom-taxonomies/
[38]:http://sass-lang.com/
[39]:http://v4-alpha.getbootstrap.com/
[40]:http://bourbon.io/
[41]:http://neat.bourbon.io/
[42]:http://gruntjs.com/
[43]:http://gulpjs.com/
[44]:https://codex.wordpress.org/Editor_Style