# EVE Wormhole Mapper Documentation

User documentation for [EVE Wormhole Mapper](https://github.com/pfh59/eve-whmapper) (WHMapper), a real-time wormhole
mapping tool for EVE Online pilots and corporations.

- **Documentation:** https://pfh59.github.io/eve-whmapper-docs/
- **Application source code, issues and releases:** [pfh59/eve-whmapper](https://github.com/pfh59/eve-whmapper)
- **Community:** [EVE Online forums thread](https://forums.eveonline.com/t/whmapper/421061)

This repository holds only the documentation site. Report problems with the application itself in the
[eve-whmapper issue tracker](https://github.com/pfh59/eve-whmapper/issues). Open issues and pull requests here only
for the documentation.

## Working on the documentation

The site is built with [Docusaurus](https://docusaurus.io/) 3.10. It needs Node.js 20 or later. CI uses the version in
`.nvmrc`.

```bash
npm ci
npm start        # live preview at http://localhost:3000/eve-whmapper-docs/
npm run build    # production build in build/
npm run serve    # serve the production build locally
```

The build fails on broken links or anchors, so run `npm run build` before opening a pull request.

## Layout

| Path                  | Content                                                     |
| --------------------- | ----------------------------------------------------------- |
| `docs/home.md`        | Landing page                                                |
| `docs/GettingStarted` | Installation (Docker, self-hosted) and first start          |
| `docs/Module`         | One page per feature: map, signatures, routes, statistics…  |
| `docs/Notes`          | Release notes                                               |
| `docs/assets/img`     | Screenshots used by the pages                               |
| `sidebars.js`         | Sidebar structure                                           |
| `src/`, `static/`     | Theme CSS, custom pages, logo and favicon                   |

Every page has an "Edit this page" link that opens the source file on GitHub.

## Deployment

The `Documentation` workflow ([.github/workflows/deploy.yml](.github/workflows/deploy.yml)) builds the site on every
pull request. On every push to `main`, it also deploys the site to GitHub Pages with `actions/deploy-pages`. There is no
`gh-pages` branch and no deploy key, and `npm run deploy` is not used. It can also be run manually from the Actions tab.

## Contributing

Fixes and improvements are welcome. Open a pull request against `main`. The CI build must pass and one approval is
required before merging.

## License

[MIT](LICENSE)
