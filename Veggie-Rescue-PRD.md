# Veggie Rescue PRD

# 🍅 Organization Description

Veggie Rescue collects fresh fruits, vegetables and prepared food from local farms, farmers markets, backyards and businesses, then delivers this food directly to nonprofit recipient organizations and schools feeding community members in need.  They currently have a fleet of 4 vehicles; an 18 foot box truck, a 14 foot box truck a refrigerated van and a Honda element.  There are 3 full time drivers and 1 back up driver.  

### Problem Statement

Veggie Rescue depends on accurate tracking of lbs of produce transported from donor to recipient by way of their fleet of vehicles.  Exact documentation of this information is necessary for donor’s tax returns and for grant writing to continue funding the non-profit.  It is also necessary for Veggie Rescue to concretely document their driver’s time clocking.  Currently hours logged, and lbs donated on each delivery are tallied and balanced by the drivers on sheets of paper.  These sheets are manually input into their database by another individual.  These manual processes leave room for many inaccuracies in the data.  Our goal is to simplify and automate this process.

### Pain

Summary of the high level pain, followed by the specific pain points below.

- Driver’s are losing their delivery records
    
    Impact: Not as much of an issue for drivers, but pain point for administrators trying to balance data
    
    Mitigation: Currently this is an accountability issue
    
- There are inaccuracies in the math when reconciling delivery lbs
    
    Impact: This leads to issues when reconciling data and maintaining an accurate database
    
- There is too much time being spent inputting and parsing through data
    
    Impact: Issues when inputting data, inaccuracy, time wasted
    
- There are multiple names for donation centers leading to issues which aggregating data
    
    Impact: Leads to multiple nodes for the same location; this is an inconvenience
    
- It is often difficult to read the driver’s handwriting
    
    Impact: Difficult for admins to enter data into database
    
- Inaccurate time tracking for drivers
    
    Impact: Waste of time trying to track down and consolidate hours
    

# Success Metrics

- [ ]  Eliminate manual processes for Veggie Rescue and ‘automate the boring stuff’
    - [ ]  Maintain balanced record of payload weight before and after delivery
    - [ ]  Log driver’s hours as well as vehicle driven
    - [ ]  Simplify process of entering various locations
- [ ]  The product for drivers will become the bookends for their work day; the user flow will be simple and sensible and will abstract any unnecessary information.
- [ ]  Consistent updating of data with back end; circumvent issues with limited WIFI by storing on device until designated batch uploading time.
- [ ]  Administrators have protected access to edit drivers as well as CRUD operations on data used by app

---

# 👩‍🎤 USERS

