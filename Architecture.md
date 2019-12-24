# Basic Concepts
## Introduction

The application is a standard ionic v4 application, which utilizes an integration to our firebase database and the health app/ fit app data of the mobile device. \
For reference we use a lot of tutorials that we used to implement features.
* Navigation:

## Project Structure
The project mainly uses pages and services, which you will find in the corresponding folders "pages" and "services". In case you want to create a new page or service please create it directly in the right folder: \
`ionic g page pages/yourpagename` for pages and `ionic g service services/yourservicename` for services. \
\
Once you have created a new paage the standard routing path will be added to the app-routing.module.ts file. Please cut the path out of their and insert it into the right place at the right level, what will be sown later.
\
The application itself is layered. Depending on which layer you are different pages are used to show the UI. The layering looks like the following:
* Registration
* Terms of Use
* Login
  * Menu
    * Dashboard
    * Rewards
    * Newsfeed
    * Leaderboard
    * Progress
      * Detail
    * Add Activity
      * Detail
    * Information
      * Detail
      * Single

The first level covers all pages that are needed for the login and registration process of the application. Once the user is loged-in, he gets forwarded to the menu page. \
\
The menu page itself does not contain much UI coding, but is neither less very important. Here we implement on the one hand the side menu and on the other hand configure also all navigation routes which can be called through the menu or the tab bar. The menu itself than opens upon navigation to the next layer which shows the actual content. \
\
On the next layer you can find the content pages. You can different them into 2 groups. The first one is the pages which are called through the side menu (Rewards, Newsfeed, Leaderboard) and the second one are the pages which are called via the tab bar (Progress, Add Activity, Information). \
The first group is implemented as a normal page and you should not struggle with it. The second group though is a bit trickier. Since the tab bar has to be implemented to those pages are again layered. On the top level the only coding that is done is the implementation of the tab bar itself and the routing. The content that you will see on the UI is implemented in the respective detail page, which is called as a default route for from the upper level.

## Navigation
will follow soon
