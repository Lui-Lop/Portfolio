---
title: "Advanced Competencies"
date: "2026-11-18T10:00:00-03:00"
draft: false
weight: 1
---

# Advanced Competencies

## Development
### Linting

## Verification
### Testing Technologies

## Design
### Acessible Design
I did a slight overhaul on the UI elements of our entire app, this incluedes the font sizes and color schemes used throughout it. With 4 options for font sizes small, medium (defualt), large and XLarge since the user could be accessing our app on several different sized devices and have varying degrees of ability to read text it was important that this option was avaialble since the default text size for Flutter was 14px which doesn't always meet the requirements for the general user anyway. The font changes are scalable so every option scales font across the app equally and the added small option is also just a handy result to give user more options. The color schemes are another need for accessible design since I recognized that the light mode default text color and widget color were very similar, I ran an image through https://webaim.org/resources/contrastchecker/ and found that it didn't meet all the standards either and so I added Flutter's builtin in color contrast option, a dark mode, and a dark mode color contrast option. I then double checked that the new color contrast options did meeet the standard though I let the default dark and light version remain with some issues so we can maintain the original design of the app while adding accesible features. AFter running it through the WAVE Evaluation Tool extension it seems like we generally get an AIM score of 10 with 2 alerts, 1 feautre, 8 ARIA, it appears that depending on how the browser loads though we might get 2 errors and 1 contrast issue but I couldn't replicate it and the errors have to do with tagging missing so somehow the way we compile things may meess up some of the build int accessibility feature from Flutter, it'd be worth testing this further to ensure it is completely accessible all the time.

## Engineering
### Quality