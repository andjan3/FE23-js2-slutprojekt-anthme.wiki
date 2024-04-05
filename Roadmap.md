## Front end
- 📁 Src
  - Index.html
  - main.ts: Initializes the application by setting up the router and importing necessary styles.
  - router.ts : Router handles all url path and displays corresponding page. Uses the Navigo library for routing functionality.
  - 📁 CSS
    - style.css (Imports all other CSS-files that is located in 'CSS'-folder.)
  - 📁 img
    - all images
  - 📁 Modules
    - api.ts: API sends User, Post, Comment, Category, Cookie requests to our Backend.
    - 📁 pages: Contains all pages that are responsible for rendering the site. 
      - 📁 components: Contains all reusable components utilized across the different pages. This can include headers, footers, nav etc.    
        - 📁 templates: Contains templates for various parts of the website. Each file consists of HTML strings of different components.
  - 📁 utilities: includes all helper functions and tools supporting various aspects of the website.
     
        

   

## Back end  
- 📁 Src  
  - index.ts: Initializes the application by starting the server.
  - server.ts: Declares all middleware, routes and afterware.
  - 📁 db: Manages the database-related functionality and stores data in JSON format. Also contains types used to define the structure of data stored in 
       the database.
  - 📁 modules  
    - apiRouter.ts: routes all endpoints.  
    - CustomError.ts: Creates and manage custom errors with specific HTTP status codes and messages.
    - dataAccess.ts: handles all reading and writing to database  
    - utils.ts: Contains utility functions for common operations such as array manipulation and error handling. 
    - 📁 middleware: handles all validation of requests, adds short userinfo to request, adds timestamp to request.  
        
     - 📁 requestHandlers: This folder contains separate modules for handling requests related to categories, comments, cookies, posts, and users.



## 


