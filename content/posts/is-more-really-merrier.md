---
title: "The More, The Merrier (Until You Have to Review More Than Forty Files)"
date: "2026-12-01"
description: "Why the classic saying breaks down without context, and how Go's context.Context explains the hidden cost of 'more.'"
tags:
  - go
  - open-source
  - thoughts
draft: false
unlisted: false
---

## The Beginning

People love throwing around the phrase "the more, the merrier." For a hangout or a party, sure. More people usually means better energy. More snacks, more laughs, more of the good stuff. But outside of casual get-togethers, I don't think that saying holds up on its own. Without context, "more" isn't merrier. It's just heavier. It's a backpack that keeps getting stuffed until you're the one who has to carry it.

I was reminded of this recently while reviewing pull requests. When a PR touches a single file, I can skim the diff, follow the logic, and get it merged in a minute. Sometimes I even smile at how tidy it was. Then I opened one where more than forty files were changed. I remember scrolling through the file list, then scrolling again, then scrolling a third time like the list might have the decency to end. That wasn't just forty-something times the reading. It meant holding state across packages in my head, tracing side effects like they were threads in a sweater, and quietly hoping nothing broke in a corner I hadn't looked at yet. More inputs didn't make the review merrier. They changed the whole nature of the work, and honestly, they changed my mood too.

I have also been the person who let a branch grow too large. It usually wasn't laziness. It was momentum, or anxiety, or not wanting to ask for help, or telling myself I would split it up later and then never finding the right moment. A big PR is not a moral failure. It is a signal. Sometimes it means the author needs context, a second pair of eyes, or permission to stop and make the change smaller.

## Modeling the Idiom in Go

If "the more, the merrier" were a function in Go, the naive version assumes that passing more items into a variadic slice automatically produces a better result, with zero awareness of limits, deadlines, or how tired the person on the other end might be:

```go
package main

import "fmt"

// The naive assumption: more inputs always equal more joy.
func theMoreTheMerrier(inputs ...string) string {
	return fmt.Sprintf("Processed %d items: everything is great!", len(inputs))
}
```

That signature lies, and it lies with a grin. It pretends resources are infinite. It pretends attention doesn't run out, that patience is a renewable resource, that you can keep pouring until the cup overflows and nobody has to clean it up. When you actually have to process those inputs, whether it's network requests, database rows, or forty-plus modified files in a PR, you can't ignore the environment you're running in. And you can't ignore the human running in it either.

In Go, whenever a function deals with real-world work, we pass `ctx context.Context` as the first parameter. It gives the caller a way to set boundaries, enforce timeouts, and signal when enough is enough:

```go
package main

import (
	"context"
	"fmt"
)

// Reality: "more" only works when bounded by context.
func theMoreTheMerrierWithContext(ctx context.Context, inputs ...string) (string, error) {
	processed := 0
	for _, item := range inputs {
		select {
		case <-ctx.Done():
			return "", fmt.Errorf("stopped at %d/%d items: %w", processed, len(inputs), ctx.Err())
		default:
			// Simulate actual cognitive or system work per item
			_ = item
			processed++
		}
	}
	return fmt.Sprintf("Safely handled %d items within limits", processed), nil
}
```

The beautiful thing about `ctx` is that it's not a punishment. It's permission. It's the difference between "you must finish all of this" and "do what you can, and it's okay to stop when the clock says so." That's a much kinder contract than the naive one, for services and for people.

## Context Is a Required Parameter

Whether I'm writing backend code or deciding how much to take on in a day, the rule is the same: scale without context breaks things. A party without a guest limit becomes a fire hazard. A sprint without a scope becomes a slog. A review without a size limit becomes a small act of endurance.

## My Take on the matter

So I'm tweaking the saying. "The more, the merrier" is fine as a casual vibe. It's a way to invite people in, to say yes more often, to be generous with your time and your table. But in real life, just like in Go, `context.Context` shouldn't be optional. It needs to be the very first parameter, the thing you reach for before you reach for "more."

The merrier part isn't the "more." It's the context that makes the "more" survivable, and ideally, enjoyable. A smaller PR with a clear description is a kindness. A review that says "this is too much for one pass, can we split it?" is also a kindness. Boundaries are not rejection. They are how we keep showing up for each other without burning out.

So yes, invite more people to the party. But check the room, check the time, and check on the person carrying the tray. The more, the merrier, with **context**.