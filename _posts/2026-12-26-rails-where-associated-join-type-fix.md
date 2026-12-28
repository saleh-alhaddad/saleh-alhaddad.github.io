---
layout: post
title: "How I fixed where.associated in Rails"
date: 2026-12-26
categories: rails
description: "ActiveRecord's where.associated replaced a LEFT OUTER JOIN you had already written with an INNER JOIN. When that changes your results, when it does not, and the fix in PR #51078."
---

ActiveRecord's `where.associated` keeps only the records that have a given association. It joins the association, then checks that its primary key is not null. The problem was the join: it always added an INNER JOIN, even when the query already had a LEFT OUTER JOIN on that same association.

## What it looked like

```ruby
Post.left_joins(:author).where.associated(:author)
```

Before the fix, the `left_joins` was dropped from the SQL:

```sql
SELECT "posts".* FROM "posts"
INNER JOIN "authors" ON "authors"."id" = "posts"."author_id"
WHERE "authors"."id" IS NOT NULL
```

After the fix, the join you wrote stays:

```sql
SELECT "posts".* FROM "posts"
LEFT OUTER JOIN "authors" ON "authors"."id" = "posts"."author_id"
WHERE "authors"."id" IS NOT NULL
```

## Does it change the results?

For that query, no. `IS NOT NULL` already removes posts without an author, so both versions return the same rows. What changes is that the SQL matches the code.

It does matter once another condition can match rows without the association:

```ruby
Post.left_joins(:author).where.associated(:author)
    .or(Post.left_joins(:author).where(featured: true))
```

This asks for posts that have an author, or are featured. Take two posts: one with an author, and a featured one without. On Rails 7.1.3 the query returns only the first. The INNER JOIN removes the featured post before the `WHERE` clause is checked, with no error and no warning. On Rails 7.2.0 it returns both.

## The fix

Before adding a join, `associated` now checks whether the scope already joins that association:

```ruby
unless @scope.joins_values.include?(reflection.name) ||
       @scope.left_outer_joins_values.include?(reflection.name)
  @scope.joins!(association)
end
```

If it does, the existing join is kept. If not, `where.associated` adds an INNER JOIN as it always has, so queries without an explicit join behave the same.

The pull request is [PR #51078](https://github.com/rails/rails/pull/51078), merged into Rails in February 2024.
