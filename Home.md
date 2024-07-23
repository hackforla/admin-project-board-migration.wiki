Welcome to the admin-project-board-migration wiki!

### Cards to Copy
1. Check to see if there are cards on the board by using this filter on the project board
   ```
   is:card
   ```
   if yes, do this section
1. [Create migration issue](https://github.com/hackforla/product-management/wiki/GitHub-Project-Board-Migration-Issue)
1. Add it to 2.01 in the Resources section of your issue 
1. Copy Cards
1. Delete Cards

### Multiple Boards Migration
1. Add labels to repo that match board names
1. Add labels to issues
1. Define column names (all columns from all boards)
1. Add column names to the board that will be migrated
1. Migrate board with most open issues
1. Move other open issue to the new board, mapping them to their columns
1. Make a view for each of the former project boards
1. Change automation temporarily to done, and move all closed issues to the new board, change back automation
1. Delete the classic boards

### Single Board Migration
1. Migrate board
1. After migrating the old board is closed, delete the classic board

### Issues not on Board
1. Go to issues tab and add all issues that are not on the new project board, to the board, in the new issue approval column



### Customize (optional)
1. Add role views

### Close out Migration
1. Make sure the new repo is linked to the new project board and the open roles board
1. Make sure all old project boards are deleted
1. Make sure there are no issues that are not on the project board
1. Add the Migration issue to their board, in the in progress column.
1. Check team's wiki to see if they have any remaining activities (such as updating their wiki)
   1. If no open activities, close the migration issue
   1. If yes open activities, add details to the action items or in a comment and move issue to questions column