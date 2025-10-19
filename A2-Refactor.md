## Introduction

In the InGamePage.tsx file, refactoring was necessary in order to improve the maintainability and readability of the codebase. This was particularly essential when it came to adding distinct game modes and refactoring in a way that promoted component reusability. Furthermore, as one of the more larger files in our codebase, it was essential we abstracted a lot of the game logic into utilities.

## Game Mode Architecture

One of the features the original implementation planned on having was the addition of genres to the game. Previously, the way songs were set was hardcoded by the number of songs in the playlist, and the fetching of songs from the api happened multiple times throughout the code instead of just once, which caused synchronisation issues with multiplayer. Due to this, the code had to be refactored so that songs were fetched as minimally as possible and so that the number of songs fetched wasn’t hardcoded by the number of songs in the playlist. Previously, as well, all components related to songs or playlists had names relevant to K-pop, so everything had to be renamed to be generic.

The original implementation relied on hardcoded binary conditionals to distinguish between the two existing game modes. With one of the issues being adding more game modes, we had to find a way to change this logic and avoid tightly coupled logic.

```
const isSingleSong = state?.gameMode === "Single Song";
if (isSingleSong) { 
  // Single song logic 
} else { 
  // Mixed songs logic 
}
```

We made game mode detection more generalised to allow for scalable extension, as well as encapsulating rendering logic into a single function. Now, adding a new game mode meant only a detection condition and a corresponding case in the render function. We did not need to alter existing logic, thus reducing the coupling and making the code base easier to maintain.

```
const isSingleSong = gameMode === "Single Song";
const isGuessArtist = gameMode === "Guess Artist";
const isQuickGuess = gameMode?.startsWith("Quick Guess");
const isMixedSongs = !isSingleSong && !isGuessArtist && !isQuickGuess;

const renderGameModeComponent = () => {
  if (isSingleSong) return <SingleChoice mode="title" ... />;
  if (isMixedSongs) return <MultipleChoice ... />;
  if (isGuessArtist) return <SingleChoice mode="artist" ... />;
  if (isQuickGuess) return <QuickGuessMultipleChoice ... />;
  return null;
};
```


## Logic Abstraction and Utility Creation

As we edited the original codebase, we realised that we were using many of the same functions throughout the file, especially when adding new game modes. This led to a lot of cases of duplication and, hence, bad coding practice.

To improve the readability and maintainability of the code, we decided the best way to move forward was through multiple utility classes. For example, the generateMultipleChoiceOptions function in the gameLogic.ts file was originally being used in many of our game modes. Now, these functions are abstracted into centralised utility functions. This means that game logic is now isolated and consistent across modes. Maintainability is also improved since logic updates require changes in only one place.

## Experienced Benefits

A game mode we implemented were the “Quick Guess” modes, involving listening to a snippet of a song for a certain amount of time then having to guess. Since the only thing changing in the variations of this mode was the duration of time, the refactor was proven to be beneficial. We only had to distinguish between the times once, and then we were able to encapsulate all the logic into only a few functions. This highlighted the strength of our new architecture.

This game mode also required a lot of reusing of the multiple-choice logic. Having the utility functions allowed us to reuse these functions, rather than having to write the same function multiple times. This showed that the modularity of our architecture had been improved.

It is now also easier to add new playlists to the game, so it doesn't feel as repetitive to play.
