**NOTE: The below workaround is no longer needed as the player has proper way of controlling it with JavaScript - see README.**

Here are some jQuery workarounds for controlling the player pending development of a formal API.  Due to the same-origin policy, these work only with a player [hosted in your web page](https://github.com/tooda02/asciinema-player#use-the-player-in-your-html-page).

Action | Coding
------ | ------
Start or stop the player | $(".playback-button").trigger("click") 
Determine if player is playing | 2 == $(".playback-button")[0].getElementsByTagName("path").length <br>_Returns true if player is playing_
Fetch elapsed time | $(".time-elapsed").text()
Fetch remaining time | $(".time-remaining").text()

by David Tootill