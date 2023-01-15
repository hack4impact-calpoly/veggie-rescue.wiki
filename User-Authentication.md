# User Auth Implementation

I think we should use:

For the backend

[bcryptjs](https://www.npmjs.com/package/bcryptjs) → [DOCS](https://openbase.com/js/bcryptjs/documentation)

[jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) → [DOCS](https://jwt.io/)

For the frontend

axios → [DOCS](https://axios-http.com/docs/intro)

[react-tostify](https://www.npmjs.com/package/react-toastify) → [DOCS](https://openbase.com/js/react-toastify/documentation)

Redux-Toolkit / context api for state management

We would create two unprotected endpoints for authentication (registration) api/users and (logins) api/users/login    

When a driver is created by an admin in the admin page a new driver is registered and added to mongoDB database and the password is hashed using bcrypt

When a driver uses their password to login to driver page, that password is compared to hashed passwords on backend, if a user exists then a jsonwebtoken is returned with the user object.  (and stored in serviceWorker/localStorage to keep us logged in) From there we can insert protective middleware into all other routes which will only allow the data to be accessed if the jsonwebtoken is valid.

We can use axios for API calls, react-toastify for error messaging, and either redux-toolkit or the context API for state management.  Redux-toolkit is a little more complicated than context API but might provide more flexibility if set up correctly.

Lastly, I will do a little more research and experimentation but we can probably get away with making just one set of register/login endpoints for admins and drivers.

Here is an image of a login api call 

![Untitled](https://user-images.githubusercontent.com/42879773/212567033-47e725cd-2b1c-49c3-8c9d-35427bf3674e.png)

Here is an image of a registration api call

![Untitled-2](https://user-images.githubusercontent.com/42879773/212567025-1d9b3dc2-c6c3-4801-b25d-70652e7ddb46.png)

And an example of a future endpoint which uses the given token to validate a user and return data we might need.  This is an example of a protected route.  The token is passed in the header.

![Untitled-3](https://user-images.githubusercontent.com/42879773/212567041-909026fc-6c68-438e-a22f-aa39e2e896fe.png)