[[User Personas](https://www.notion.so/17a11129808d4ce5ad5e4c58018e2505)](https://www.notion.so/17a11129808d4ce5ad5e4c58018e2505)

[[User Stories](https://www.notion.so/81996298190d43e99472f64dfd165474)](https://www.notion.so/81996298190d43e99472f64dfd165474)

## 👩‍💻 Implementation (MVP)

[[Features - DRIVER IPAD APP 1](https://www.notion.so/1148e306d8504195862edbdda746104e)](https://www.notion.so/1148e306d8504195862edbdda746104e)

[[Features - ADMIN WEB APP 1](https://www.notion.so/faae9d39866c4fa19799eb6f06654393)](https://www.notion.so/faae9d39866c4fa19799eb6f06654393)

[[App Flow Concept #1](https://www.notion.so/App-Flow-Concept-1-73f97ffa32f34c90a000f1cd4b236e79)](https://www.notion.so/App-Flow-Concept-1-73f97ffa32f34c90a000f1cd4b236e79)

## 👨🏽‍🔧User Journey  ****

**User #1: Eddy a driver at Veggie Rescue**

Age: 36 - 46

Education: High School degree

Context: **Eddy** has a great job working for Veggie Rescue.  Every morning he gets up and drives to the Veggie Rescue HQ where he is given his first donation delivery of the day.  He is told he will be driving the 14 Foot Box truck and making the first pickup at a local farm which supplies a few Farmer’s Markets in Santa Barbara County.  He hops into the vehicle and as it is warming up, grabs a clip board under the driver’s seat which has a piece of paper on it.  He jots down his name for clocking in.  He sets his GPS coordinates for the farm and zooms off.  When he arrives he realizes that there is still produce in the vehicle from the previous night.  He weighs the truck with this data and puts a question mark on his paper which asks where the delivery came from.  He then picks up 4 pallets of corn from the Farm... weighs it and then shoots off to a miniature pony farm where the corn is being donated.  He drops the pallets off and then jumps back in the truck.  He had forgotten to weigh the truck before they unloaded everything so he makes up a number and calculates the difference from the first payload and this in his head.  He jots it down as well as what he thinks the ranch is called.  He shoves the clipboard under the seat, stepping on and crumpling the paper in the process.  He heads back to the Veggie Rescue headquarters.  When he arrives he is anxious to get home and forgets to write down his log out time.  He also forgets to weigh the vehicle for the evening.  On his drive back home he blasts AC/DC and thinks about how much he hates doing mental math and having to write on paper.  He wishes he had some sort of tablet app which took care of all the messy details for him.

Goal: Find a solution for **Eddy** which eliminates having to log everything down on paper and automates the boring stuff for him.

## User Journey Map

[[Eddy 's Journey 1](https://www.notion.so/440ab0cee6d54357bce3eea028a1942a)](https://www.notion.so/440ab0cee6d54357bce3eea028a1942a)

## 👩🏾‍💻User Journey  ****

**User #1: Marta an administrator at Veggie Rescue**

Age: 40 - 50

Education: Bachelors Degree

Context: Marta loves working for Veggie Rescue.  She spends most of her time writing grants, communicating with vendors, and promoting and growing the non-profit.  Once every two weeks she is handed a stack of crumpled up papers which have been collected from Veggie Rescue’s fleet of vehicles.  She then has to meticulously input all of this data into Veggie Rescue’s database.  She finds herself getting very frustrated because a few of the driver’s have very sloppy handwriting.  Another driver has a very bad habit of forgetting to put the final vehicle weight at the end of the day as well as his clock-out time.  Also, as she inputs the data into the database she often finds that the weights which were supposed to balance are off and she has to “fib” the numbers a little bit.  Her last frustration is that there are about 10 names for each location the drivers visit.  She wishes everyone had just one name for each location.  She wishes she had some sort of solution where this info was automatically entered into the database.

Goal: Find a solution for Marta/

## User Journey Map  ****

[[Marta 's Journey 2](https://www.notion.so/55248eb2d66e42f28e56f0fc71e75771)](https://www.notion.so/55248eb2d66e42f28e56f0fc71e75771)

---

# 🏗️ DESIGN AND ENGINEERING 🖍️

### Tech spec

[[Tech Spec](https://www.notion.so/Tech-Spec-f7d9fbe7ae4f4f37ac4f59b0c4ba1173)](https://www.notion.so/Tech-Spec-f7d9fbe7ae4f4f37ac4f59b0c4ba1173)

### Mocks / Design

[https://www.figma.com/embed?embed_host=notion&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FkyLwtYfyCsRiV2baLVhizB%2FVeggie-Rescue-UI%3Fnode-id%3D0%253A1](https://www.figma.com/embed?embed_host=notion&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FkyLwtYfyCsRiV2baLVhizB%2FVeggie-Rescue-UI%3Fnode-id%3D0%253A1)

[]()

# 🤦‍♀️ Risks

Creating and interfacing two distinct versions of the app... admin and mobile

Dealing with uploading of data; possible solution: collect data at certain time in evening when vehicles are at “home base” where there is guaranteed WIFI.

Interfacing with Veggie Rescue’s current data base.  Do we build one on top of the existing or use theirs as our back end?

How to allow reasonable amount of editing of data for drivers without convoluted app.

How much can we abstract away without causing problems; for instance, could driver log in and app knows it is first log in of day, so it automatically clocks them in and knows they are at HQ?

How to allow complete manipulation of data for Admin without risks to entirety of data.

# 🤷‍♀️ Open Questions

List any outstanding questions