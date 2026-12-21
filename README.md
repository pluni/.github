# pluni/.github

This repository holds the public organisation profile of [Pluni](https://github.com/pluni). The
profile page itself is [profile/README.md](profile/README.md). All other repositories of the
organisation are private, so the profile links only to [pluni.net](https://pluni.net).

## Layout

```text
profile/README.md       The profile GitHub shows on the organisation page
external/brand/         Unmodified files from a release of pluni/brand, fetched by vendir: the
                        horizontal logo for light and dark backgrounds
vendir.yml              Which files from which release (approved files only, no manifest)
vendir.lock.yml         The exact commit of the release
renovate.json           Renovate raises the release tag
scripts/check           The gate: every file the profile links in this repository exists
flake.nix               Tools: gh and vendir
```

## Editing the profile

Edit `profile/README.md` directly. It is GitHub Markdown; the logo switches between light and dark
backgrounds with a `<picture>` element. The image URLs point at this repository on purpose: GitHub
shows only files from this repository in the profile. Keep the text factual, in English, without
emojis, and link only to public places.

## Updating the brand files

The logos come from a release of the private repository `pluni/brand`. vendir fetches only the
approved files into `external/brand/` (handbook CODE-8): the two logos, no manifest and nothing
else, because this repository is public. Renovate opens a pull request for new releases. By hand,
with the tools from the flake (`nix develop` or direnv) and read access to `pluni/brand`
(for example via `gh auth setup-git`):

```sh
# change the tag in vendir.yml, then:
vendir sync      # refreshes the files and vendir.lock.yml
scripts/check    # does every file the profile links exist?
```

Add a further file to `includePaths` only after explicit approval. Never edit the logo files by
hand: in their names (brand 2.0.0), `on-light` and `on-dark` name the background the logo sits
on, so `-color-on-light` is for light backgrounds.

Brand rights remain with Pluni; this repository grants no open licence for the logos.
