# Myelin

Myelin is a study harness. It makes studying a hard subject easy.

Myelin is the sheath around a nerve fibre. It makes signals fast, and practice builds it.
This project does the same for ideas: it turns your books, articles and videos into a graph of small knowledge blocks, and a tutor teaches each block at your level.

## Pipeline

1. **Source**: a book, an article, a web page or a video.
2. **Splitter**: cuts the source into its smallest structural parts (chapter > section > sub-section > ...). Rules first; an LLM only when the rules fail. The raw text and its exact place are always kept.
3. **Extraction**: an 80/20 pass writes the key ideas of each block in plain language.
4. **Cell**: one idea, many sources. Each source is cited to its exact place.
5. **Lesson**: an interactive session on top of a cell, adapted to the learner.

## Status

Early. The splitter is the first block.

## Develop

```sh
cd backend
uv run --extra dev python -m pytest -q
```

## License

MIT
