## Redesign

To help with the redesign effort:

1. Pick an "erb" template file and convert it to haml. [HTML2Haml](http://html2haml.heroku.com/) is a great tool to do the grunt work.
2. For any content inside a `content_for(:sidebar) do ... end` block, move it out of the sidebar and reformat the page to fit it. (With the redesign, we no longer have a "sidebar". Instead, the page layout is wide enough that we should reformat the page to fit the content in a way that makes sense.) If you're unsure, just put a `- # TODO` block above it and we'll come back and fix later.

## Click Around, Break Stuff!!

Other help we need is for people to play around with the app and try to break it. Add pictures, delete them, send group messages, edit profiles, etc. There are bugs introduced with the upgrade to Rails 4 that we haven't yet found.