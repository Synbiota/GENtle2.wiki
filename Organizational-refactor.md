I intend to refactor some of the code base to accomplish three goals really

1. Make it faster for a new contributor to get working
2. Consistency between conventions used 
3. Enhance separation of concerns

Basically I'll be doing a few things to the code base:

1. **Light Restructure** - Third party libraries are going to be placed into an asset folder, plug-ins are great where they are so they don't need to be moved, some of the scripts existing are unobvious to their purpose, these need to find a nicer home.
2. **Load restructure** - We may want to make a loader to include all the scripts if speed on opening is not our absolute top priority, adding a loader script will be negligible and may actually improve future load times.
3. **Separation of concerns** - I'd like to remove inline CSS styles and JS code from HTML elements, these are better use to us when not inline with HTML content. Likewise, we may wish to have a small template engine to do some of the JS that builds HTML. This also includes consistency of how event listeners are implemented in some places.

Right now that's the plan for refactoring. Feel free to send me a message to change the plan. Everything will likely work the exact same on the user side (or possibly remove a handfull of glitches), and files will only move folders (but I include readmes in each folder to describe the purpose of it).