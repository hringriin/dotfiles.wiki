# mdp

`mdp` is a markdown file presentation tool.

See the [sample][mdpsample] for further information on syntax.

To start it, type `mdp -it </path/to/file>`. `-t` disables terminal
transparency and `-i` inverts the colors to a bright background and dark text.

## Syntax

The syntax derives a bit from [gfm][gfm], but will work.
`*something between asterisks*` will be marked red instead of being bold,
`_something between underscores_` will be underlined instead of being italic.
You can combine those two.

Another important gag might be the `^` symbol, which, standing at the beginning
of a line without any following characters, symbolizes a **stop**, useful for
bullet points.

Lists are only allowed being not ordered, with `*` or `-`.

[mdpsample]: https://github.com/visit1985/mdp/blob/master/sample.md "Sample for a presentation with `mdp`"
[gfm]: https://docs.gitlab.com/ee/user/markdown.html#gitlab-flavored-markdown-gfm "Gitlab Flavored Markdown"
