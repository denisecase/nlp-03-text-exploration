# Project Instructions

Use with the [EPIC Workflows](https://professional-analytics.github.io/epic/).
If your machine is not ready, complete [Setup](https://professional-analytics.github.io/setup/) first.

## Goal

Apply **exploratory text analysis** to investigate
vocabulary patterns, category differences,
and relationships between words.

## Explore the Example Project

Follow [E. Explore](https://professional-analytics.github.io/epic/explore/).

Explore how the example:

- Defines a corpus of labeled text documents.
- Tokenizes and cleans text.
- Calculates global token frequencies.
- Compares token frequencies across categories.
- Examines word co-occurrence using context windows.
- Calculates bigram frequencies.
- Visualizes vocabulary patterns.

Consider what frequency and co-occurrence
reveal about relationships between words.

## Perform a First Technical Modification

Follow [P. Perform](https://professional-analytics.github.io/epic/perform/).

IMPORTANT: New repository name:
**nlp-03-text-exploration-custom**.

VERIFY: You have completed git add-commit-push to GitHub at least twice.

### Your Project Works Like the Example

Ensure your new custom project runs like the example.

Verify that key files have been updated to use **your GitHub account** and
the **new custom repository name**.

### Make a Technical Modification

Change the context window size.

For example, compare windows of 2 and 3 tokens.

Run the analysis again and observe
how the co-occurring words change.

Explain what the window size controls
and how it affects the results.

## Implement a Custom Project (Using These Techniques)

Follow [I. Implement](https://professional-analytics.github.io/epic/implement/).

**Your problem:** Investigate vocabulary differences
between categories of text documents.

Create a new labeled corpus on a topic of interest.

Apply the same text exploration process
to your own labeled corpus.

- Create a corpus with at least three categories.
- Include at least three text documents per category.
- Update the analysis to use the new corpus.
- Calculate global token frequencies.
- Compare token frequencies across categories.
- Examine co-occurrence patterns for selected terms.
- Identify frequently occurring bigrams.
- Update category references, chart labels, and observations.
- Interpret the differences between categories.

Include at least one visualization
that reflects your new corpus.

Explain what the observed patterns suggest
and what cannot be concluded from frequency counts alone.

The goal is to reuse the same analytical techniques
on a new corpus and interpret the results.

## Communicate Results Professionally

Follow [C. Communicate](https://professional-analytics.github.io/epic/communicate/).

Use `docs/index.md` to report:

- Corpus and analytical question.
- Categories and document counts.
- Technical modification.
- Global and category token frequencies.
- Co-occurrence and bigram findings.
- A visualization comparing vocabulary patterns.
- Interpretation and limitations.

Include a clickable link to your repository and artifacts.

## Success

- [ ] README.md project-specific links use **your GitHub account**.
- [ ] README.md project-specific links use **your custom repository name**.
- [ ] docs/index.md project-specific links use **your GitHub account**.
- [ ] docs/index.md project-specific links use **your custom repository name**.
- [ ] pyproject.toml `name` has been changed to use **your custom repository name**.
- [ ] The `src/nlp` folder reflects your authorship and custom work.
- [ ] Your new corpus and categories are used throughout the analysis.
- [ ] All necessary commands are provided and work successfully.
- [ ] Links to the EPIC Workflows remain unchanged.
- [ ] Commit history shows **at least** the git add-commit-push history required in the instructions.

---

[◄ Back to Home](index.md)
