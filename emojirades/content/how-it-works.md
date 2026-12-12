---
title: "How the game works"
description: "A quick guide to playing Emojirades in Slack: turns, emoji clues, guessing, and scoring."
url: "/how-it-works.html"
---

Emojirades is charades for Slack. One player describes a phrase using only emojis, everyone else guesses, and the bot keeps score.

## The flow of a game

1. **Pick a phrase.**
   One player chooses a short, well-known phrase — a movie title, a famous person, an expression, and so on — and sends it privately to the next player.
2. **Give an emoji clue.**
   In the main channel, that player describes the phrase using only emojis and punctuation that can be typed on a standard keyboard. No letters, numbers, extended Unicode characters, or ASCII art.
3. **Everyone guesses.**
   Players post their guesses in the channel. When someone gets it right, the bot detects the guess and awards the point automatically.
4. **Pass it on.**
   The clue giver sends a new phrase to the winner, and the winner becomes the next clue giver.

## Starting a game

First, create a channel for the game — `#emojirades` is a good default — and invite the bot:

`/invite @emojirades`

Then start a round with two players:

`@emojirades new game @player1 @player2`

You can ask the bot for its full command list at any time:

`@emojirades help`

## The emoji rule

A clue can use emojis and punctuation, but not letters, numbers, extended Unicode characters, or ASCII art. The challenge is to say as much as possible with as little as possible.

## Scoring

The bot watches the channel for guesses and keeps the score. A correct guess earns the guessing player a point.
