* Root
    * App


/login AuthRoute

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
            * WorkplaceForm 
        * Education
            * EducationForm
        * Information
            * InformationForm
    * MainFriends
    * Photos

/profile/:user_id/friends

    * MainFriends 

/profile/:user_id/photos

    * Photos


