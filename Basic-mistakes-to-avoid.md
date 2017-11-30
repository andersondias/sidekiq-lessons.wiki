## Introduction

After all these years, I've made a few stupid mistakes so many times... that's why I don't want you to run into them too.

These errors are trivial but believe me, they may hurt you badly in production. Before we continue, it's very important to review ["How Sidekiq serializes job parameters"](https://github.com/mperham/sidekiq/wiki/Best-Practices#1-make-your-job-parameters-small-and-simple).

> Long story short: Sidekiq accepts only strings, integers, floats, booleans, null, arrays, and hashes. **No symbols, dates, times, or whatever other complex objects you might think.**

With that in mind, we can move on.

## Content

1. [Always use inline testing](#always-use-inline-testing)
1. [[Always parse date params]]
1. [[Never trust that a job will be executed immediately]]
1. [[Always cryptograph sensitive information]]
1. [[Avoid using delay]]
1. [[Be careful with logging]]

### Always use inline testing

What is wrong with the following worker and its spec?

```ruby
class NamedParamsWorker
  include Sidekiq::Worker

  def perform(a:)
  end
end

class NamedParamsWorkerTest < ActiveJob::TestCase
  test "the fake truth" do
    NamedParamsWorker.new.perform(a: 1)
  end
end
```

If you execute this test everything should be fine. In fact, that's [how Sidekiq's documentation](https://github.com/mperham/sidekiq/wiki/Testing#testing-workers-directly) encourages us to test our workers. It must to be fine, right? You are dead wrong if you answer yes...

Because of this, we've run into many unexpected behaviors for our workers during QA and production. You might say the error related to named params, but the test is passing.

The root cause for such anomalous behavior is the way we test our workers. **By calling perform method directly you avoid Sidekiq's JSON dump phase and receive params as it is.**

Always prefer to use [Sidekiq's inline testing feature](https://github.com/mperham/sidekiq/wiki/Testing#testing-workers-inline) to avoid such kind of errors:

```ruby
require 'sidekiq/testing'

class NamedParamsWorkerTest < ActiveJob::TestCase
  test "the truth" do
    Sidekiq::Testing.inline! do
      NamedParamsWorker.perform_async(a: 1)
    end
  end
end
```

When you use inline testing job params are dumped to JSON and then restored to ruby simple objects. As pointed out in the beginning of this post, named params are not allowed on Sidekiq, and because of this, the test will raise the following error:

```
1) NamedParamsWorker#perform prints information
     Failure/Error:
       def perform(a:)
         puts "a: #{a}"
       end

     ArgumentError:
       wrong number of arguments (given 1, expected 0)
```

