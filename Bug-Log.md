# Found
- UserLogs - edit weight
  - **How to recreate error:**
      1. Select first vehicle
      2. Choose “Leave it” for current weight
      3. Create new log and enter weight (I think pick up)
      4. Go to view logs
      5. Edit weight from 3 digit to 2 digit (10)
- Automatic sign out
  - Need to implement some sort of back up feature in case a driver forgets to sign out at the end of a shift.  Maybe it is a back-end trigger which signs out all users and writes any logs they have in vehicle object.
- admin page - adding/editing data for manage data's refresh all go to vehicle section
  - Fix: we want it to say on its own page with the new changes
- clicking going back on nav bar for 3rd page goes to first page not 2nd page
- driver use logs page back button CSS
- admin side needs routing clean
  - we have one page that has 2 sections, header and content
  - content is routed to data screen/logs screen based on whats selected (only this part reloads

# Fixing
- Add slight scaling effect to buttons
  - I think a nice scaling effect (like on numpad for login) would be nice for buttons in the app so user knows they have clicked something.
- Add back button to driver-side weight transfer component
- Remove blue / green lines from text input areas in driver side app.
- Specifically on Pickup / Delivery buttons as well as filter text area and 
  - Produce type.  
  - In the create log section of app.
  - There are probably some in admin side well but haven’t looked yet.
- driver dashboard page needs responsive screen handling for phone (text gets cut off)
  - acceptable not but ideal if we have time to fix (media query or change from px to rem/%, etc or use tailwind’s responsive screen handling methods)

# Fixed
- Admin page isn't connected to backend
  - At least for recipients and donors, otherwise vehicles and drivers look connected but my backend isn’t letting me see it (is anyone else having this issue)
  - Rachel
- Admin Login- "Welcome Undefined"
  - I logged in with a new account I registered on postman, with a name field = “Sophia”, but it gave an undefined message and ‘!’ warning for Name fields on the page and toast