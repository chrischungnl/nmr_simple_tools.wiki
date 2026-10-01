# How to contribute

You do not need to be a developer to contribute to this Wiki.

## For a small change

1. Open the repository.
2. Create or switch to a branch.
3. Open the relevant file under `wiki/`.
4. Select **Edit**.
5. Make the change and preview the Markdown.
6. Commit the change to your branch.
7. Open a pull request.
8. After review, merge the pull request.

The Wiki will update automatically after the change reaches `main`.

## For larger changes

Working locally in VS Code is often easier:

```bash
git switch -c update-wiki-topic

# edit files in wiki/

git add wiki/
git commit -m "Update wiki topic"
git push -u origin update-wiki-topic
```

Then open a pull request on GitHub.

## Writing Markdown

```markdown
# Page title

## Section

Normal text with **bold** and *italic* formatting.

- Bullet point
- Another point

1. First step
2. Second step

[Link text](https://example.com)
```

## Notes and warnings

```markdown
> [!NOTE]
> Useful additional information.

> [!IMPORTANT]
> Something readers should not miss.

> [!WARNING]
> A significant risk or problem.
```

## Before submitting

- [ ] The information is correct.
- [ ] The change is in the right page.
- [ ] Links work.
- [ ] Markdown has been previewed.
- [ ] The commit or pull request explains what changed.

> [!IMPORTANT]
> Edit `wiki/`, not the published Wiki. The automated sync treats `wiki/` as authoritative.
