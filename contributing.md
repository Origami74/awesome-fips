# Contribution Guidelines

## Adding an entry

- Open one pull request per entry, titled `Add <name>`.
- Put the entry in the section that fits best and keep each section in alphabetical order.
- Use this format:

  ```
  - [Name](https://link) - Short description ending with a period.
  ```

- Write the description yourself. Say what the project does, not how good it is, and don't copy marketing text.
- Link to the project's main page or repository, not to a social media post about it.

## What belongs here

- The project must use FIPS, extend it, or help people learn or run it. Related Projects is the exception: it lists networks that are useful to compare FIPS with.
- The project must work and have been updated recently. Abandoned or broken projects will be removed.
- The project must be open source or freely usable.
- Don't add a project that is only an announcement or a plan.

## Commits

Commits must not list Claude as author or co-author. Remove any `Co-Authored-By: Claude ...` line before you open a pull request. CI rejects pull requests that have one.

If you already pushed one, run `git rebase -i main`, mark the commit `reword`, delete the line and force-push your branch.

## Updating the list

Pull requests that fix dead links, correct descriptions or remove projects that have gone stale are always welcome.

CI runs [awesome-lint](https://github.com/sindresorhus/awesome-lint) and a link checker on every pull request. Run `npx awesome-lint` locally before you push.
