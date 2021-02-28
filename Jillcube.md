A simple Jackbox ripoff... but better... kinda.

Jackbox games are great fun for small to large groups. It is frequently the go-to party game. These games all follow one simple pattern: the game is shown on the computer screen, and everyone uses their phones as controllers. However, the existing system has some issues. Playing while social distancing can be difficult. Everyone needs to see the computer screen to play, which means the screen needs to be shared in order for others to join in. Additionally, when starting a new game, everyone has to join a new room, which can become irritating.

Jillcube (name subject to change) is a simple implementation of this same pattern (using phones to play the game), but is a free website where anyone can create or join a room. Once in a room, users can choose if their device is a screen or controller. This way, when social distancing, anyone can bring up the game screen on their own instead of having to join a screen share. Plus, when switching between games, the room will remain open, and users will not be required to rejoin, making for a much more pleasant experience.

# Architecture

Backend will be built in Node.js, using the builtin websocket library for communicating with the phones. One motivating factor for this is the potential of making a standalone app with Electron.

Frontend will be in Vue.js. If we decide to make the games in Unity, we may experiment with Unity web exports instead.

# Games

* [Werewolf Rules](https://playwerewolf.co/pages/rules) - The classic game, except every gets clues about people so they can actually narrow it down.
* Clue - Basically the board game without the board.
* If..Then - Everyone writes a "What if?" questions, then it is randomly given to someone else to answer. Then the question and answer pairs are shuffled and everyone reads one. The results can be hilarious.
* Taskmaster - Based on the hilarious UK TV series [Taskmaster](https://www.youtube.com/channel/UCT5C7yaO3RVuOgwP8JVAujQ), every round someone is assigned as the Taskmaster and chooses a random task for everyone else to complete. The Taskmaster then gives everyone points based on their performance.
* Fibbage - Shameless ripoff of the Jackbox game. People are given a word and they have to define it or are given a question and have to answer it. Then everyone’s responses are shown along with the actual answer and they all guess which one is correct. If your response is chosen, you get points. If you guess the right answer, you get points. Otherwise you get nothing.
* Sudoku - Everyone is solving the same sudoku puzzle. The first person to get a number correct gets a point, and everyone is shown the number. If someone gets a number wrong, they lose a point and the wrong try is also shown to everyone.
* Simon Says - Coop: everyone has their own button, everyone works as a team to enter the pattern correctly and see how long they can go. Competitive: everyone has the same buttons and they see who can last the longest.
* Fluxx - Some sort of adaptation of the card game Fluxx. People play New Rules, Goals, Keepers, or Actions. As New Rules are added, everyone must abide by them. You win by meeting a Goal, which typically require you obtaining the right Keepers.
* Drawful / Pictionary - Need I say more?
* Catchphrase - The classic game of trying to get your teammates to say a word or phrase, but you can't say what it is.
* Enigma - Something based on cryptography.

# Team Members
* Trevin Avery
* Teran Peterson
* Taylor Nielson
* Sam Johnson
* Dave Nuttall

# Deliverables
1. [Jillcube Wiki](https://github.com/cs428TAs/w2021/wiki/Jillcube)<br>
2. [Org Chart](https://drive.google.com/file/d/17XBQDGPoZ8UMaGfG_9jTbg8kxYfNNQjL/view?usp=sharing)<br>
2.1 [Org Chart Duties](https://docs.google.com/document/d/1h-CaMeBKDUBUzbQEA4ZxB3wsnv6m3AoVcAwodeCpLMo/edit?usp=sharing)
3. [Requirements](https://docs.google.com/document/d/1uakfUdD5GRM6iuMaZ8KLme-WYmtODe508yJfScfl9ZQ/edit?usp=sharing)
4. [Gantt Chart](https://drive.google.com/file/d/1Shz9cTH1K3imRLcAkT6Ifnm2EzXXd0sX/view?usp=sharing)<br>
4.1 [Pert Chart](https://drive.google.com/file/d/1HKFzbd3ZtC3aWMcb5SLcDdBfRHidRoPd/view?usp=sharing)


# Status Reports
Feb 05 [Status Report](https://docs.google.com/spreadsheets/d/1TARoWFVEMIBz6pp4qIR0ikz_GBFQ0f8hQrQuYRAPSnU/edit?usp=sharing)<br>
Feb 12 [Status Report](https://docs.google.com/spreadsheets/d/1tIeF10GJnv5Dw8oBv-mYcbF54PUb0PivWM8ykl6MiP4/edit?usp=sharing)<br>
Feb 19 [Status Report](https://docs.google.com/spreadsheets/d/1JvijdbKOhd5n2VqOmeq7FGD4dk5-XyuiupZ_kEYJmIM/edit#gid=689945356)<br>
Feb 26 [Status Report](https://docs.google.com/spreadsheets/d/1ibyd_FVfl8e2xs9Xfr-cayoGduJs8xZ3AvCAoqjfq10/edit?usp=sharing)