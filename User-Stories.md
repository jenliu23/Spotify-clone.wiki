# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Playlists

### Create Playlists

* As a logged in user, I want to be able to create new Playlists.
  * When I'm on the `/new-playlist` page:
    * I can create and submit a new playlist.
      * The newly created playlist will be shared with other users.

### Viewing Playlists

* As a logged in _or_ logged out user, I want to be able to view a selection of the playlists.
  * When I'm on the `/playlists` page:
    * I can view the five most recently created playlists.

* As a logged in _or_ logged out user, I want to be able to view a specific playlist and its associated songs.
  * When I'm on the `/playlists/:id` page:
    * I can view the content of the playlist, as well as the associated songs.

### Updating Playlists

* As a logged in user, I want to be able to edit my Playlists by clicking an Edit button associated with the Playlist anywhere that Playlist appears.
  * When I'm on the `/playlists`, `/playlists/:id`, or `/users/:id/playlists` pages:
    * I can click "Edit" to make permanent changes to Playlists I have posted.
      * So that I can fix any errors I make in my Playlists.

### Deleting Playlists

* As a logged in user, I want to be able to delete my Playlists by clicking a Delete button associated with the playlist anywhere that playlists appears.
  * When I'm on the `/playlists`, `/playlists/:id`, or `/users/:id/playlists` pages:
    * I can click "Delete" to permanently delete a playlist I have added.

## Song

### Upload

* As a logged in user, I want to be able to upload new song.
  * When I'm on the `/new-song` page:
    * I can upload and submit new song.
      * The newly uploaded song will be shared with other users.

### View/Listen

* As a logged in _or_ logged out user, I want to be able to view a selection of the songs.
  * When I'm on the `/songs` page:
    * I can view all songs(can only play the song when logged-in).

* As a logged in _or_ logged out user, I want to be able to view a specific song.
  * When I'm on the `/songs/:id` page:
    * I can view the information of the song.

### Update

* As a logged in user, I want to be able to edit my song by clicking an Edit button associated with the song anywhere that song appears.
  * When I'm on the `/songs`, `/songs/:id`, or `/users/:id/songs` pages:
    * I can click "Edit" to make permanent changes to songs I have posted.
      * So that I can fix any errors I make in my songs.

### Delete

* As a logged in user, I want to be able to delete my songs by clicking a Delete button.
  * When I'm on the `/songs`, `/songs/:id`, or `/users/:id/songs` pages:
    * I can click "Delete" to permanently delete a song I have uploaded.


## Albums

### ......