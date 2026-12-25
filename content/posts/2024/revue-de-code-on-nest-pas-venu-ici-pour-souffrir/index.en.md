---
author: Antoine Rey
categories:
  - conference
date: "2024-05-03T13:15:02+00:00"
toc: true
thumbnail: logo/logo-devoxx-france.png
featureImage: word-image-2356-1.jpeg
usePageBundles: true
summary: |-
  Conference: [Devoxx France 2024](https://www.devoxx.fr/)<br>
  YouTube video: [https://www.youtube.com/watch?v=KeM1cjKiMr4](https://www.youtube.com/watch?v=KeM1cjKiMr4)<br>
  Date: April 18, 2024<br>Speakers: [Pauline Rambaud](https://twitter.com/@pauinegu) and [Anne-Laure de Boissieu](https://twitter.com/AnneLaure2B)
  (Bedrock Streaming)<br>
  Format: Conference talk (45 min)

  Pauline and Anne-Laure had already given this talk several times at various meetups and conferences,
  but they reworked it especially for Devoxx France. What an honor!

  To show the audience that a comment left in a **code review** can lead to **confusion**, our two speakers open their show
  with **a Pull Request** on the git repo of their reveal.js slides: a simple emoticon.
  Misinterpreted, it introduces a **communication bias**.

  ## What is code review?

  Anne-Laure and Pauline, both Go developers, remind us that **code review is an integral part of a developer's job**.
  It consists of examining code written by another developer in order to improve its quality, detect bugs and make sure coding standards are followed.
  There are different types of review. In this talk, they focus on reviews centered on the delta of code written to fix a bug or implement a feature.

  ![Anne-Laure and Pauline presenting code review best practices](/2024/05/revue-de-code-on-nest-pas-venu-ici-pour-souffrir/word-image-2356-1.jpeg)
tags:
  - craft
  - devoxx
title: Code review, we are not here to suffer!
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2024/05/code-review-we-are-not-here-to-suffer/

---

Conference: [Devoxx France 2024](https://www.devoxx.fr/)  
YouTube video: [https://www.youtube.com/watch?v=KeM1cjKiMr4](https://www.youtube.com/watch?v=KeM1cjKiMr4)  
Date: April 18, 2024  
Speakers: [Pauline Rambaud](https://twitter.com/@pauinegu)
and [Anne-Laure de Boissieu](https://twitter.com/AnneLaure2B) (Bedrock Streaming)  
Format: Conference talk (45 min)

Pauline and Anne-Laure had already given this talk several times at various meetups and conferences,
but they reworked it especially for Devoxx France. What an honor!

To show the audience that a comment left in a **code review** can lead to **confusion**,
our two speakers open their show with **a Pull Request** on the git repo of their reveal.js slides:
a simple emoticon. Misinterpreted, it introduces a **communication bias**.

## What is code review?

Anne-Laure and Pauline, both Go developers, remind us that **code review is an integral part of a developer's job**.
It consists of examining code written by another developer in order to improve its quality, detect bugs
and make sure coding standards are followed. There are different types of review.
In this talk, they focus on reviews centered on the delta of code written to fix a bug or implement a feature.

## Benefits of a code review

- Achieve better **code quality**
- Find and **fix bugs** as early as possible
- **Share** **knowledge**
- **Share** **responsibility**: if there is a bug, it is the team's fault, not the dev's
- **Keep learning**: we learn from others and help the team grow

There are other formats besides asynchronous reviews via Pull Requests: **mob programming**, **pair programming**,
or even no code review at all. It is up to each team to choose.

## No apparent reason to suffer?

In contrast with all these benefits, reviews can nevertheless make authors and reviewers suffer because of
**misunderstandings** and **clumsy wording**. In some situations, comments and feedback pile up,
and we end up overwhelmed and unable to address them.

## More effective best practices

Some categories of comments add little value and could be detected and written by robots.
Formatting errors are a glaring example. Using a **tool** such as a **linter** and a **formatter** saves
human reviewers time. Likewise, obvious code defects and common anti-patterns
can be detected automatically by static code analysis tools such as **SonarLint**. These tools can be
**integrated** **into the** **CI**.

Another good practice: provide **documentation** for newcomers. Useful for
**onboarding**, it should explain the practices in use on the project or in the company.

## Pull Request template

Creating a **template for Pull Requests** (PRs) makes it easier to create a change request
and give reviewers some context. GitHub and GitLab both offer this feature. It lets developers ask
themselves the key questions needed to scope their PR properly. The template can include the questions
from the [Five W's](https://en.wikipedia.org/wiki/Five_Ws) as well as a reference to the implemented User Story (e.g. a Jira link).

![Example of a Pull Request template: Why, How, User Story, Staging, How to test and Todos](image.png)

## PR Definition of Done

Before submitting a Pull Request, a good practice is to go through **the PR Definition of Done checklist**.
Here are a few examples of points to check:

- Unit tests written
- Code functionally tested by hand through the UI
- Clean code, free of TODOs and commented-out code
- ...

Checking all these points will save reviewers time and help you anticipate possible feedback.

## Definition of Reviewed

Following the same principle, a code reviewer can use a checklist:

- I only comment when needed (and not just for fun)
- I send all my feedback in one go ("batch comment" feature)
- I check that the code is tested
- I test it once on a tenant

To dig deeper into the subject, see my
post [Java code review checklist](/en/2015/08/java-code-and-architecture-review-checklist/).

## Conventional comments

**Some comments are open to interpretation**: "This isn't clear", "Why did you do it like
that?", "Oh my Gosh", "Trash", "I wouldn't have done it like that"...  
Using **emojis** does not always make them easier to interpret. For example, from one generation to the next,
some emojis do not have the same meaning.

**Comments phrased as questions** can be read in several ways. Take "Why did you do it like that?":
there is no way to tell whether it is a genuine question aimed at making progress or mockery.

To guard against these misunderstandings, it seems necessary to **standardize code review comments**
by using, for example, the [**Conventional Comments**](https://conventionalcomments.org/) approach, heavily inspired
by [Conventional Commits](https://www.conventionalcommits.org/).  
Conventional Comments suggests **formatting your review comments** as follows:

```text
<label> [decorations]: <subject>

[discussion]
```

**Decorations** and **discussions** are **optional**.

Using **labels** lets you state your intent:

| Label          | Description |
|----------------|-------------|
| **praise**     | **Praise** highlights something positive. Try to leave at least one of these comments per code review. Do not leave false praise (which can actually be damaging). Aim to be **sincere**. No sarcasm allowed. |
| **nitpick**    | Nitpicks are **trivial change requests**. They should not be blocking. |
| **suggestion** | Suggestions **propose improvements**. It is important to be **explicit** and **clear** about what is being suggested and **why** it is an improvement. Consider using the blocking or non-blocking decorations to better communicate your intent. |
| **issue**      | **Issues** highlight **malfunctions** in the code under review. **Blocking** by nature, they can directly affect the feature being implemented or introduce a regression elsewhere. It is strongly recommended to pair an issue with a suggested fix. If you are not sure whether an issue exists, ask a question to clarify the situation. |
| **question**   | **Questions** are appropriate if you have a **potential concern** about the code, even if it is not clear whether it is a real problem. Asking the author to **clarify certain points** or to **investigate** further can lead to a quick resolution. |
| **thought**    | **Thoughts** represent **ideas** that came up while reviewing the code. These comments **do not block** the progress of the Pull Request. However, they can be extremely valuable because they **can lead to more focused initiatives** or **mentoring** opportunities. |
| **chore**      | **Chores** are **simple tasks** that **must be done** before the Pull Request can be "officially" accepted. These comments usually refer to a standard process. Try to provide a link to the process description so that the author knows how to resolve the chore. |

Pauline and Anne-Laure encourage us to pick a **subset** of these labels and even to **customize** them.
For example, they use **applause** instead of **praise**. They do not use thought or chore,
but use 2 other labels provided by Conventional Comments: **todo** and **typo**.
To standardize reviews and make life easier for newcomers, they provide their teams with a
**markdown** file listing the labels and their associated emojis:  
![Code review labels with their emojis: applause, nitpick, suggestion, issue, question, todo and typo](word-image-2356-2.png)

![Markdown source of the code review labels and their emojis](word-image-2356-3.jpeg)

**Conventional review comments** help reduce the suffering thanks to:

- Easier understanding
- Better readability thanks to the labels
- Fewer wrong impressions about the tone used
- Less wasted time

They help avoid this kind of useless comment: "We could be more efficient"

To avoid spamming the Pull Request when the same typo is found several times, Anne-Laure
and Pauline recommend creating a single comment that references all the lines where the error appears.

To wrap up on PR comments, here are a few good practices:

- Mentoring pays off: it helps devs improve and the team will reap the rewards
- Leaving actionable comments makes everyone more efficient
- Combine similar comments
- Use "We" rather than "You"
- Replace "We must" with "We could"

Every large organization has its own code review rules. Google, for example,
publishes its own on GitHub: [Google Engineering Practices Documentation](https://google.github.io/eng-practices/).

## Attitude above all

In the "hard to act on" category of comments, we find:

- "I've already told you twice not to do it like that"
- "This is not very elegant"
- "Yuck"

These unhelpful comments raise the question of the attitude a reviewer should adopt.

A kind and constructive attitude is a prerequisite for asynchronous communication.  
Theorized in 1971 by Gerald Weinberg, [**egoless programming**](https://en.wikipedia.org/wiki/Egoless_programming) is still relevant today.
It aims to keep the impact of our ego as low as possible. We minimize personal factors and offer respectful criticism.

Some of Gerald Weinberg's key principles:

- Understand and accept that you will make mistakes. That is how you learn. Treat others as you would like to be treated.
- **You are not your code**. Detaching yourself from your code makes it possible to accept criticism of it.
- Do not rewrite someone else's code without consulting them: you will not be helping the dev who wrote it,
  and it is very frustrating to see your code rewritten.
- Treat people with respect, consideration and patience. Otherwise, people may stop giving
  feedback and not dare to speak up.
- Fight for what you believe in, but accept defeat gracefully. When your solution / proposal is
  rejected by the team, do not take offense. Tell yourself that your solution was good, but that the team decided to
  go with another one. Egoless does not mean having no ego.
- **Criticize the code, not the people**

## Key takeaways

- Try to let our ego control us less
- Let's show empathy
- We produce the best things as a group

In some teams, nobody does code reviews. Code review is a muscle. You have to train it and
put it to work. So go for it and practice!

Beginners may not always know how to go about it, especially when they have to review
code written by more senior developers. To help them, you must absolutely avoid rewriting the code for them, leave
more constructive comments and show empathy (we have all been juniors).

Practices to try:

- Organize a shadowing session: it shows how the tech lead gives PR feedback
- Run a mob programming session around reviews
- Suggest a method and break the work down together
- Explain and discuss together
- Accept the time spent reviewing

After all these recommendations, will you conclude that you can no longer say anything in a review? Well,
no! **Negative feedback** is necessary to:

- Improve code quality
- Ensure its maintainability
- Prevent the risk of bugs

When no label is attached to a comment, you may wonder whether that comment will be actionable.
Perhaps it has no reason to exist, at least not in writing.
In case of **conflict**, let's talk about it somewhere other than in a PR. A PR must not be the place for conflict management.

**Let's not keep suffering.** When a dev is suffering, they are often not the only one. It is necessary to talk about it
with other devs.
Improving code review is above all about asking ourselves questions and improving the team.
