# Comments:

__Samuel__: I’m gonna write this in markdown and check off things if we figure it out (or more likely I was overthinking something and we decide it’s a non-issue HA!)

__Travis Hawley__: This is all great stuff; I’m stoked you’re thinking through the problem deeply.  I think you’re right about the security.  It’s sort of just a way to note who is using the app (not only for tracking product but in the the next iteration after we complete MVP a way of tracking hours based on punch in/punch out.)  I think initially we proceed just getting the flow working and then we implement authentication.  (Unless Sophia finds someone feels confident in implementing it right off the bat and thinks we can knock it out;  that React tutorial I linked when we first started the club does a great walk through of it if any one wants access to those videos, I already own them).  It shouldn’t be too difficult, just another learning curve thing so I was thinking just take it step by step.

__Travis Hawley__: Edge cases:  Agreed that there are quite a few weird edge cases we’re going to face and this is definitely one of them.  That was why I was thinking about the feature that allows drivers to push product to another vehicle.  I have been thinking about the data base and was considering the vehicles containing a running weight...  if a driver doesn’t balance out at the end of the night the weight will persist in the vehicle.  (unattached to the user)  Then in the morning, if a new driver gets in they will be notified of the extra weight and they will have to make a decision of what to do with it.  Either they deliver it somewhere, OR maybe someone transfers it to another vehicle.  In that case it would be accounted for.  We just need to make sure that specifically in the mornings and at night at the end of the shift; the data is synced with the database. Which I’m not really sure how to do.

# General:

- [ ]  I don’t know exactly how the website will work, but is security something we need to worry about? My thinking is that if it's some public domain that the volunteers access via their phones or tablets, and they need to enter in a 4 digit pin, that leaves it pretty open to a brute force pin? I know there is no reason that someone would want to do this, but you never know how bored someone might be haha.
    - [ ]  Maybe there is something that can be set up (at the end of this project of course!), where when the volunteer arrives they are sent some secure website that can only be accessed via the link they clicked? Maybe it's an AWS thing idk.

# Edge Cases:

- [ ]  Talking to Sophia she mentioned that sometimes the volunteers will leave things overnight, so do we need to take that into account when the data is pushed around between the website and the central database?