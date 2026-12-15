# Hawk² Documentation

Source for the [Hawk² documentation site](https://hawk-2.github.io/docs/). The site introduces LMSpec, Corvus, Merlin, Kestrel, Talon, Calamus, and Alula and links to their project repositories.

## Build locally

Use Node.js 22 or newer.

```sh
npm ci
npm run build
```

Open `build/site/index.html` to preview. Pages and navigation live under `content/modules/ROOT`. The Antora playbook is at `antora-playbook.yml`, and the UI templates and stylesheet are under `ui`.

Pull requests run the docs build. Updates to `main` publish the generated site through GitHub Actions. The repository's GitHub Pages source is set to GitHub Actions.
