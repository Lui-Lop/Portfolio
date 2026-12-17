---
title: "Development"
date: "2026-11-18T10:00:00-03:00"
tags: ["Portfolio","CSC","324","CS"]
title-images: []
ending-images: []
author: "Luis"
draft: false
weight: 2
table-of-contents: true
toc-auto-numbering: true
---

## Development
### Medium-Scale Abstraction
Along with the help of Claude I made an interface called AppData that has two implementations, allowing menu, ratings, and profle screen code talk to this interface and this interface to either supabase or our fake db based on the global value we slect for either the fake or real data. The fake db implementation can thus run tests without an actual server and similar tests are run against the real version runs based on a local version of the supabase db through docker containers so we can compare the real and fake one without actually changing anything in supabase either with the local version allowing us to actually make sure our SQL queries work. This fake version doesn't cover everything yet like the reviews, live ratings, or search item but we can easily expand on it to cover these features as well.

### Medium-Scale Architecture
We utilize a client server architectural pattern, which means we have our database which stores user info and reviews and is separated from the app that requests data from the database. where the user has access to data by sending specefic requests for menu data to the server being hosted by Supabase, and only data table entries associated with their specefic user ID/session token if not the general menu. This results in us utilizing SQL calls to supabase for whenever the user requests new data thorugh calls from our home screen, review viewer, and review lookup that get called when our flutter code calls on it. Our libraries are mostly standard libraries for the actual functionality of the app along with supabase_flutter to work with supabase and shared_preferences that is meant to hold store login session info when the app is closed. There are two token that are given to the client by supabase once they sign in, with the session itself is stored on the app. One of the two tokens, the acccess token, confirms your session as long as you have it, but the token only lasts for 60 minutes, which is why the client also is given a refresh token since this token gets sent to supabase and gives the client both a new access token and refresh token. This access token is also what is used to ensure the client only can access rows in the database associated with the user the client logged in under.

![Homescreen prototype](/images/MsADgrm.png)