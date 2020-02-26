Create a .env file using the .env.[environment] naming format such that [environment] matches the string value set for your NODE_ENV variable set from your command shell. For example if you've added the line export NODE_ENV=development to your shell .bashrc to initialize your bash shell, then create the file .env.development.

Create a .env file for each environment you are building against placed in the root of the project, with following format:

```
SITE_TITLE=LiveResin
SITE_DESCRIPTION=The true essence of cannabis.
SITE_URL=http://localhost:8000
BG_COLOR=#000
THEME_COLOR=#FFF
INSTAGRAM_USER=liveresinproject
FACEBOOK_URL=#
TWITTER_USER=#
FORMSPREE_URL=https://formspree.io/xoqwjbro
MAILCHIMP_ACTION=https://liveresinproject.us20.list-manage.com/subscribe/post?u=a9b2379f2c417bfd3ff38efd9&amp;id=6faa4727e8

```