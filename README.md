# GRE Vocabulary Master

A Streamlit app for studying 934 GRE words in small groups of related words instead of one long alphabetical list.

![Home page: 91 categories, 223 study groups, 934 words](docs/home.png)

## The problem

GRE word lists are long and alphabetical, so words with related meanings end up far apart. It is easier to learn "abate", "attenuate" and "abridge" together than to meet them on different pages, and a group of five is easier to finish in one sitting than a list of nine hundred.

## How it works

1. **Group by meaning.** `process_vocab_hierarchical.py` reads the 934 words and definitions in `word_meanings.csv`. It matches each definition against keyword lists for themes such as praise, criticism, deception or scarcity, and puts the word under the first theme that matches.
2. **Split into study groups.** Each theme is cut into parts of at most 5 words. The result is a three-level tree: 91 categories, 223 study groups, 934 words, saved as `vocab_hierarchical.json`.
3. **Study.** `app.py` lets you browse or search the categories, open a group and study it in one of three modes: a list, cards, or a quiz where you reveal the meaning and mark whether you knew it. It also has a random-word button and a favorites list for the session.

![Card view of one study group](docs/cards.png)

## Result

All 934 words are grouped and browsable. The largest themed categories are Scarcity (30 words), Deception (29) and Clarity (24).

The keyword matching has a clear limit: 287 of the 934 words matched no theme and sit in a catch-all "General" category, split into 58 parts. Better grouping, for example by clustering sentence embeddings of the definitions, is the obvious next step.

## Run it

```bash
pip install -r requirements.txt
streamlit run app.py
```

Then open http://localhost:8501. To change the word list, edit `word_meanings.csv` and run `python process_vocab_hierarchical.py` to rebuild the JSON files.

## Stack

Python, Streamlit, JSON.

## License

MIT, see [LICENSE](LICENSE).
