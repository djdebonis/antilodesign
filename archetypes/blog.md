---
title: "{{ replace .File.ContentBaseName "-" " " | strings.FirstUpper }}"
date: {{ .Date }}
draft: true   # Change to false when the post is ready to publish.
author: "David J DeBonis"   # Role and bio come from data/authors.yaml.
description: "One or two sentences that tell a reader what they will get."
summary: "The same idea, for the card on the Journal page."
categories:
  - "Marketing"   # Used so far: Marketing, Design, Search, Websites
tags:
  - "first tag"
image: ""      # Featured image: 3:2, 1800x1200 is ideal, at least 1200px wide. Example: images/my-cover.jpg
imageAlt: ""   # What the featured image shows.
toc: false     # true adds an "In this guide" menu. Good for long posts.
# Every block below is optional: delete, repeat or reorder them.
# When you have a photo, save it in assets/images/ and swap the image-slot line for:
# {{< figure src="images/my-photo.jpg" alt="What it shows" caption="Optional caption" >}}
---

Open with the reader's problem, or a moment you remember. Two or three sentences. This paragraph gets the large first letter.

Say who the post is for and why it matters to them.

{{< callout title="In short" >}}
- The first thing they will learn
- The second thing
- The third thing
{{< /callout >}}

## Start with the story or the problem

Tell what happened, or what you keep seeing. Keep paragraphs to three or four sentences.

{{< image-slot "A real photo from the story" >}}

Say what you noticed, and what it has to do with the reader.

{{< pullquote >}}Move your strongest sentence here. Take it out of the paragraph, so nobody reads it twice.{{< /pullquote >}}

Carry on from that thought.

## Show the difference

Set up the example in a sentence or two.

{{< compare "Before|What people usually write or do." "After|What works better, in the same number of words." >}}

Explain why the second one works.

## Back it up

Say where the numbers come from, with a link to the source. Delete the chart or the stats if you don't have real numbers.

{{< bars "Name what the chart measures" "First thing|10" "Second thing|25" >}}

{{< stats "00%|What this number means" "0 → 00|What changed" >}}

Say what the numbers don't show.

## What to do next

{{< image-slot "A screenshot or photo of the finished result" >}}

1. The first step.
2. The second step.
3. The third step.

{{< callout title="Try this today" >}}
One small thing the reader can do in ten minutes.
{{< /callout >}}

## Close the loop

Return to the opening. Then invite one next step: [tell us what you're working on](/contact/).
