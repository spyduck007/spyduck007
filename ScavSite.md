# ScavSite

Around 2,000 students at my school use ScavSite for our scavenger hunt. Students compete by grade, so when you solve a challenge, you can see what it did for your whole class on the live leaderboard.

I started the project and worked on it with another developer. I used AI coding tools along the way. Most of my time went into the parts students see during the hunt.

### Finding the next challenge

Some challenges open at a set time. Others only unlock once you've solved an earlier one. I worked on the controls that let students collapse entire categories as they move through the hunt. I also worked on scheduled releases and the cooldown between attempts.

### Keeping score

The leaderboard combines solves and score adjustments for each grade. I worked on how often the page checks for updates so students can follow the standings without reloading it. On the server, Django uses database transactions and row locks to handle submissions that arrive at the same time.

### Running the hunt

Organizers can schedule challenges, check solve counts and see how participation changes during the event. I worked on those analytics as well as the student interface.

The source code and school deployment are private.

[Back to my profile](https://github.com/spyduck007)
