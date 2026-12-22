---
layout: post
title: "Package Versions at a Glance and Filtering by Multiple Labels"
category: development
---

We have been working on a few more improvements around package version tracking and labels to make it easier to see which version of a package
you are looking at and to find the packages you care about.

These updates are part of the `Labels` and `Foster Collaboration` beta program. You can find more information about the beta program [here](/2018/10/04/the-beta-program/).

{% include partials/_series-of-posts-about-foster-collaboration.md %}

### Package Versions on Inherited Packages

When a project links to another project, it inherits that project's packages. These are listed in the **Inherited Packages** tab.
Until now, this tab did not show the version of those packages, so to find out which version you were inheriting you had to go
to the original project.

Now the **Inherited Packages** tab shows the local version of each package, just like the regular packages list does.
You can see at a glance which versions your project is built on, without leaving the page.

<figure>
  <img src="/images/posts/sprint_230/inherited_packages.png" alt="Inherited Packages">
  <figcaption>List of interited packages</figcaption>
</figure>

### Pre-release Upstream Versions

OBS can compare the version of your packages with the latest version released upstream, using [Release Monitoring](https://release-monitoring.org/).
So far, OBS only took **stable** upstream releases into account. Some projects, however, follow pre-releases on purpose, for example to test
upcoming releases early. For them, comparing against the latest stable version was not useful.

Project maintainers can now enable the **Anitya Prerelease** option in the project settings. When it is enabled, OBS fetches the latest
pre-release version from upstream instead of the latest stable one, so the comparison matches the way your project actually works.

<figure>
  <img src="/images/posts/sprint_230/anitya-pre-release.png" alt="Pre-release upstream version">
  <figcaption>Pre-release setting</figcaption>
</figure>

### Devel Package Version

Many packages are developed in a different project, called *devel project*, before the changes are submitted to the main project.
It is helpful to know when the devel package has a different version than the package you are looking at, for example to spot that a
newer version is waiting to be submitted.

The packages list now shows the version of the devel package next to the current version. To keep the list clean, the devel package version
only appears when it is different from the current one.

<figure>
  <img src="/images/posts/sprint_230/devel-package.png" alt="Devel package version">
  <figcaption>Devel package version</figcaption>
</figure>

### Filter by More Than One Label

Until now, you could filter the packages list of a project by one label only. This was limiting if, for example, you wanted to see all
packages labeled both `needs-update` and `security`.

You can now select several labels at once when filtering packages.

<figure>
  <img src="/images/posts/sprint_230/filter-packages.png" alt="Filter by more than one label">
  <figcaption>Filter packages</figcaption>
</figure>

### Labels in the API

If you work with the API, labels are now included when you ask for the package versions of a project:

```
osc api "/source/<project_name>?view=versions"
osc api "/source/<project_name>/<package_name>?view=versions"

Example:
osc -A dosc api /source/home:Admin/aut\?view=versions

<package project="home:Admin" name="aut">
  <version type="local">4.0</version>
  <version type="upstream">5.0</version>
  <labels>
    <label name="Et" color="#d06ecc"/>
  </labels>
</package>
```

This means scripts and tools can get versions and labels together with a single call, without having to query the labels separately.

{% include partials/_how-to-give-us-feedback.md %}
