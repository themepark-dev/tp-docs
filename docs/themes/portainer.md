{% set github_link = "https://github.com/portainer/portainer" %}
{% set deprecated = True %}

{% include-markdown "../themes/title.md" %}

!!! warning "No longer maintained"
    theme.park no longer generates files such as `/css/base/portainer/nord.css`.
    Existing installations that use these URLs can lose their styling.

If you use a reverse proxy, remove the theme.park stylesheet link from its Portainer configuration.

{% include-markdown "../themes/screenshots.md" %}
