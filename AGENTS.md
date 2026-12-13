# Agent instructions

This repository is mounted into Uncoil-dev/Uncoil as a content submodule. Follow that repository's AGENTS.md as well.

## Writing (owner rule)

Applies to everything an agent writes in any Uncoil repository: site and app copy, docs, blog posts, code comments, commit messages, PR text and replies.

- Never use em dashes. Use a colon, a comma, parentheses or a new sentence, chosen by what the sentence means.
- Avoid the patterns listed in Wikipedia's "Signs of AI writing" guide (https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing): bold lead-in labels on list items, "not only ... but", "it's not X, it's Y", trailing "-ing" clauses such as ", highlighting ...", hype words (testament, pivotal, seamless, delve, vibrant), rule-of-three padding, vague sources ("experts say"), "In summary" endings, Title Case headings, and chatbot phrasing.
- Write short, plain, specific sentences. Check your text against the list before you commit it.

## No copied text between posts (owner rule)

- Every published post says things in its own words. Never paste a paragraph, section or template block from one post into another, even with the topic name swapped. Link to the other post instead.
- Never pad a post to reach a length. Cut generic sections that any post could contain.
- The app repository's content tests fail when two published posts share a paragraph. Run `node scripts/blog-copied-paragraphs.mjs` there to list them.
