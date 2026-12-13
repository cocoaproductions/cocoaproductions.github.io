---
layout: post
title: "Caffeine++ 3.2 (Sleep Ready)"
date: 2026-12-13T8:2:45+0000
---

### Ten years in the making

It took me ten years to build the Caffeine++ 1.0 I always wanted. I released it yesterday as version 3.2.

The version number is 3.2, but don't let that make you think it's a small update. That's from our GitHub.

<a href="/images/caffeine-merge.png"><img src="/images/caffeine-merge.png" alt="GitHub pull request for Caffeine++ 3.2" width="560" style="display: block; max-width: 100%; height: auto; margin: 0 auto;"></a>

The reason this update took me some time is that I wanted to tackle multiple goals at once:

### Sleep Ready

I focused this update on sleep health and longevity. I want to motivate people to drink coffee as early as possible. That's what I do myself. Last year I realised how important sleep is and how taking your sleep seriously can have an impact on longevity. Caffeine is a crucial part of it, as it can disrupt sleep. I found a [study published in the journal *Sleep*](https://academic.oup.com/sleep/article/48/4/zsae230/7815486) and used its findings to inform the Caffeine++ Sleep Ready™ algorithm. It creates a fine-tuned threshold based on your personal body weight. 

Sleep Ready demanded a new chart. The blue line marks the estimated caffeine level below which you may find it easier to fall asleep. That’s the core of my app.

<img src="/images/sleep-ready-chart.png" alt="Caffeine++ Sleep Ready chart showing caffeine levels over time" width="302" height="235" style="display: block; max-width: 100%; height: auto; margin: 0 auto;">

- Red line: current time
- Blue line: estimated individual caffeine threshold
- The curve: caffeine dissolving (half-life)

### Every drink, checked by hand

I added a basic US menu. I can't trust this to AI, so I had to verify each drink and portion by hand. The built-in database is quite small, but it can be extended by a human. In addition, I double-checked each UK drink. As I live in the UK, the app basically has every drink I've ever tried in London. Thanks to the new portions system, it's easier to verify correctness.

### Why French?

I do like spending time with my family. It's something I appreciate more and more. Working on my apps used to be my number one priority. It's not any more. I realised that spending quality time with family makes me a better creator, as I can focus on things which matter. Not technology, not code — a human connection. We spent time in France on several occasions. This year I am also reading Apple: The First 50 Years by David Pogue, and I learned about one very charismatic Apple executive — Jean-Louis Gassée, who headed Apple’s products division and later became CEO of Be. I just loved reading about this guy. This motivated me to add French localisation to Caffeine++. Even though Xcode makes it SO MUCH easier than in the past, it is still additional work for me, and I don't know whether it was worth my time. If you know French and are reading this, do help me out with the translation. I'd be very pleased.

Finally, I revised the data model so that real-life portions can be represented perfectly in the app's database, with no conversions necessary. I think of it as the nutrition label on every package, with the amount of liquid added. I call them "portions", and each drink can have an unlimited number of portions. In addition, I made the built-in database read-only, so I can ship updates without worrying about data migrations.

### We judge a book by its cover

One of the three original principles in [Apple's Marketing Philosophy](/images/apple-marketing-philosophy.jpg) is *Impute*. It means the brown app icon needed a change. I'm no designer, but for the first time in ten years, I've drawn an app icon I'm happy to ship. Zero AI.

<table style="width: 100%; max-width: 320px; margin: 1em auto; table-layout: fixed; text-align: center; border-spacing: 12px 8px;">
  <thead>
    <tr>
      <th scope="col">Before</th>
      <th scope="col">After</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="/images/app-icon-2.0.png" alt="Caffeine++ 2.0 app icon" width="128" height="128" style="display: block; max-width: 100%; height: auto; margin: 0 auto; border-radius: 22.4%; corner-shape: squircle;"></td>
      <td><img src="/images/app-icon-3.2.png" alt="Caffeine++ 3.2 app icon" width="128" height="128" style="display: block; max-width: 100%; height: auto; margin: 0 auto; border-radius: 22.4%; corner-shape: squircle;"></td>
    </tr>
  </tbody>
</table>

### What's new in 3.2

- Sleep Ready™ chart and coaching tips, based on research published in *Sleep*
- Log with just one tap, just like Caffeine++ Classic
- Introduced a Fixed Time option for Reliable Reminders
- Improved app interface for data accuracy, ease of use, and good looks
- French translation added. Nous aimons la France!
- Added some American drinks
- Basic iPhone Duo support

App Store Link: <https://apps.apple.com/us/app/caffeine/id1594448346>
  
  
Ten years ago, I wanted to build an app that would tell me how much caffeine I'd consumed. Today, I'm rather more interested in when I can go to bed.

Funny how priorities change.

Until next time,  
— Boris
