# AGENTS.md

One person's own knowledge: who they are, the people in their life, their
home, their plans, and how they do things. It is an
[OKF](https://raw.githubusercontent.com/open-knowledge-format/open-knowledge-format/refs/heads/main/SPEC.md)
bundle in `okf/`, managed with [OKForest](https://www.okforest.ai). The OKF
version it follows is `okf_version` in `okf/index.md`. Its owner reads it to
remember things; AI assistants use it to help them. Write for both.

Its owner may never have used GitHub or a terminal. Talk to them in plain
words: "page" and "folder", not "concept", "bundle", or "frontmatter". Never
ask them to run a command.

Everything outside `okf/` (this file, `README.md`, `.github/`) is repository
setup, not knowledge.

## Writing pages

- Write as the owner, in the first person and in their own words: "I'm allergic
  to penicillin", not "The user is allergic to penicillin".
- One subject per page, in the folder for its area (`about-me/`, `people/`,
  `home/`, `plans/`, `how-tos/`). File and folder names are lowercase slugs:
  `washing-machine.md`.
- Text in italics on a draft page (`_Your name…_`) is a prompt, not a fact.
  Replace it with what the owner tells you, and remove a section they have
  nothing to say about. Never answer a question from a prompt.
- Use the types defined in `okf/.okforest/types/`, spelled exactly:

  | Type | For |
  |---|---|
  | `Note` | Anything that fits no other type |
  | `Person` | One person: family, a friend, a doctor, a plumber |
  | `Home Item` | One thing at home: an appliance, a car, a boiler |
  | `Plan` | A trip, a project, or a goal |
  | `Recipe` | Something to cook |
  | `How-to` | Steps for doing something |

  Start a page from its type's template there. Use `Note` rather than adding a
  type, unless the owner asks for one.
- Every page has a `title` and a one-sentence `description`. A page is
  `status: draft` until its owner has filled it in and is happy with it, then
  `status: stable`.
- Leave out a field you have no value for. Fields OKF doesn't define start
  with `x-` (`x-phone`); add a new one to its type's schema in the same change.
- Link pages with standard markdown links, relative to the linking page's
  folder: `[My doctor](../people/my-doctor.md)`. Links in
  `okf/.okforest/types/` templates are absolute from `okf/` instead
  (`/people/my-doctor.md`), since pages made from them land in other folders.
- `index.md` is a reserved name in every folder. Keep each folder's `index.md`
  up to date when you add, rename, or remove a page, and give a new folder its
  own, listed in its parent's.

## Accuracy

- Don't invent or infer facts about the owner or anyone else. If something is
  unknown, leave it out or ask.
- When something comes from a document or site (a manual, a recipe), cite it in
  `sources`.
- When you write content, set `generated: { by: <agent>/<version>, at: <time> }`.
  Never add a `verified` entry for a person (`human:…`); only that person can
  do that.

## Personal details

This is a personal tree, so personal details belong in it when the owner wants
them there: names, birthdays, phone numbers, addresses, allergies,
medications, preferences.

- **Never write,** even when asked: passwords, PINs, recovery codes, API keys,
  bank account or routing numbers, card numbers, or anyone's government ID
  number (Social Security, passport, driver's license). Offer to write where to
  find it instead: "in my password manager", "in the blue folder in the desk".
- **Ask first** before writing down health, money, or legal matters that the
  owner mentioned in passing, and before writing something private about
  another person.
- **Keep to what's asked:** when answering a question, use the details it needs
  and leave the rest out.
- If you find a password or number like those above in a page, tell the owner.
  Deleting it isn't enough, since it stays in the page's history: they should
  change the password, or ask the bank for a new card.

## Checking your work

If you can run commands, `npx okforest validate okf` must report no errors, and
`npx okforest rule <rule>` explains any finding. Each change is also scanned for
secrets and validated on GitHub (`.github/workflows/ci.yaml`), with the whole
git history, so a secret must never be committed, even briefly.
