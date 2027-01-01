{% set github_link = "https://github.com/go-gitea/gitea" %}
{% set deprecated = True %}

{% include-markdown "../themes/title.md" %}

!!! warning "No longer maintained"
    theme.park no longer generates files such as `/css/base/gitea/nord.css`.
    Existing installations that use these URLs can lose their styling.

If your Gitea theme imports theme.park CSS, switch to a built-in theme in your account settings.
Remove the theme.park `@import` from your custom CSS.

If you use a reverse proxy, remove the theme.park stylesheet link from its Gitea configuration.

{% include-markdown "../themes/screenshots.md" %}
