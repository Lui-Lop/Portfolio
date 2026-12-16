---
title: "Verification"
date: "2026-11-18T10:00:00-03:00"
draft: false
weight: 4
---

## Verification
### Testing strategies
I was required to test the code for lib/auth since this is where the core componentns of logging in/creating an accoutn are housed. With most of the tests being of two types, unit tests that test the functionality of the what we made in lib/auth that utilizes dart logic and widget tests which are focused on the the widgets that coem from the Flutter SDK that tests the UI tools used by us from their widget system. Flutter has a built in way to test coverage which can be filtered for specefic directories, after running it for this directory that is meant for signup everything but the supabase_auth_service.dart has 100% coverage the reason this one didn't get complete coverage is due to the difficulty in testing the calls being made in this file. Since it is making requests to supabase short of mkaing a a client open and run tests or simulating supabase in some manner without doing so it is not possible to test without creating an intermediate tool to do so.

![Homescreen prototype](/images/TstCv.png)

### Testing Infrastructure
By utitlizing the VSCode testing extension all our tests are easily able to be run at the same time with one click, with the added benefit that it displays each tests state and based on how our test library is set up we can run tests for just the code we are working on to make the process faster during development. This was especially helpful earlier on in the development of our app and when we made major changes the week after Thanksgiving break since we worried less about the tests other people were working on fixing and could focus on our own work but it also made sure that during the merging process itself we could more easily triangulate what issues arose even if no code conflicts occured cause if the logic isn't behaving after a merge but tests are being failed a deeper issue is still present and we know where. The CI I wrote along with Claude also means that these tests on top of first running flutter pub get to get the packageages specefied by the .yaml files and flutter analyze which runs a static analyzer over our project. I ran into a bug when scaling the UI font size in order to make the text more legible, since the widgets were created before accesibiilty was in mind they didn't have a way to fit the new larger text options, some of the tests we added were specefically made to test this as a result since it was easier to check the different sizes and if they overflow before running our app. This also allowed me to find the issues overflow issues I overlooked originally too when I searched by hand.

![Homescreen prototype](/images/CI.png)
![Homescreen prototype](/images/Tsts.png)