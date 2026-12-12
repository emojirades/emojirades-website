---
title: "How the game works"
description: "A quick guide to playing Emojirades in Slack: roles, turns, emoji clues, guessing, and scoring."
url: "/how-it-works.html"
---

Emojirades is charades for Slack. The bot is the go-between: the old winner DMs it a phrase, the bot DMs the phrase to the current winner, and everyone else guesses in the channel.

## The roles

- **Old winner** — chooses a short, well-known phrase and sends it to the bot in a direct message.
- **Winner** — receives the phrase from the bot by DM and posts the emoji clue in the channel.
- **Guessers** — everyone else in the channel tries to work out the phrase.

Players never DM each other. Every phrase hand-off goes through the bot.

## The flow of a game

1. **Start the game.**
   An admin or the old winner runs `@emojirades new game @old_winner @winner` in the game channel.
2. **Send the phrase to the bot.**
   The old winner gets a DM from the bot and replies with `emojirade <phrase>`.
3. **The bot passes it on.**
   The bot DMs the phrase to the winner.
4. **Post the emoji clue.**
   The winner posts a clue in the game channel using only emojis and punctuation that can be typed on a standard keyboard.
5. **Everyone guesses.**
   Players post their guesses in the channel. The bot watches for the correct answer and awards the point automatically.
6. **Pass it on.**
   The clue giver then DMs the bot a new phrase for the player who guessed correctly. That player becomes the next clue giver, and the game continues.

## Starting a game

First, create a channel for the game — `#emojirades` is a good default — and invite the bot:

`/invite @emojirades`

An admin or the old winner can then start a round with two players:

`@emojirades new game @old_winner @winner`

The old winner will get a DM from the bot asking for the phrase. They reply in that DM with:

`emojirade <phrase>`

You can ask the bot for its full command list at any time:

`@emojirades help`

Game admins can promote or demote other admins with `@emojirades promote @user` and `@emojirades demote @user`.

## The emoji rule

A clue can use emojis and punctuation, but not letters, numbers, extended Unicode characters, or ASCII art. The challenge is to say as much as possible with as little as possible.

## Scoring

The bot watches the channel for guesses and keeps the score. A correct guess earns the guessing player a point.

If the bot doesn't spot a correct guess, the current winner can award the win manually by typing `@player ++` in the channel.
