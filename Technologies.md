This is a web-application. 
I want the application to be fast.
I want the application to be able to store and be used 10 / 20 years.
With 1 note a day, it will be 20 (years) * 360 (days) * 1 note to store and index = 7200 notes

I want the application to be installed fast, to be easy to maintain, and to require low resources. 

I don't need to be able to scale horizontally since the application is for a personal use (or a family use), and is simple and light.

 - **Frontend:** 
    - `CycleJS`, because I like this lib and I want to learn it more. I think this is a good Idea to go full FRP.
    - No CSS framework
    - `CSS Grid`
    - `Jest` with snapshots
    - `JS`, because I don't like TS
 - **Backend:** 
    - `NodeJS`:  seems the easiest to make updates and fulfills the low resources consumption requirement.
    - `CycleJS`: because FRP
    - `Jest` with snapshots
    - A plus would be SSR
 - **Database:**
    - **?????**
    - Fulltext search support
    - 4 resources (?) : note, dailynotes, contacts, categories
- **Docker:**
    - Easy to update
    - Easy to install

With this stack I also want the user to be able to update the application by using one of this commands : 
 - `docker pull <image>`: I would like to have only one image for the whole application
 - `git pull --rebase && yarn`: I would like the application to be able to run without customisation and from the git repository

That's why the database question is important there.