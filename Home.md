Hello, welcome to "Who is the Virus?"

# Overview of the game

The game is simple. The game pretends to be an OS and shows you a folder in which files are stored. One of these files is a virus and will kill your system if it's run. Now the trick is to delete the virus. All other files contain a hint about the virus, however all hints are lies.

You get 1 point for each file you run in order to get a hint to the virus and 10 points for each file you delete that didn't turn out to be the virus. The trick is to find the virus with as little points as possible.

# Starting the game

The game will ask to login. Please note, this is only a silly game, and the login system to the OS is therefore also a bit of a fake. So there's no security at all. DO NOT USE ANY PASSWORDS IN THE GAME YOU ACTUALLY USE FOR REAL ELSEWHERE ON THE INTERNET! I mean it, just DON'T.

# Playing the game

Now you can use the OS as a kind of "fake DOS". By typing the name of any file you can run the file and see the hint it contains (or fail the game if that particular file turned out the be the virus).
The game also supports some commands

- Dir (overview of the files you have on your system)
- Del (delete a file)
- Forfeit (forfeit a session. Will count as failure)
- Help (show this wiki)
- Exit (exits the game)

## Dir command

If you just type "dir" you get all files. If you type "dir boys" you'll only see boys names and if you type "dir girls" you'll only see the girls names.
"dir %5" will only show files with 5 letters. "dir <5"  will show names with less than 5 letters and "dir >5" will show with more than 5 letters. "dir a*" will show all names starting with an "a" and dir "*a" will show all names ending with an "a". This is not as advanced as wildcards in a real Unix/DOS system, but hey, it's better than nothing.
The number shown before a file's name is the number of letters the name has, the name will show in Pink letters if a girls name and cyan if a boys name.

Now any file you've run before will also show the hint it contains in yellow letters. (This won't cost any points)

## Del command

Well just type "del" space and the name of the file you suspect to be the virus. If it turns out to be the virus you win the game, if it was not, you'll get 10 points as penalty.

## Forfeit 

Forfeits the session counting it as a failure. 100 penalty points will be counted for the average scores if you do this. 

## Exit

Quits the game. A session save will be made.

# Note about the letter Y.

The hints can say stuff about vowels and consonants. Whether Y is a vowel or a consonant is a bit for a human to tell in how to pronounce a letter and how the letter is used. Due to this being too complex to code out entirely in a simple game, the game will consider the Y neither a vowel nor a consonant. 
Yes, that means that if you have the hint "last letter is a vowel"  and "last letter is a consonant"  in one session, both hints being lies, and that 'y' is the last letter. 
It is possible however that in future versions of the game, this may be done better and if you think you can do that, hey, you're free to give me a pull request.

# Medals

Yes, the game will support the medals system, and YES, the achievements you score in the game can unlock stuff in "The Secrets of Dyrt", "The Fairy REVAMPED", "Star Story II"  and possibly some future games of mine, as well.


