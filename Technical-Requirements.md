# Technical Requirements

## Design
The site must follow responsive web design principles, utilizing at least four breakpoints to resize responsively for desktops (minimum 940px), tablets (min 768px), phablets/small tablets (412px), and smaller mobile device screens (320px). The design should be built mobile-first and must perform uniformly across both desktop and mobile versions of Chrome, Firefox, Safari, IE11, and MS Edge.

### Hosting
CAP’s web properties run on a multi-node cluster with the latest version of Amazon Linux, served by Nginx and PHP-FPM, cached with CloudFront and Redis. The site redesign should be entirely server agnostic and should not require Apache or any other particular server software. Because of this multi-node configuration, files cannot be stored or edited locally; any kind of state management, configuration settings, or storage must take place in the database. Images are pushed from the WordPress media library to S3 and removed from the server.
We host our code on [GitHub](https://github.com/amprog). Contractors will collaborate with us in those repositories and must be familiar with Git.

### Plugins
CAP will provide a comprehensive plugin library to support a wide array of functions:
- [Facebook Comments][1]
- [Advanced Custom Fields Pro][2]
- [Gravity Forms][3]
- [Related content sections][4]
- [Author taxon, bio pages, and post bylines][5]
- [Image captioning and credits][6]
- [Rich media content blocks for use in posts][7]
- [Shortcode handling][8]
- [Optimized image uploads][9]
- [Social media integrations for sharing images and text on Facebook and Twitter][10]
- [SEO optimization][11]
- [AWS CloudFront CDN and S3 integration][12]
- [Email through AWS SES][13]
- [Redis object caching][14]
- [Popups][15]
- [Splash Screens][16]
- [Podcasts][17]
- [Short URLs][18]

**Additional plugins must be approved by CAP developers. We also welcome pull requests!**

### Code Standards
CAP developers will review and sign-off on code to ensure it adheres to well-established standards for adaptability, portability, and resiliency. The site must be developed in keeping with standard [Codex guidelines for theme development][19], favoring [core WordPress functionality][20], including [navigation menus][21], [sidebars][22], and [widgets][23] rather than third-party plugins.
- No code may modify core WordPress files except through the use of [hooks and actions][24]; all code must integrate with the CAP plugin library with no namespace conflicts or JavaScript errors.
- Code must be documented [in-line][25]. Custom code must make use of the guidelines for [Site Design &amp; Layout][26] and language-specific best practices: [PHP][27]; [JS][28]; [HTML][29]; [CSS][30]. Stylesheets and scripts must be [enqueued][31] properly.
- [Template tags][32] should be used wherever possible and templates must fit in the [template hierarchy][33].
- Standard [post types][34] should be used with [post formats][35] for customization; **custom post types must be approved by CAP developers**.
- Post organization should adhere to [standard taxonomies][36] plus the Person taxonomy implemented by the CAP Bylines Plugin. Custom taxonomies should be preferred over custom fields in postmeta.
- Create stylesheets with Sass, optionally augmented with Bootstrap 4, Bourbon, and/or Neat, and compile them with Grunt. **We do not support any other preprocessors or frameworks.**
- Editor-style.css should be implemented, at minimum, to replicate front-end typographic styling.

[1]:https://developers.facebook.com/docs/plugins/comments
[2]:http://www.advancedcustomfields.com/pro/
[3]:http://www.gravityforms.com/
[4]:https://www.relatedpostsforwp.com/
[5]:https://github.com/amprog/cap-byline
[6]:https://github.com/amprog/cap-image-box
[7]:https://github.com/amprog/cap-content-blocks
[8]:https://wordpress.org/plugins/shortcode-ui/
[9]:https://wordpress.org/plugins/ewww-image-optimizer/
[10]:https://github.com/amprog/cap-social-highlighter
[11]:https://wordpress.org/plugins/wordpress-seo/
[12]:https://wordpress.org/plugins/amazon-s3-and-cloudfront/
[13]:https://wordpress.org/plugins/wp-ses/
[14]:https://github.com/tillkruss/Redis-Object-Cache
[15]:https://github.com/amprog/cap-toaster
[16]:https://github.com/amprog/cap-overlay
[17]:https://github.com/amprog/cap-podcaster
[18]:https://github.com/amprog/cap-short-urls
[19]:https://codex.wordpress.org/Theme_Development
[20]:https://developer.wordpress.org/themes/functionality/
[21]:https://developer.wordpress.org/themes/functionality/navigation-menus/
[22]:https://developer.wordpress.org/themes/functionality/sidebars/
[23]:https://developer.wordpress.org/themes/functionality/widgets/
[24]:https://developer.wordpress.org/plugins/hooks/
[25]:https://make.wordpress.org/core/handbook/best-practices/inline-documentation-standards/
[26]:https://codex.wordpress.org/Site_Design_and_Layout#Theme_Design
[27]:https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/
[28]:https://make.wordpress.org/core/handbook/best-practices/coding-standards/javascript/
[29]:https://make.wordpress.org/core/handbook/best-practices/coding-standards/html/
[30]:https://make.wordpress.org/core/handbook/best-practices/coding-standards/css/
[31]:https://developer.wordpress.org/themes/basics/including-css-javascript/
[32]:https://developer.wordpress.org/themes/basics/template-tags/
[33]:https://developer.wordpress.org/themes/basics/template-hierarchy/
[34]:https://developer.wordpress.org/themes/basics/post-types/
[35]:https://developer.wordpress.org/themes/functionality/post-formats/
[36]:https://developer.wordpress.org/themes/basics/categories-tags-custom-taxonomies/