## Content

1. [[Always use inline testing]]
1. Always parse date params
1. [[Never trust that a job will be executed immediately]]
1. [[Always cryptograph sensitive information]]
1. [[Avoid using delay]]
1. [[Be careful with logging]]

## The problem

Imagine you have a report to be executed using a limit date on the `created_at` column:

```ruby
class ReportWorker
  include Sidekiq::Worker

  def perform(until_date)
    objects = Model.where('created_at <= ?', until_date)
  end
end
```

And, someone wants to execute the report with 1.day.ago information as seen below:

```ruby
# Fri, 20 Oct 2017 19:00:00 BRST -02:00
ReportWorker.perform_async(1.day.ago)
```

As you may see, the worker is called with the correct timezone date and the following query hits the database:

```sql
SELECT "models".*
FROM "models"
WHERE (created_at <= '2017-10-20 19:00:00 -0200')
```

This looks fine at first glance, but it has a problem. The application runs on UTC-2 timezone, but the database runs on UTC. Even though the given date `2017-10-20 19:00:00 -0200` seems to be ok because it has a "timezone" set, the query will return less data than expected.

This happens because Sidekiq converts every job parameter to JSON. When the job runs it will receive the original time object in JSON string format and the report will miss 2 hours of data.

## The solution

The first thing to do is to [[always use inline testing]] so you avoid false positives in the specs. And to fix the date you must always parse date params:

```ruby
class ReportWorker
  include Sidekiq::Worker

  def perform(until_date)
    parsed_time = Time.zone.parse(until_date)
    objects = Model.where('created_at <= ?', parsed_time)
  end
end
```

By doing this the following query is generated:

```sql
SELECT "models".*
FROM "models"
WHERE (created_at <= '2017-10-20 21:00:00.000000')
```

As you may have noticed, the date is now correctly using UTC and no data will be lost.

---

Previous: [[Always use inline testing]] | Next: [[Never trust that a job will be executed immediately]]