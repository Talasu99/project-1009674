# project-1009674
  Game of Life Simulator - Introduction to Programming Project
  Student: Talasu Eser, Student Code:1009674
## Project Description
  First of all, it is not a game or a competition; it is just a simulation. Users create an account and log in to the website with their username and password. When they log in, they see a lot of empty cells.They start by clicking on the cells they want to make them alive.After creating the pattern they want, they click the Play button to start the simulation.They observe how the cells move and change according to simple neighbor rules. The simulation runs until the user clicks the Stop button. They can also save the created pattern if they want, so they can see and load their patterns again when they return to the website later.
## Database Design
  I am going to use 3 database tables so the website does not lose any information.
 users: id, username, hash
 categories: id, name
 patterns: id, user_id, category_id, name, grid_data, grid_size, created_at
## Planned Routes
 /- Main simulator page where users see the empty grid.
 /dashboard- Users will see the patterns they saved here.
 /register- New users will create an account.
 /login-Users will sign in with their password.
 /logout-Users will exit their account.
 /simulator-Users will draw and run the simulation.
 /load/<id>-Users will open a saved pattern on the grid.
 /edit/<id>-Users will rename their saved pattern.
 /delete/<id>-Users will remove a saved pattern.
  
## Page Sketches
  When users enter the website, they are going to see the empty grid. There are going to   be Play/Stop buttons and a Zoom button. At the top menu, there are going to be Log in,    Simulator, and Dashboard choices. Registered users can enter their own account by    clicking Log in, go back to the simulator by clicking Simulator, and go to their personal page to see the patterns they saved by clicking Dashboard. They are also going to see a   Log out button after they log in.





