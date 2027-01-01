About pygfxdawn-feedstock
=========================

Feedstock license: [BSD-3-Clause](https://github.com/ramona-oss/pygfxdawn-feedstock/blob/main/LICENSE.txt)

Home: https://github.com/ramonaoptics/pygfxdawn

Package license: BSD-2-Clause

Summary: Powerful and versatile visualization for Python. A fork of pygfx on Dawn.

Development: https://github.com/ramonaoptics/pygfxdawn

A render engine for Python. This fork of pygfx uses wgpudawn instead of
wgpu-py. Its import name is pygfxdawn, so it can be installed next to pygfx.

Current build status
====================


<table><tr>
    <td>All platforms:</td>
    <td>
      <a href="https://github.com/ramona-oss/pygfxdawn-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/ramona-oss/pygfxdawn-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-pygfxdawn-green.svg)](https://anaconda.org/ramonaoptics/pygfxdawn) | [![Conda Downloads](https://img.shields.io/conda/dn/ramonaoptics/pygfxdawn.svg)](https://anaconda.org/ramonaoptics/pygfxdawn) | [![Conda Version](https://img.shields.io/conda/vn/ramonaoptics/pygfxdawn.svg)](https://anaconda.org/ramonaoptics/pygfxdawn) | [![Conda Platforms](https://img.shields.io/conda/pn/ramonaoptics/pygfxdawn.svg)](https://anaconda.org/ramonaoptics/pygfxdawn) |

Installing pygfxdawn
====================

Installing `pygfxdawn` from the `ramonaoptics` channel can be achieved by adding `ramonaoptics` to your channels with:

```
conda config --add channels ramonaoptics
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install pygfxdawn
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install pygfxdawn
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add pygfxdawn
# for installing globally
pixi global install pygfxdawn
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `pygfxdawn` available on your platform:

<details>
<summary>With conda</summary>

```
conda search pygfxdawn --channel ramonaoptics
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search pygfxdawn --channel ramonaoptics
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search pygfxdawn --channel ramonaoptics
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search pygfxdawn --channel ramonaoptics

# List packages depending on `pygfxdawn`:
mamba repoquery whoneeds pygfxdawn --channel ramonaoptics

# List dependencies of `pygfxdawn`:
mamba repoquery depends pygfxdawn --channel ramonaoptics
```

</details>




Updating pygfxdawn-feedstock
============================

If you would like to improve the pygfxdawn recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`ramonaoptics` channel, whereupon the built conda packages will be available for
everybody to install and use from the `ramonaoptics` channel.
Note that all branches in the ramona-oss/pygfxdawn-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@hmaarrfk](https://github.com/hmaarrfk/)

