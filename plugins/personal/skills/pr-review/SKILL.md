---
name: pr-review
description: Use when I ask for a review of a GitHub pull request, given as a URL, a number or "this PR" ("review #105", "review <url>", "check this PR"). I have already reviewed it and may have a pending review with my own comments. Reports in the session only. Nothing is written to the PR until I ask.
---

# PR review

I have already reviewed the PR. Give a second, independent opinion, check my own comments, and answer the questions I left in them.

**Never write to the PR until I ask.** That covers comments, replies, approvals, submitting reviews, and editing my comments. Report everything here first. Each write needs its own explicit request.

## Steps

1. **Gather context.**
   - Run `gh pr view` and `gh pr diff`. Read the description: a trade-off it documents is not a finding, though you can disagree with it.
   - Read the code around the diff (callers, consumers, SQL, tests). Most false positives come from judging a hunk on its own.
   - Fetch my pending review and the existing threads. Pending reviews are only visible to their author, so use GraphQL:

     ```shell
     gh api graphql -F o=OWNER -F r=REPO -F n=NUMBER -f query='
     query($o:String!,$r:String!,$n:Int!){ repository(owner:$o,name:$r){ pullRequest(number:$n){
       reviews(states:PENDING, first:5){ nodes{ id comments(first:100){ nodes{ id path line body } } } }
       reviewThreads(first:100){ nodes{ id isResolved path line comments(first:50){ nodes{ author{login} body } } } }
     } } }'
     ```

2. **Review.** Look for bugs, regressions, weak or misleading tests, repo convention violations, and operational risk (redeploys, retries, backfills). `/code-review` or subagents can surface leads, but **verify every finding against the code before reporting it**. Drop the ones that don't hold up. Don't repeat points already raised in existing threads.

3. **Check my comments.** For each one:
   - **Requested fix:** is the problem real and the fix right?
   - **Question or consideration:** investigate it and draft an answer.
   - **Duplicate or already fixed:** say so.

   Suggest changes to my comments, but never edit them yourself.

4. **Report concisely:**
   - Verdict
   - Findings: `file:line`, failure scenario, suggested fix, with real bugs separated from nits
   - Notes on my comments
   - Concerns you checked and dismissed (one line each)
   - What you couldn't verify

   Then stop and ask what to post.

## Posting (only when asked)

- Show me the exact text first. Put each paragraph on one line.
- Add to **my existing pending review** via GraphQL:
  - `addPullRequestReviewThread` (`pullRequestReviewId`, `path`, `line`, `side: RIGHT`, `body`) for a new comment
  - `addPullRequestReviewThreadReply` (`pullRequestReviewId`, `pullRequestReviewThreadId`, `body`) for a reply in an existing thread
- If no pending review exists, create one with `addPullRequestReview` and no `event`.
- To approve or request changes while a pending review exists, use `submitPullRequestReview` on that review. `gh pr review --approve` fails in that case.
- Read the review back afterwards to confirm what was posted.
