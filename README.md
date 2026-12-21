# llm-review

Posts one automatic LLM review on each big pull request, using your own OpenAI key.

- **Runs once** per pull request, when it has more than 300 changed lines. Smaller ones, drafts, lockfiles and snapshots are skipped.
- **Comments on the lines** with at most 5 problems: weak tests, misplaced or copied code, security mistakes and serious bugs. One summary comment links to them.
- **Advice only.** Findings never fail the check. A missing key or a failed OpenAI call does.

## Set it up in a repo

Run these from inside the repo you want reviewed. You need the [GitHub CLI](https://cli.github.com), signed in.

1. **Add your OpenAI key.** Create one at https://platform.openai.com/api-keys, then run this and paste it when asked:

   ```sh
   gh secret set OPENAI_API_KEY
   ```

2. **Add the workflow file.**

   ```sh
   mkdir -p .github/workflows
   curl -fsSL https://raw.githubusercontent.com/rachelrly/llm-review/main/templates/review.yml -o .github/workflows/review.yml
   ```

3. **Commit it and merge it** into your main branch.

That's all. The next pull request with more than 300 changed lines gets a comment titled "LLM review". Repeat these steps for each repo.

### Optional: add your own rules

Put plain-English rules for the reviewer in `.github/REVIEW.md`, such as "Flag raw SQL; we use the ORM." There are examples in [templates/REVIEW.md](templates/REVIEW.md).

## Change the settings

Add a `with:` block under the `uses:` line in your repo's `.github/workflows/review.yml`:

```yaml
    uses: rachelrly/llm-review/.github/workflows/llm-review.yml@main
    with:
      model: gpt-6.2-sol
      max_diff_bytes: 120000
```

| Setting | Default | What it does |
|---|---|---|
| `model` | `gpt-6.2-sol` | The OpenAI model that reviews |
| `max_diff_bytes` | `120000` | Cuts off longer diffs, which limits the cost of a review |
| `exclude` | Lockfiles, snapshots, minified JS | Files left out of the line count and the review |

The 300-line limit is the same for every repo. It is set in [llm-review.yml](.github/workflows/llm-review.yml).

## If something looks wrong

| What you see | What to do |
|---|---|
| "OPENAI_API_KEY secret is not set" | Do step 1 in that repo. |
| "Model call failed" | Read the OpenAI error printed below it. It is usually a bad key or no credit left. |
| No comment on a pull request | Open the check's log. It says if the pull request was too small or already reviewed. |
| You want a second review | Delete the "LLM review" summary comment, then re-run all jobs. |
| It fails on a pull request from a fork | Expected. GitHub doesn't share your key with forks. |
