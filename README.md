<p align="center">
  <img src="docs/readme/banner.svg" width="100%" alt="The words Desk Neighbours above a terminal prompt. Four neighbours pop up behind the letters, with a tennis racket, a camera, a skip sign and a mirror, and bounce a tennis ball from one to the next and back.">
</p>

<h3 align="center">Four small colleagues for Claude Code.</h3>

<p align="center">
  They sit around your prompt, do one job each,<br>
  and only pipe up when there's something worth saying.
</p>

<p align="center">
  <a href="#install"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="#meet-the-neighbours">Meet the neighbours</a> &nbsp;·&nbsp;
  <a href="#what-runs-in-the-background">What runs in the background</a> &nbsp;·&nbsp;
  <a href="#where-it-stands">Where it stands</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <a href="https://github.com/LorcanChinnock/claude-desk-neighbours/actions/workflows/validate.yml"><img src="https://github.com/LorcanChinnock/claude-desk-neighbours/actions/workflows/validate.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/Claude%20Code-2.1.289-d97757" alt="Built for Claude Code 2.1.289">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

## Meet the neighbours

Claude Code does the actual work well. It's the stuff around the work that slips, and that's what these four are for.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/your-serve.svg" width="100%" alt="A neighbour in a headband with a tennis racket"><br><b>Your Serve</b><br><i>For the question at the bottom of a long answer.</i><br>Press it and Claude asks each open question in its own picker, one at a time. <a href="#your-serve">More</a></td>
<td width="50%" valign="top"><img src="docs/readme/show-and-tell.svg" width="100%" alt="A neighbour with a camera round their neck, and a photo pinned beside them"><br><b>Show &amp; Tell</b><br><i>For the screenshot that is only [Image #1].</i><br>Shows a thumbnail as soon as you paste, and keeps a gallery of the session. <a href="#show--tell">More</a></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/readme/whats-next.svg" width="100%" alt="A neighbour holding up a skip sign"><br><b>What’s Next</b><br><i>For the session that got too long.</i><br>Writes a briefing for the next task and starts it in a fresh context. <a href="#whats-next">More</a></td>
<td width="50%" valign="top"><img src="docs/readme/reflect.svg" width="100%" alt="A neighbour in glasses holding up a mirror"><br><b>Reflect</b><br><i>For everything Claude learned today.</i><br>Looks back over the session and writes down what is worth keeping. <a href="#reflect">More</a></td>
</tr>
</table>

## Install

Add the marketplace in Claude Code:

```
/plugin marketplace add LorcanChinnock/claude-desk-neighbours
```

Then install whichever ones you want. Each works on its own, and they get along if you have more than one:

```
/plugin install your-serve@claude-desk-neighbours
/plugin install show-and-tell@claude-desk-neighbours
/plugin install whats-next@claude-desk-neighbours
/plugin install reflect@claude-desk-neighbours
```

## What each one does

### Your Serve

- Click `🎾 your serve` in the status row, or run `/your-serve`, and Claude asks each open question in its own question picker, one at a time, with the options it would suggest.
- If nothing is waiting on you, Claude says so in one line.
- Press it whenever you like. If Claude is still working, the request waits until the turn is over.

[Everything Your Serve does →](plugins/your-serve)

### Show & Tell

<p align="center">
  <img src="docs/readme/gallery.webp" width="82%" alt="The Show &amp; Tell gallery in a terminal: a preview of checkout.png with keys to open it, insert its path, copy its path or show it in its folder, and a list of the two images from the session.">
</p>

- Hit `ctrl+v` with a screenshot on your clipboard and a thumbnail shows up above the prompt straight away, before you've sent anything. It disappears when you send, or after 20 seconds.
- Claude's pictures show up the same way: images it reads, screenshots from browser and MCP tools, and anything it writes or generates with a command (`playwright screenshot`, a chart script).
- `/gallery` lists them all, newest first, with a big preview. From there you can open one, put `@path` in your prompt, copy its path or show it in its folder.
- Pictures only render in terminals that support the kitty graphics protocol, like Ghostty and kitty. Other terminals and tmux show the same rows as text. It does nothing in the Claude desktop app, which previews pictures itself.

[Everything Show & Tell does →](plugins/show-and-tell)

### What's Next

- Click `⏭️ whats next` in the status row, or run `/whats-next [focus]`. Claude writes a self-contained prompt for the next task: the goal, where things stand, the files that matter, decisions made, what didn't work, and how to check it's done. Add a focus (`/whats-next the auth tests`) to pick the task yourself.
- The briefing opens in a pane. `Start` clears the conversation and sends it as the first prompt, `Edit` clears it and puts the briefing in your prompt box, `Copy` copies it, and `Cancel` leaves everything as it was.
- When the context gets to 70% full, the band above the prompt offers a fresh start, once per session.
- If nothing is left to do, it says so in one line.

[Everything What's Next does →](plugins/whats-next)

### Reflect

- Click `🪞 reflect` in the status row, or run `/reflect`, and Claude goes back over the conversation for your corrections, its own mistakes, things it had to dig for and approaches that worked.
- It puts each finding in the one place it belongs: its memory, the project's `CLAUDE.md`, the docs, or a skill. It skips what the repo already records, and keeps instruction files short.
- It never edits your user-level `CLAUDE.md` or settings without asking first. It ends with a list of what it changed and where.

[Everything Reflect does →](plugins/reflect)

## How they work together

Your Serve, What's Next and Reflect each add an item to the status row under the prompt, always in that order.
Show & Tell has no status-row item: run `/gallery`, or click `Gallery` in its band, to open its pane; Esc closes
it. What's Next's review pane opens the same way and closes with Esc too.

```text
? for shortcuts   🎾 your serve   ⏭️ whats next   🪞 reflect
```

When a neighbour has something to tell you, it gets a line in the band above the prompt. Long lines wrap instead
of getting cut off. Show & Tell's band buttons don't have digits, so either click them or open the gallery and use
its letter keys. The band clears when you send your next prompt.

## Settings

You can change these in `/config`, or with `/plugin configure <plugin>@claude-desk-neighbours`.

| Plugin | Setting | Default |
|---|---|---|
| `show-and-tell` | Keep new thumbnails above the prompt for (seconds) | 20 |
| `whats-next` | Offer a fresh start when the context is this full (%, 0 turns it off) | 70 |

## What runs in the background

Here's what goes on behind the scenes, so you know before you install:

- **Model calls.** Your Serve's press starts a normal turn on your session's model. What's Next writes its
  briefing with one call on your session's model, over the same conversation, so most of it comes from the prompt
  cache. Reflect's press starts a normal turn too, and
  Claude then edits your memory, project `CLAUDE.md`, docs and skills with its usual file tools. Show & Tell makes no
  model calls.
- **Files on disk.** Show & Tell keeps copies of pasted and tool images in `~/.claude/show-and-tell/`, and uses
  `cp`, `sips` or `magick` to copy and convert them. It deletes files older than seven days when a session starts
  (macOS and Linux).
- Nothing is sent anywhere else.

## Where it stands

Desk Neighbours are mods, which means they're plugins written against Claude Code's function-hook API. That API
is still in early access. They're built and tested on Claude Code 2.1.289, and since the API can change between
releases, a newer Claude Code might need a newer version of these plugins. If a mod doesn't seem to be doing
anything, `claude --debug` will log why it didn't load. Please
[open an issue](https://github.com/LorcanChinnock/claude-desk-neighbours/issues) and include that line.

## Updating

Third-party marketplaces don't update by themselves unless you turn on auto-update in `/plugin` → Marketplaces.
To update by hand:

```
claude plugin marketplace update claude-desk-neighbours
```

## Developing

Each plugin lives in `plugins/<name>/` and is listed in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json),
where `metadata.pluginRoot` resolves bare sources under `./plugins`.

```
claude plugin validate . --strict          # the marketplace and every plugin
claude plugin test plugins/<name>          # a mod's tests
claude --plugin-dir plugins/<name>         # try one in a session, reloading on save
```

CI runs the first two on every push and pull request. [CHANGELOG.md](CHANGELOG.md) has the history of what's
changed.

## Lorcan was here

Desk Neighbours is one of Lorcan’s projects. They all live in a field of ash that keeps the footprints of everyone who walks it. [Come and walk it](https://lorcanwashere.com/#desk).

## License

[MIT](LICENSE)
