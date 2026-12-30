# Contributing

Awesome niri is a curated list of resources related to niri; it is not an exhaustive list. So having a project in the list implies a baseline of trust, stability, and usability for niri users. Note that **LLM usage isn’t banned** — projects are judged on quality, reliability, and author stewardship, not on which tools wrote the code.

## Inclusion Criteria

Criteria for inclusion of a project in the list. These are strictly enforced.

- Satisfies either of these:
  - Made specifically for niri.
  - Works with other compositors too but interacts uniquely with niri.
- Should be at least 30 days old since the first public commit/release at the time of adding to the list.
- Should have a clear README/documentation that explains what the project is, how to install/run it, and how to configure it. The project should also include a license/usage terms.
- Adds distinct value compared to what’s already on the list (or is notably better/maintained).
- For small, focused utilities/scripts (e.g., an IPC helper or single-purpose script), low commit activity is fine if the tool is feature-complete, works on current niri, and doesn’t leave breaking bugs unresolved.
- Larger/complex projects (shells, GUIs, daemons, config managers) should show stronger signs of ongoing care — proper documentation, responsive issue/bug handling, releases or steady history, and ideally some external usage/traction.
- Distro entries in [Distro Integration section](https://github.com/niri-wm/awesome-niri/?tab=readme-ov-file#distro-integration) should be recognized by [Distrowatch](https://distrowatch.com). Otherwise, please add them to [Showcase section](https://github.com/niri-wm/awesome-niri/discussions/30).

## Entry Format

- Use the following format: `[Resource Title](url) - Description.` Keep descriptions short and simple. They should be **written by a human**.
- For forks, use this format: `[new-name](new-url) - Description ([original-name](original-url) fork)`.
- Keep entries sorted alphabetically by title, not lexicographically.
- The docs for niri state that "niri" is canonically written in lower-case. So "Niri" is fine in the item name if the item is named such, but please use "niri" in the item description. If it is at the start of a sentence then try to reframe it such that the sentence does not start with it. Only capitalize it if absolutely necessary!

Basic entry formatting requirements can be checked via [awesome-lint](https://github.com/sindresorhus/awesome-lint).

## Submitting a PR

- Projects submitted by their creator or maintainer are allowed, but may require visible community interest before being merged — ideally a couple of brief comments from independent users who actually use the project (silent upvotes carry less weight). Please don't solicit upvotes in niri community channels. Self-submissions without independent interest after 30 days may be closed, and can be resubmitted later.
- Make an individual pull request for each suggestion.
- Search through the previous pull requests before making a new one! 🙏
- Expand on why the resource is useful in your pull request if needed.
- Double-check your spelling and grammar! 😁
- Add new categories or improve existing categories if possible — it's welcome!

## Review & Removal

- Meeting the checklist makes a project eligible, not guaranteed to be merged.
- Existing entries may be removed if they break, go unmaintained (when they need updates), or no longer meet the bar. They will be placed in [REMOVED.md](REMOVED.md).
- Rejected or removed projects can be resubmitted once they mature or are fixed.

Thanks for contributing!
