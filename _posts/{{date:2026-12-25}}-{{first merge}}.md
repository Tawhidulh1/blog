---
title: "{{First merge}}"
description: I got my first merge on github
date: "{{date:2026-12-25}} {{time:21:14:00}}"
categories: []
tags: []
share: true
filename: "{{date:2026-12-25}}-{{first merge}}"
repo:
  owner: Tawhidulh1
  repo: blog
  branch: main
path: _posts
---

I got my first merge today. PR [#18151](https://github.com/JabRef/jabref/pull/18151)

The text for one of the guis for  [Jabref](https://github.com/JabRef/JabRef) were hard to see due to a light background color contrast. I had to figure out a way to make it more visible. 

Initially, I tried to darken the background color. This worked for most of the themes, especially the regular text font-color. But the issue remained for the markdown-links. 

I tried using the derive() method from javafx, which takes a color token and a percent value, and it shifts the brightness from the HSB color (Hue, Saturation, Brightness) and updates it by the percent value, positive for increasing (lightening) and negative for decreasing (darkening). 

This didn't solve the problem from ALL themes. 
I had some dumb ideas from here (such as making the color for the link similar to that of the text, color-fg-default I believe), it came out ugly.

I later learned of the ladder() method, which takes 2 color tokens (lets say a and b) and a stop percentage. Pretty much it checks if the color a is less than or equal to the stop, the color returned becomes color b. Usually it's not a single stop but like:
 
```
 ladder (a, colorA stopA, colorB stopB); 
```

I also needed to figure out how to get the styling for the markdown texts for the chatbubble alone because it was not defined in the styling. I just defined it under the existing markdown-link and other markdown stylings. But prefixed with .chat-bubble:user or .chat-bubble:ai or even .chat-bubble.

After experimenting with nesting ladder and derive (ladder(... derive ..., ... derive ...)) with the background color and url colors. I got a semi-working solution that was accepted by the maintainer. 

This shouldn't have taken me so long (I took about a week in total). I learned about PR's, git branches, the contribution guide/setting up the developer environment for that project, and overall how to communicate, contribute, and learn to solve problems in an unfammiliar codebase. 