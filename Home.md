# Project Wiki
A quick and dirty wiki to keep track of basic thoughts in a familiar format. I'm using this format for general notes and thoughts as opposed to the Ideas methods in Aha because there seems to be a lot of overhead to many of those components.

# Flask and lack of CSS
I opted to try and use Python for this assignment, and Flask in particular, as I knew it was incredibly lightweight and we had used it in other projects I was involved with before. Of course, flask is REALLY light weight, and the lack of any HTML formatting was something that I wasn't able to address in the time I had. Tossing a front-end component library on top of things probably wouldn't be hard, but it was a rabbit hole I didn't have time for in this test.

On the plus side I got to re-familiarize myself with Python a bit. I ultimately thought it wasn't a bad choice because I thought python would be a useful language to be more familiar with if I were to interact with the developers more.

# Aha Comments
* Initial Setup - Played around with releases, features, and Goals. A lot of power here that I'm not going to use much. Lots of potential for longer term projects and coordination, but not too worried about these for this test. I can see a lot more use of this with larger teams and coordinating overall goals. Very leery of the Release tool, as it doesn't seem to integrate well into a CI/CD pipeline very well, and I'd always advocate to automating that as much as robotically possible.
* Time Tracking - enabled Aha time tracking and logging
* Custom Fields - No initial calls for a custom field. By using Features as Stories, it seems to cover most cases.
* Story Generation - The first stories I created (all under Features) I played around with Requirements, which seemed like it was just adding a basic todo list to everything. The only problem was that there was a reasonable amount of effort required to be create the Requirements, as well as process work on them. Seeing as there wasn't a huge need for a massive checklist, especially for my early stories, I opted to not use that feature for my stories.
* Story Detail - I tried a few different methods for acceptance criteria, but was most happy with [this story](https://ce-test-chriso.aha.io/features/MYH-7). Using To-dos was easy to input as well as marking as done. Depending on how overall reporting worked and partial completeness, it may not be appropriate for tracking an entire program, but it was nice for the small focused work I was doing.

# Hubspot Comments
I created a developer account and also played around a bit inside the app to get an idea what information it had. At the end of the day, I opted to use the DEMO hapi key as there was way more information and I was having difficulty figuring out how to link the data I was inputting into the specific HAPI key that was being displayed in my developer account. Rather than fighting to get it all working there, I just used the DEMO data to build my stories and views off of.

I played around with a few different endpoints, but ultimately started to run out of time/awakeness so I kept it pretty simple. Hopefully this shows enough technical capability for you to be comfortable with me hitting up APIs as needed.

# Issues and Blockers
* Python Dicts very different than JavaScript Objects - As I was trying to finish up some stories, I re-remembered that traversing a python dictionary is very different than traversing a JavaScript object. Typically, I'd call content by browsing through the object, but the default object that the Requests library shoved data into was unfamiliar to me. Since I started in Flask, though, I decided to just figure out how the dictionary was structured. I used main.py to test out ways of pulling data from the Requests object, but it took way longer than I wanted to get that all sorted.
* Didn't have SSH keys installed on my windows box at home, omg auth via password for each checkin is painful. Also setting up ssh keys in windows is painful. I'm not a huge fan of powershell.
* I wasn't 100% sure exactly what type of stories would come out of an itegration. I wrote a few stories as if I were a consumer of the API data, but I think for CloudElements it probably makes more sense for "X endpoint is available". I created a set of stories to reflect this, even though I didn't end up coding a test for that endpoint in my little flask site.