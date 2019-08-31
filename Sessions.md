## SESSION INFO

```jsx
app.post('/login', passport.authenticate('local', {
    successRedirect: '/profile',
    failureRedirect: '/login'
}));
```
install `npm install passport-local` because I used a local\
strategy database, this might need to be diff on server-side