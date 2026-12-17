# AI Policy

Patching and reverse-engineering binaries are complicated ventures, and we believe doing the work by hand—without AI assistance—generally leads to a greater understanding of the problem at hand, which in turn leads to higher-quality code and systems.

This is especially the case for contributors with less experience in this field.
We always appreciate enthusiasm for our projects, and getting more outside help speeds up our work, but we do need to make sure our codebases remain maintainable for the foreseeable future, and that no new bugs are introduced.

However, it would be difficult to ban AI assistance in a manner that is reasonably enforceable, and furthermore, we acknowledge that there are some valid use-cases for AI assistance (such as automating very menial tasks).
So rather than banning AI outright, we encourage transparency and best-practices on the part of contributors, allowing us to more easily uphold our quality standards.

In this document we lay out our policy for AI usage when contributing to one of our projects.
Some of what is described here is also useful advice for entirely human-written PRs, but this is primarily written to direct you on how you should manage your contribution if you intend to use AI.


## Responsibility

When opening a PR to one of our repositories, _you_ are taking responsibility for all code that is submitted.
This means that you have read and signed off on every line of code issued and have made sure all of it follows the repository's code style and meets our quality standards (further outlined below).

To solidify you taking responsibility for your code, we also ask you always publish commits under _your own account_ and not have it be (co)authored by the agentic AI's account.

During the review process we may ask you to make some changes to your code, and we expect you to remain open to maintaining your PR based on our feedback.
We may also ask you questions about your code to both help us understand why the changes are necessary in the first place, and also to help us be able to maintain it in the future.
A solid understanding of your changes is therefore required before you submit them.

As a rule of thumb, do not submit AI-generated code that you could not have in theory written yourself.


## Understanding

We are an unpaid team who work on these projects in our spare time.
For this reason we ask you take the reviewers' time into account when opening a PR.
This means that PRs should be kept as small and isolated as possible, such that reviewers can focus on one particular thing without being flooded in a sea of changes.
If you want to tackle a particularly large feature, please contact one of the maintainers beforehand to discuss how this would be handled and keep us in the loop on how things are progressing.

Please also do not rapidly supply PRs without properly reviewing for quality yourself first.
AI may be able to quickly generate code, but reviewing is still a meticulous process that needs to be done by hand.


## Quality

We write tooling and applications for visual novels whose engines span decades of revisions, and we try to write these tools to be as generic as we can so as to be useable on as many of these games as possible.
Doing so requires a keen eye for detail, and a lot of care taken into making sure all code is high-quality, readable, and maintainable, such that no change inadvertently breaks functionality for a different game or makes implementing features for other games more difficult in the future.

All contributions submitted must first be thoroughly tested, not just to ensure that what you intend to implement actually works, but also to ensure you do not introduce any bugs or regressions elsewhere.
As just described, many of our tools are written to work across a variety of games.
Ideally you should test all targets this code could affect.
If there is some target or aspect you have not tested (for example if you do not own one of the games), please mention so in the PR description so that we may do it for you.

The code should maintain the code style and format of the rest of the codebase.

AI has the tendency to add a lot of comments to the code.
We discourage writing a lot of comments; the code itself should already describe what it is doing.
Using succinct yet descriptive function and variable names can already forego the need for comments most of the time.
If despite this a comment is still needed somewhere, it should almost always explain _why_ the code exists or _what to keep in mind_ around that piece of code—never simply explain _what_ it does.
If there's some bug fix that is reliant on state in another part of the codebase, that is an example of a good place to write a comment.

Code should remain simple and extendable.
You should thus avoid writing large functions that do many things at once, and always consider what pieces of code might require some maintenance in the future and could fit in their own functions.
Large procedures are more easily parsed as a sequence of function calls, and these smaller component-functions are easier to maintain should some aspect ever need changing.
Always check if some part of your procedure is already implemented in a function elsewhere in the codebase, and prefer using that over writing it again.


## Transparency

If you have used AI in the process of developing a PR, please disclose to what extent you did so in the PR description.
This includes, but is not limited to:
- sections of code that were largely written by AI;
- documentation that was written using AI;
- refactorizations or other menial tasks that were performed by AI;
- research about an API (ours or external libraries') that was done with the help of AI that influenced how you designed your changes (it may have gotten some stuff wrong!)

This helps direct us to which parts of the code require extra scrutiny during review.

PR descriptions are meant to be concise write-ups about what your code changes and (most importantly) _why_, and should also detail potential shortcomings of your PR that you would like some explicit feedback on.
To this end, we do **not** allow AI-generated PR descriptions; AI has the tendency to write large, overly explicit paragraphs about every minor change that was made (which the code itself already details).
Asking an LLM to summarize the description is similarly **not** allowed.
This policy also ensures you must have a decent understanding of your own code before submitting it for review.
