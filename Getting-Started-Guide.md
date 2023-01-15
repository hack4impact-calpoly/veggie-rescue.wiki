Make sure that you have VSCode, git, and Node installed. If not, see the[ Developer Bootcamp Setup](https://www.notion.so/Developer-Bootcamp-Setup-dfe6f56f2e384d809cfd1b8053edb47d)

Open up a terminal and navigate to the directory you want this project to be in. Run
``` git clone https://github.com/hack4impact-calpoly/veggie-rescue.git ```

This will create a copy of our GitHub repository in the desired location.

## Running frontend
1. Make sure you're in the frontend directory using `cd frontend`
2. Make sure all packages are up to date with `npm i --legacy-peer-deps`
3. run `npm run start`

## Running backend
1. Make sure you're in the backend directory using `cd backend`
2. Make sure all packages are up to date with `npm i`
3. Create a file named `.env` in this directory. Ask your tech lead to send you the contents of this file on Slack if they haven't already. 
4. run `npm start dev`

You should now be able to view the app on `localhost:3000`

## Creating a Driver Account
1. Ask your tech lead for the admin credentials or look in the Slack.
2. Log into the admin account on `localhost:3000/Admin`. We ask that you don't make any changes to this page other than adding yourself as a driver. 
3. Click the 'Volunteers' section
4. Create a new volunteer with your name and a pin of your choice.
5. Now, if you navigate to `localhost:3000` you can log in as a driver with your pin. 

Now you can familiarize yourself with both the Admin and Driver side of our application. If you spot a bug or something doesn't seem to be working correctly, please **[CREATE A BUG REPORT](https://github.com/hack4impact-calpoly/veggie-rescue/issues/new/choose)** 

If you have any issues during set up do your best to troubleshoot; copying and pasting the error message into Google works pretty well a lot of the time. But if you're unsure or become stuck on something don't hesitate to reach out to your tech leads!! 