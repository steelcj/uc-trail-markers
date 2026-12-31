# uc-trail-markers

The nine trail markers for Universal Cake, kept in one place so that every website, document and evaluation can use the same version.

Universal Cake is never finished. These are the directions we return to with each iteration, so that we consciously choose methods that let us design for human and planetary wellbeing.

| Marker | Direction |
| :-- | :-- |
| [Accessibility](lang/en/docs/markers/trail-markers-v0.1.0.md#accessibility) | Everyone takes part as an equal. |
| [Agency](lang/en/docs/markers/trail-markers-v0.1.0.md#agency) | You choose the path, and you can always leave. |
| [Evolution](lang/en/docs/markers/trail-markers-v0.1.0.md#evolution) | Each turn builds on the last. |
| [Longevity](lang/en/docs/markers/trail-markers-v0.1.0.md#longevity) | Made to last, and to outlive its tools. |
| [Performance](lang/en/docs/markers/trail-markers-v0.1.0.md#performance) | Only what is needed, so it works for everyone. |
| [Privacy](lang/en/docs/markers/trail-markers-v0.1.0.md#privacy) | You decide what is shared. |
| [Security](lang/en/docs/markers/trail-markers-v0.1.0.md#security) | Many layers, protecting together. |
| [Sustainability](lang/en/docs/markers/trail-markers-v0.1.0.md#sustainability) | Take only what is needed, and leave enough for others. |
| [Visibility](lang/en/docs/markers/trail-markers-v0.1.0.md#visibility) | People can find it and understand it. |

The names are settled. The directions are still provisional.

## Documents

- [Trail Markers for Universal Cake](lang/en/docs/markers/trail-markers-v0.1.0.md), the markers in full, with questions to ask at each turn
- [Mapping to the Evaluation Metrics](lang/en/docs/markers/mapping-to-the-evaluation-metrics-v0.1.0.md), how the markers relate to the metrics in [uc-radar](https://github.com/steelcj/uc-radar)

## How the pieces fit

| Piece | Role | Home |
| :-- | :-- | :-- |
| Trail markers | Which way we are heading | This repository |
| Metrics | How we check that we are still on the trail | `uc-radar` |
| Results | Where a site or project stood on a given date | Each website or project |

## Using the markers elsewhere

- Copy the wording from a release, and record its version beside it.
- Refer to a marker by its identifier, such as `longevity`. Identifiers do not change.
- Show results with their dates, and say what you are working on next.
- Suggest changes to the markers here, not in a copy.

## Layout

| Path | What it holds |
| :-- | :-- |
| `VERSION` | The repository's version |
| `licensing/` | Which parts are under which licence, and how to give credit |
| `CHANGELOG.md` | What changed in each release |
| `ROADMAP.md` | Planned and possible work |
| `CONTRIBUTORS.md` | How changes, versions and releases are handled |
| `scripts/` | The release scripts |
| `lang/en/docs/markers/` | The trail markers and their mapping to the metrics |
| `lang/en/docs/guides/` | Step-by-step guides |
| `lang/en/docs/sessions/` | Records of working sessions |

Each language has its own directory under `lang/`. English is the only one so far.

## Releases

Releases are cut and published with the scripts in `scripts/`, as described in [Cut and Publish a Release](lang/en/docs/guides/releases/cut-and-publish-a-release.md).

## License

The trail markers, the drawing and all other documents are licensed under the [Creative Commons Attribution 4.0 International License](LICENSE). You may copy, change and share them, including commercially, as long as you credit Christopher Steel as their creator and say what you changed.

The release scripts have a different licence. See [Licensing](licensing/README.md).

This document, *uc-trail-markers*, by **Christopher Steel**, with AI assistance from **Claude Opus 5.6 (Anthropic)**, is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).
