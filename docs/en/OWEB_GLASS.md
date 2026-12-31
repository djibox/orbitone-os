> [Manuals](_index.md) · Use · **Public alpha** · [Français](../OWEB_GLASS.md)

# Oweb Glass

![Oweb emblem](../assets/oweb_logo_o1.png)

In [Orbit Workspace](ORBIT_WORKSPACE.md), open a tab and test navigation, page titles, links, reading mode and the inspector on controlled pages. Record missing media and rendering errors separately from connectivity failures.

Use sample data only. Never enter production credentials or open a private document link during a browser test. Remove query strings and tokens from any shared diagnostics.

`web test` exercises local HTTP requests including the protected dashboard. To assess a live service, use a second authorized client on an isolated network and follow the [services guide](services-configuration-guide.md).

**Local site preview.** Only in the development build, [Nginx in Glass](GLASS_CONSOLE.md) provides a page at `about:nginx`. This view does not provide network access.
