---
title: "Advanced Competencies"
date: "2026-11-18T10:00:00-03:00"
draft: false
weight: 1
---

# Advanced Competencies

## Development
### Linting
Flutter comes with a linter already a part of the default setup of any flutter project with it's rules under analysis_options.yaml though I made changes so strings require single quotes unless the string has a single quote and that child properties are sorted last are both info instead of warnings or alerts since they are more about style than actually catching errors I think it's important we view them and make changes if needed but not so much they fail our CI. I also added discarded_futures to ensure that any future fails that the error is caught earlier and prevents it from disappearing. Another rule, cancel_subscriptions, was added to ensure that if a StreamSubscription that is being stored doesn't set the state of a widget that is no longer being used. Close_sinks is another urle that was added to prevent a controller from using up resources if it wasn't closed but gets discarded. Prefer_final_locals was also added to prevent variables from being made that don't actually get updated so people mark them as final instead of a variable, and makes ure you don't accidentally try to update them. Always_declare_return_types is another rule added to just make it easier for people who read code to understand since even if flutter can tell people looking at the code might not be able to easily, this one is set to info level since it is more stylistic but not as potentially fatal.

## Verification
### Testing Technologies

## Design
### Acessible Design
I did a slight overhaul on the UI elements of our entire app, this incluedes the font sizes and color schemes used throughout it. With 4 options for font sizes small, medium (defualt), large and XLarge since the user could be accessing our app on several different sized devices and have varying degrees of ability to read text it was important that this option was avaialble since the default text size for Flutter was 14px which doesn't always meet the requirements for the general user anyway. The font changes are scalable so every option scales font across the app equally and the added small option is also just a handy result to give user more options. The color schemes are another need for accessible design since I recognized that the light mode default text color and widget color were very similar, I ran an image through https://webaim.org/resources/contrastchecker/ and found that it didn't meet all the standards either and so I added Flutter's builtin in color contrast option, a dark mode, and a dark mode color contrast option. I then double checked that the new color contrast options did meeet the standard though I let the default dark and light version remain with some issues so we can maintain the original design of the app while adding accesible features. AFter running it through the WAVE Evaluation Tool extension it seems like we generally get an AIM score of 10 with 2 alerts, 1 feautre, 8 ARIA, it appears that depending on how the browser loads though we might get 2 errors and 1 contrast issue but I couldn't replicate it and the errors have to do with tagging missing so somehow the way we compile things may meess up some of the build int accessibility feature from Flutter, it'd be worth testing this further to ensure it is completely accessible all the time.

## Engineering
### Quality