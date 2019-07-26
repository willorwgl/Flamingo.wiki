* Root
    * App


/login 

    * LogInNav
        * Logo
        * LogInForm
    * SignUpForm

/ 

    * HomeNav 
        * SearchBar 
        // NavLinks (Home, Profile, FindFriends, etc)
    

/ (exact) 

    * Sidebar
    * NewsFeed

/profile/:user_id

    * Profile
        * ProfileNav
   

/profile/:user_id ( exact )   

    * Intro
    * Photos
    * SidebarFriends 
    * Wall

/profile/:user_id/about

    * About
        * Overview
        * Workplace
        * Education
        * Information
    * MainFriends
    * Photos

/profile/:user_id/friends

    * MainFriends 

/profile/:user_id/photos

    * Photos


