---
title: "Competencies"
date: "2026-11-18T10:00:00-03:00"
tags: ["Portfolio","CSC","324","CS"]
title-images: []
ending-images: []
author: "Luis"
draft: false
table-of-contents: true
toc-auto-numbering: true
---
# Required Competencies

## Development
### Medium-Scale Abstraction

### Medium-Scale Architecture
We utilize a client server architectural pattern, which means we have our database which stores user info and reviews and is separated from the app that requests data from the database. where the user has access to data by sending specefic requests for menu data to the server being hosted by Supabase, and only data table entries associated with their specefic user ID/session token if not the general menu. This results in us utilizing SQL calls to supabase for whenever the user requests new data thorugh calls from our home screen, review viewer, and review lookup that get called when our flutter code calls on it. Our libraries are mostly standard libraries for the actual functionality of the app along with supabase_flutter to work with supabase and shared_preferences that is meant to hold store login session info when the app is closed. There are two token that are given to the client by supabase once they sign in, with the session itself is stored on the app. One of the two tokens, the acccess token, confirms your session as long as you have it, but the token only lasts for 60 minutes, which is why the client also is given a refresh token since this token gets sent to supabase and gives the client both a new access token and refresh token. This access token is also what is used to ensure the client only can access rows in the database associated with the user the client logged in under.

![Homescreen prototype](/images/MsADgrm.png)

## Verification
### Testing strategies
I was required to test the code for lib/auth since this is where the core componentns of logging in/creating an accoutn are housed. With most of the tests being of two types, unit tests that test the functionality of the what we made in lib/auth that utilizes dart logic and widget tests which are focused on the the widgets that coem from the Flutter SDK that tests the UI tools used by us from their widget system. Flutter has a built in way to test coverage which can be filtered for specefic directories, after running it for this directory that is meant for signup everything but the supabase_auth_service.dart has 100% coverage the reason this one didn't get complete coverage is due to the difficulty in testing the calls being made in this file. Since it is making requests to supabase short of mkaing a a client open and run tests or simulating supabase in some manner without doing so it is not possible to test without creating an intermediate tool to do so.

![Homescreen prototype](/images/TstCv.png)

### Testing Infrastructure
By utitlizing the VSCode testing extension all our tests are easily able to be run at the same time with one click, with the added benefit that it displays each tests state and based on how our test library is set up we can run tests for just the code we are working on to make the process faster during development. This was especially helpful earlier on in the development of our app and when we made major changes the week after Thanksgiving break since we worried less about the tests other people were working on fixing and could focus on our own work but it also made sure that during the merging process itself we could more easily triangulate what issues arose even if no code conflicts occured cause if the logic isn't behaving after a merge but tests are being failed a deeper issue is still present and we know where. The CI I wrote along with Claude also means that these tests on top of first running flutter pub get to get the packageages specefied by the .yaml files and flutter analyze which runs a static analyzer over our project.

![Homescreen prototype](/images/CI.png)
![Homescreen prototype](/images/Tsts.png)

## Design
### Needfinding
We interviewed one person each, we found out that some things we wanted we could potentially do without for early on development, primarily adding recipes, photos uploaded by students, and text reviews over just a number. They would be beneficial but the focus is to make dhall a better experience not necessarily social aspect, though people use rating apps to also see what stuff they're friends are up to so it would help promote user engagment. We want logging in to be clear and also want to probably prompt users when we add written reviews about what they should write about. Filtering reviews by recency and potentially allowing you to like reviews to promote good ones from being seen easily will make it easier for students to know trends and recent changes.

![Homescreen prototype](/images/ItvQs.png)

### Ideation
We did a mixture of stream of consciousness, worst idea, and talking to someone outside of our group to generate ideas. We found out that it would be beneficial to have averages for both dishes and stations, being completely anonymous probably wasn't good if we wanted a following page too, favoriting stuff to be notified would be nice, adding nutrition info on top of ratings helps people who just look for food, allow recipe/food tips could help with making dhall a better experience too, and that ensuring it's a grinnell student would be good to prevent bot/spam. We ended up deciding the absolutely required features are allowing ratings per item, viewing other meals/dates menus, and allowing the user to lookup items.

![Homescreen prototype](/images/BrnStm.png)

### Prototyping
The questions we intended on answering with our prototypes are: How easy and inutitive is it to review or log an item? How easy and intuititve is it to find the information you want? Does each page on the app show what you would expect that page to do? I focused on the second question "How easy and intuititve is it to find the information you want?" by making a paper prototype of our homescreen where all the days dishes would be, where you can switch dates and meal times, and where you can see the reviews for each station and inspect. It was designed to be interactive so anything that you can click on I created the submenus and updates on the menu on sticky notes or on a seperate "screen" to show you moving onto another screen so people could interact with it like it was a functioining version and I did the "thinking" of the app. I found that people still really wanted a way to a way to add photos to the dishes and would appreciate it even without reviewing, they also would still desire to add tips to many sections or as separate area to allow users to give other students advice on combos/hacks, and there was a desire to make nutrition easier to acces since it was behind a few clicks with a separate view or section for it potentially being beneficial.

![Homescreen prototype](/images/HmSn.jpg)
![Homescreen prototype](/images/StnSn.jpg)
![Homescreen prototype](/images/StnSnIf.jpg)
![Homescreen prototype](/images/HmSnSb.jpg)
![Homescreen prototype](/images/ItmVw.jpg)

### Evaluation

## Engineering
### Infrastructure


### Self-learning
My tech tutorial was about Flutter which is a UI SDK using the dart langauge thorugh this I was able to make the loggin and session persistence handles thorugh our app, setting up a series of files that work with one another to verify valid credentials for signup, querry to Supabase database and email authentication in order for Supabase to create the valid rows for a Grinnell College student account, including using a valid grinnell email, secure password, and username that is not taken. Supabase is then tasked with creating two keys for the user that refelct their session, a current key that validates a user as being signed in, and a timeout key that is used once the current key times out and is generate again once switched to the current key. It seems convenient to use this and it works well with the UI elements of flutter since the library to interact between Supabase and Flutter already exists and handles log-in, sign-up, sign-out, checking username, checking sign-in status, and throwing errors but not all of the errors thrown are valuable or easy to read for users so I still had to make custom error messages for some so users understood what was wrong.

### Process
We utilized standup meeting as well as the github project board a lot. The standup meetings helped us check in quickly despite our schedules not working well with one another which was the most important thing for us especially when leading up to major milestones like MVP and presentations since it was the best way for us to get together and check in with one another. The github project board has helped us out a lto too since it not only allows us to easily arrange the work we are doing ourselves and prioritize what we need to do ut it serves as a good way to check and view the progress of one another's work. Github also is setup to utilize CI which makes it helpful for us when making pull requests to main, since we don't have to manually check the tests for someone else's requests. We've not been the best consistently with all of these but the project board and standup meetings have been the most consistently used since it is fairly straightforward. The CI was the harder part since for a while it wasn't working and we weren't knowlwedgable enough about CI's to really understand why and paired iwth that our pull requests got forced when we should've allowed others to review them more thoroughly.

### Collaboration 


# Advanced Competencies