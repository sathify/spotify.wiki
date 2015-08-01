#Welcome to the spotify wiki!

##Architecture decisions:

I wanted to use a framework given the advantages like Organization (follow a well structured pattern), Maintainable, UI Binding, Decoupled client (use REST API’s), Reusable components, etc. you get out of the box.

Given ~2 hrs to build the application using the spotify web APIs, I went with Angular as I was familiar with it as opposed to using react/flux which would have been an obvious choice other wise. 

Abstracted out the API layer so it can be cached, etc. [spotifyApi.js service]. Next tasks are to improve the user experience, apply a consistent design language, add loading/error/zero states, handle pagination, cache the results, preload images, play music in an audio player, and artist profile/biography. 