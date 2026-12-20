---
aliases:
  - /en/linux/the-linux-config-that-i-needed-the-most-but-did-not-know/
date: '2026-12-18T23:20:12-06:00'
title: 'The Linux Config That I Needed the Most But I Did Not Know'
categories:
- linux
- opinion
coverImage: "images/linux-config-that-i-didnt-know-i-needed.jpg"
description: 'How to Automate Night Light Mode at Specific Times on the GNOME Desktop Environment on Linux'
keyword: ''
keywords:
- ''
authors:
- 'Eduardo Zepeda'
---

This is a short post meant as a reminder for anyone reading this. It’s about something very important—a problem we often overlook—that only takes a few lines of code to fix.

The other day I was playing around with my Android phone and managed to set it up so that the screen would switch to that night mode, which removes all blue tones—you know, to avoid that light that’s usually around at night. It always seemed very natural to me that Android would have a feature to automate the process, but the truth is, I never bothered to check if Linux had something similar. 

I was surprised to find out that Linux does indeed have such a feature, and to my surprise, at least the GNOME desktop environment allows you to set the time when your screen switches to night mode and also the time when it turns it off.

## Get rid of blue light at night in Gnome

If you're going to browse at night, be sure to avoid blue light—which is pretty easy; just click the "Night Light" button in the upper right corner. What's really worth it is having this happen automatically every day, without you needing to click the button.

To do that, just use the command I've written below. 

The command only needs to be run once; you don’t even need to use [cron job](/en/linux/program-periodic-tasks-easily-in-linux-with-cron-and-crontab/). 

``` bash
#!/usr/bin/env bash

# Enable Night Light
gsettings set org.gnome.settings-daemon.plugins.color night-light-enabled true

# Disable automatic sunset-to-sunrise schedule
gsettings set org.gnome.settings-daemon.plugins.color night-light-schedule-automatic false

# Set start time to 10:00 PM (22.0 in 24-hour decimal format)
gsettings set org.gnome.settings-daemon.plugins.color night-light-schedule-from 22.0

# Set end time to 6:00 AM (6.0 in 24-hour decimal format)
gsettings set org.gnome.settings-daemon.plugins.color night-light-schedule-to 8.0

# Optional: Set color temperature in Kelvin (default is ~2700, lower is warmer)
gsettings set org.gnome.settings-daemon.plugins.color night-light-temperature 2700
```

## How to use the night mode in KDE to reduce blue light

Go to the Menu and open:

System Settings > Display and Monitor > Night Color (or search for “Night Color” in the apps) and check “Activate Night Color” to enable KDE Plasma's built-in blue light filter on a schedule

### Set Up Night Color & Schedule

• Turn it on: Select “Activate Night Color” and tap “Apply.”
• Choose your desired color temperature: and adjust the transition if you want the changes to happen gradually rather than all at once—it doesn't really matter to me, to be honest.
• Set the schedule: Choose a schedule based on your location, using sunset and sunrise times, or set a customized schedule in setting your own prefered times.
