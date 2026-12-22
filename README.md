# Software Engineer Oasis

Source for [pmarquez.net](https://pmarquez.net), Pepe Marquez’s personal blog and project portfolio. Built with [Zola](https://www.getzola.org/), the site features articles on Elixir, Rust, IoT, and software performance.

## Local development

With Nix flakes enabled, run:

```sh
nix run .#zola -- serve  # Preview locally
nix run .#zola -- build  # Generate the site in public/
```

Posts and pages live in `content/`, layouts in `templates/`, and stylesheets and images in `static/`.

Pushes to `main` trigger a GitHub Pages deployment. Local builds and GitHub Actions use the same Zola version pinned by `flake.lock`.
