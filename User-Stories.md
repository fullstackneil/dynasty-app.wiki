# Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   * When I'm on the /signup page:
     * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the sign-up form:
     * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
     * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

# 1. League Management

### Creating a League
* As a logged-in user, I want to be able to create a new league.
* When I'm on the `/new-league` page:
  * I can specify the league name, draft type (e.g., snake, auction), scoring system, and the number of teams.
* So that I can start a new league where I can invite my friends to compete.

### Viewing Leagues
* As a logged-in user, I want to be able to view all the leagues I am part of.
* When I'm on the `/leagues` page:
  * I can view a list of all my leagues, including detailed league settings and standings.
* So that I can easily keep track of my participation and performance across multiple leagues.
* As a logged-in user, I want to view the specific details of a league.
* When I'm on the `/leagues/:id` page:
  * I can see detailed league settings, standings, and team information.
* So that I can monitor the progress and dynamics of the league I am competing in.

### Updating a League
* As a league commissioner, I want to be able to update league settings.
* When I'm on the `/leagues/:id/edit` page:
  * I can change settings such as scoring rules, draft time, or team limits, and rename the league or update its description.
* So that the league can adapt to changing preferences or circumstances.

### Deleting a League
* As a league commissioner, I want to be able to delete the league.
* When I'm on the `/leagues/:id` page:
  * I can click "Delete" to permanently remove the league, along with all associated teams and players.
* So that I can eliminate the league if it becomes inactive or is no longer needed.

# 2. Team Management

### Creating a Team
* As a logged-in user, I want to be able to create a new team within a league.
* When I'm on the `/leagues/:id/new-team` page:
  *  I can choose a team name and logo, and participate in the draft to select players.
* So that I can actively participate in the league and compete with others.

### Viewing Teams
* As a logged-in user, I want to be able to view my team’s roster and performance.
* When I'm on the `/leagues/:id/teams/:team_id` page:
  * I can see my team’s roster, player stats, and overall performance in the league standings.
* So that I can monitor my team’s progress and make informed decisions.

### Updating a Team
* As a logged-in user, I want to be able to update my team’s lineup and make roster changes.
* When I'm on the `/leagues/:id/teams/:team_id/edit` page:
  * I can update my lineup, make trades, or pick up/drop players from the waiver wire.
* So that I can adjust my strategy and optimize my team’s performance throughout the season.

### Deleting a Team
* As a logged-in user, I want to be able to leave a league and delete or deactivate my team.
* When I'm on the `/leagues/:id/teams/:team_id` page:
  * I can click "Leave League" to delete my team or mark it as inactive, depending on the league settings.
* So that I can exit a league if I no longer want to participate.

# 3. Player Management

### Creating a Player
* As a league commissioner, I want to be able to add new players to the league’s player pool.
* When I'm on the `/leagues/:id/players/new` page:
  * I can manually add players who aren't in the API database.
* So that all relevant players are accessible for drafting and managing within the league.

### Viewing Players
* As a logged-in user, I want to be able to view detailed player profiles.
* When I'm on the `/leagues/:id/players/:player_id` page:
  * I can see stats, team affiliation, and recent performance for each player.
* So that I can make informed decisions during the draft and throughout the season.

### Updating a Player
* As a league commissioner, I want to be able to update player information.
* When I'm on the `/leagues/:id/players/:player_id/edit` page:
  * I can update details such as injury status or team affiliation.
* So that the player data remains accurate and up-to-date for all users.

### Deleting a Player
* As a league commissioner, I want to be able to remove players from the player pool.
* When I'm on the `/leagues/:id/players/:player_id` page:
  * I can click "Delete" to remove a player from the pool, for example, if they retire mid-season.
* So that the league’s player pool remains current and relevant.

