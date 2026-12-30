# The Way

**The biggest wisdom in the world, for little kids everywhere.**

*All the ways people have chosen, from everything around them.*  
*Your way is in there.*  
*You only find it if you look.*

The Way is an open curriculum and dataset of the big ideas in human history, old and new and from every culture. Each idea is scaffolded the same way, for kids and the adults around them.

## Why it's called The Way

The Way isn't *the* way, and it isn't one prepackaged way handed to you. Your way is in amongst all the others, the same way you as a person are in amongst all the others. It plays with the mind a little, deliberately.

The way is found by engaging with ideas, and by learning to tell the difference between what resonates with you and what doesn't, what works for you and what doesn't, and what you believe is moral and what isn't.

So The Way encourages intellectual and moral complexity. It encourages cross-cultural understanding that isn't built on platitudes and signalling, but on actually knowing each other's cultures, beliefs and languages. It means wrestling with the places where ideas that sometimes disagree intersect, to find a meaningful, personal, workable synthesis: a personal philosophy to guide the living of a meaningful life.

Yes, "The Way" has religious echoes, and that's deliberate. We'd rather invite the question than run from it. A lot of the world's problems come from not knowing: a lack of intellectual complexity, and of real wrestling with the ideas real people actually hold. Where philosophy is concerned, our intent isn't to say "it's this, do it like this". It's to raise complex, deep-thinking people who understand why these ideas exist in the real world, who know their neighbours' religions and philosophies, and who have more empathy for them because of it.

— Justin Allingham, founder of Startup Human

It is a map, not a course: "here are all the rabbit holes, which one are you going to go down?" Choice is the cornerstone. There is no forced learning, no required order and no required pace. Learners pick.

The choice philosophy is inspired by Paul Millerd's book *The Pathless Path*.

The Way is an open-source project from [Startup Human](https://startuphuman.app). Startup Human's other products, including Scholr, Version One, Personal OS and the storybooks, live at startuphuman.app.

## The nine layers

Every idea is stored as one JSON file in [`ideas/`](ideas/) and follows [`schema/idea.schema.json`](schema/idea.schema.json).

1. **Origin**: the thinker(s) and the idea, with the primary source.
2. **Modern content form**: real, current content that carries the idea today (for example, a present-day writer or video explaining it).
3. **Adult book**: a book for adults, with Booktopia, QBD Books and Amazon AU links.
4. **Kids framing**: the idea in a child's own life, for ages 5-8 and ages 9-12, plus a "talk about it" question.
5. **Physical objects**: things kids can hold or use, as a starter / builder / advanced gear ladder with Australian sources.
6. **Network**: real people who work with the idea now, through public channels only.
7. **Businesses and organisations**: places where the idea lives, Australian preferred.
8. **Rabbit holes**: 3-5 next ideas this one links to, so learners choose their own path.
9. **How the idea travelled**: its history across places and time, including its different cultural flavours.

## Starting spine

The starting list is Mortimer J. Adler's 102 Great Ideas from the *Syntopicon* (1952), listed by name in [`ideas/INDEX.md`](ideas/INDEX.md) and [`ideas/index.json`](ideas/index.json). Non-Western and modern ideas are added alongside them.

The first seed idea is [Plato on freedom becoming tyranny](ideas/plato-freedom-becoming-tyranny.json) (*Republic*, Books VIII-IX).

## Content rules

- Every person, book, business, quote and link must be real and verified. If a layer cannot be verified, it is left as `"status": "not yet added"`. There is no placeholder or invented content.
- Quotes are marked as direct quotes or paraphrases.
- Moral philosophy that began in religions is explained respectfully, on its own terms, as what believers hold and why it matters to them. The Way never proselytises and never mocks.
- Science, including cosmology, must be accurate.
- People facing serious public misconduct allegations are not included.

## How to use it

- Browse [`ideas/INDEX.md`](ideas/INDEX.md) and open any scaffolded idea.
- Parents and teachers can use the kids framing and the talk-about-it question as a conversation starter, then follow whichever rabbit hole the child picks.
- Developers can read the JSON directly or build on the schema.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

- Content and data (everything except code): [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).
- Code: [MIT](LICENSE-CODE). See [LICENSE-CODE](LICENSE-CODE).
