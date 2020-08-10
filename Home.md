Welcome to the maptio wiki!

## How to "impersonate" any user
1. Login to app.maptio.com with your own credentials
2. Go to Right-click > Inspect > Applications > LocalStorage > app.maptio.com
3. The `profile` line is the piece of information that will allow us to switch user
4. Open another tab at https://auth0.com/, login and open the Users menu
5. Look for the user you want to impersonate and click on their name or email
6. Open the `Raw JSON` tab and copy the JSON data in your clipboard
7. Go back to maptio, and paste the JSON data into the `profile` line
8. Refresh 
9. You should see the picture on the top-right change to reflect changes
​
Please make sure that you don't "touch" anything, just have a look around :)
