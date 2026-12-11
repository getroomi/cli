# roomi

The command line for [Roomi](https://getroomi.com): deploy a working
demo, rehearsed on your machine first, into a proposal room, and send each viewer
their own link.

```sh
npm install -g @getroomi/cli
roomi login          # in the browser; the token goes in the macOS Keychain (elsewhere, a file only you can read)
roomi init           # reads the repository and writes pitch.json
roomi deploy         # a rehearsal: builds, scans, runs, and says what would go live
roomi deploy --commit
roomi link "Tom"     # a link for one viewer, printed for you to send
roomi link copy Tom  # the same link again, if Tom loses it
roomi logs -f        # what the live build's server is printing, redacted
roomi rollback       # which build would go live; --commit makes it so
```

`roomi login` opens your browser to sign in, with GitHub or Google. There is no
separate sign-up, and every workspace starts on Free. In CI, set `ROOMI_TOKEN` to an
API token made in the app's Settings instead.

Or run it without installing: `npx @getroomi/cli deploy`. The package also installs
`pitch`, the command's name before Roomi, which does the same.

Node 24 or later. A container build needs Docker running; its rehearsal builds
the platform's runner locally (the `node` base image is pulled from Docker Hub
the first time). `gitleaks` scans every deploy for secrets
(`brew install gitleaks`).

`roomi workspaces` lists the workspaces you are in, and
`roomi workspace use <name or id>` moves roomi to another.

`roomi --help` lists every command. `roomi whoami` says which platform roomi is
talking to: https://api.getroomi.com unless `roomi config set api <url>` or
`PP_API` says otherwise. Every command, with examples: https://getroomi.com/docs/cli

## This repository

This is where `@getroomi/cli` is published from, not where it is written. It holds what npm ships beside the program: this README (on npm, without this section) and the licence. The program itself is one file, `roomi.js`, built from Roomi's own repository, which is private. This README describes version 0.3.1, the one on npm.

To read exactly what you install, ask npm for it:

```sh
npm pack @getroomi/cli
```

That downloads the same file `npm install` does, without installing it. `roomi.js` is plain JavaScript, not minified and with no source maps, and it installs nothing else: it has no dependencies.

Found a bug, or something the [docs](https://getroomi.com/docs/cli) don't answer? [Open an issue](https://github.com/getroomi/cli/issues). Never paste a token or the contents of a `.env` file into one: an issue is public.

The CLI is under the MIT licence: see [LICENSE](LICENSE). The Roomi name and mark are not licensed with it. Using Roomi itself is under its [terms](https://getroomi.com/terms).

## Changelog

### 0.3.1

0.3.0's release under a new number: npm held 0.3.0 as staged and never served it.

- `roomi deploy --room <slug>` shows the deployment in other rooms too, with no second deploy, and `roomi place` puts
  a deployment, file, page or link in a room. Each rehearses until `--commit`, and says so and stops where the
  platform has not turned this on for you yet.
- `roomi slides` makes a room's PDF into slides the room shows.
- `roomi share` makes a build live and tells a project's people what changed, and `roomi deploy --changes <file>`
  carries the release notes. `--build` and `roomi rollback --build` take `v14` as well as an id.
- `roomi link --company` and `--role` say who a link is for, and the reply says which proposal it joined.
- `roomi deploy --purpose sales|product` says what a new room is for.
- `roomi whoami` tells a viewer account that it has no workspace, rather than failing.
- `roomi workspaces` lists the workspaces you are in, `roomi workspace use <name or id>` moves roomi to another, and
  `roomi login --workspace` signs in to the one you name.
- `roomi video <file>` puts a video in the room (an MP4 or a MOV in H.264), and you see who watched and how far. It
  rehearses until `--commit`.
- `roomi video`, `roomi slides` and `roomi share` say so plainly where the platform has not turned them on for you yet.

### 0.2.0

- `roomi init` knows the type of room: standard or immersive.
