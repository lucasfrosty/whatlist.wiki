For security reasons, this application doesn't publish it's keys and sensitive data on Github. So, in order to use data that can't be public we use a lib called [dotenv](https://github.com/motdotla/dotenv).

His usage is pretty simple (got from dotenv's doc):
## Usage
Create a ``.env`` file in the root directory of your project. Add environment-specific variables on new lines in the form of NAME=VALUE. For example:
```dosini
DB_HOST=localhost
DB_USER=root
DB_PASS=s1mpl3
```
That's it.  
``process.env`` now has the keys and values you defined in your ``.env`` file.
```js
const db = require('db')
db.connect({
  host: process.env.DB_HOST,
  username: process.env.DB_USER,
  password: process.env.DB_PASS
})
```


In your project we're using this ``.env`` file
```dosini
REACT_APP_TMDB_API_KEY="Your TMDB Key" 
REACT_APP_FIREBASE_API_KEY="Your Firebase API KEY"
REACT_APP_FIREBASE_AUTH_DOMAIN="Your Firebase AUTH domain"
REACT_APP_FIREBASE_DATABASE_URL="Your Firebase Database URL"
REACT_APP_FIREBASE_STORAGEBUCKET="Your Firebase storage bucket"
REACT_APP_FIREBASE_PROJECT_ID="Your Firebase project ID"
REACT_APP_FIREBASE_MESSAGING_SENDER_ID="Your Firebase messaging sender ID"
```
ps: the ``REACT_APP_`` prefix is important, if you don't use it will not work
<br/>
### But how do it get this data?
- To get the TMDB_API_KEY see the [tmdb docs](https://developers.themoviedb.org/3).
- To get the Firebase Data, go to the [Firebase console](https://console.firebase.google.com/) and:
1. Create a project
2. Follow the gif:
![Firebase console gif](https://github.com/lucasfrosty/whatlist/blob/master/src/assets/firebase.gif)
3. Put the data from the config (on the gif above) on the ``.env`` file.

And done!!


