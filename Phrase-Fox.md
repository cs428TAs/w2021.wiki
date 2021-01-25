# Phrase Fox

Humans learn languages through phrases, not words. Yet most language learners still turn to flash cards with individual words for expanding their vocabulary.

Sure, an ESL learner might learn the word *opposite*, but how do they use that? Up is the opposite of down? To down? With down? By down? Without context, knowing the word is almost useless.

(The same goes for non-linguistic information as well. It's how you still remember that *inertia is a property of matter* and *the mitochondria is the powerhouse of the cell*. You learned them via phrases.)

Phrase Fox is an app that provides a convenient method for learning new phrases in whatever language you'd like. It uses a hint-based flashcard system to encourage quick memorization, and prompts you to practice past phrases with decreasing frequency to encourage long-term retention.

The flashcards each have 3 sides:

1. The phrase
2. The phrase, but each word is just the first letter with dashes (so "Up is the opposite of down" becomes "U- i- t-- o------- o- d---")
3. The phrase, but with minimal hints (so "Up is the opposite of down" becomes "U- is . o-e . -n")

By giving yourself a spectrum of hints, you allow your mind to fill in as many gaps as it can before just giving yourself the answer.

## Tech Stack

Front-end in Android/Java, "back-end" on the phone in Java, database in SQLite or similar. If we make it far enough for a central server and database, we'll look into Java, AWS, and Postgres, MySQL, or DynamoDB (see next section).

## Future Features

In the first version of Phrase Fox, the user will enter their phrases manually, and the two levels of hints will be generated automatically. The phrases will be stored on the user's phone.

If time allows, we'll then move on to making Phrase Fox into a crowd-sourced language learning platform:

* Phrases will be stored in a central database
* Users can automatically import other users' phrases
* Phrases can be marked and searched by difficulty (beginner -> expert)
* Full-on gamify it, like Duolingo, and take over the mobile language app world!

## Join Us!

People interested: Matthew Cheney, Josh Beatty, Sam Meng, Joseph Gillespie, Jacob Nicholls, Jordan Hall, Christopher Stevens, Heeyeon Lee, Kathryn Gates