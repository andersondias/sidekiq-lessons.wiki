## Content

1. [[Always use inline testing]]
1. [[Always parse date params]]
1. [[Never trust that a job will be executed immediately]]
1. [[Always cryptograph sensitive information]]
1. [[Avoid using delay]]
1. [[Be careful with logging]]

## Introduction

After all these years, I've made a few stupid mistakes so many times... that's why I don't want you to run into them too.

These errors are trivial but believe me, they may hurt you badly in production. Before we continue, it's very important to review ["How Sidekiq serializes job parameters"](https://github.com/mperham/sidekiq/wiki/Best-Practices#1-make-your-job-parameters-small-and-simple).

> Long story short: Sidekiq accepts only strings, integers, floats, booleans, null, arrays, and hashes. **No symbols, dates, times, or whatever other complex objects you might think.**

With that in mind, we can move on.

---

Next: [[Always use inline testing]]