**1.1: New Chess Game**

Story: As a gamer, I want a new kind of chess that is similar to the original but has additional rules or powers so that I can still play chess that is new and exciting.

Elaboration: Users should be able to play an online variant of chess that allows them to use power-ups or abilities. The original game is fun but is repetitive after playing the same limited game over and over. Chess is already a difficult and challenging game, so adding new capabilities to the chess pieces will make the game thrilling and even more challenging for its users.

Effort Estimation: 48

Constraints: balanced abilities

Acceptance Test: Allow for two users to play multiple games of the new and updated variant of chess. Let them try all the different kinds of new rules and power-ups, and ask for their opinion of them as its affects the game. Finally, ask for their overall review of the game and see if it really does make the new game more exciting and thrilling compared to the original chess game. 

***

**1.2: Move Chess Pieces**

Story: As a player, I want to move my chess pieces according to standard chess rules, so that I can play the game with familiar mechanics.

Elaboration: The game should follow the standard movement rules for each chess piece (pawn, knight, bishop, rook, queen, and king) while allowing legal moves only.

Constraints: Pieces must only move to valid positions as per standard chess rules.

Effort Estimation: 13

Acceptance Test: Attempt to move each piece in various legal and illegal ways. Ensure the game prevents illegal moves while allowing correct ones.

***

**1.3: Check Detection**

Story: As a player, I want the game to detect when my King is in check so that I know when I am in danger or have lost the game.

Elaboration: The system must evaluate the board state after every move to determine if a King is in check.

Constraints: The game should correctly handle scenarios where a King is in check, or stalemate, ensuring that moves are blocked if they leave the King in check.

Effort Estimation: 13

Acceptance Test: Test various check, and stalemate situations to verify the system detects and enforces them correctly.

***

**1.4: Special Ability Cooldowns**

Story: As a player, I want a peace with a special ability to have a cooldown or limited uses so that the game remains balanced and strategic.

Elaboration: The game should restrict how often special abilities can be used. Some abilities may have a cooldown (e.g., once every 3 turns), while others may be one-time use per game. This ensures players can’t spam abilities and must use them wisely.

Effort Estimation: 21

Constraints: Cooldowns should be visible in the UI so players can plan around them. 

Acceptance Test: Play a game, use special abilities, verify cooldowns function correctly, and ensure that players cannot exceed the allowed uses per match.

***

**1.5: Local Two-Player Mode**

Story: As a player, I want to play against another person on the same device so that I can enjoy the game with a friend in person.

Elaboration: The game should allow two players to take turns on a single device using a shared interface. Each move should update the board clearly for both players.

Effort Estimation: 21

Constraints: The game must automatically switch turns after each move

Acceptance Test: Start a match, make moves as both players, confirm turn switching works, and verify the restart option resets the board properly.

***

**1.6: Move Highlights & Legal Move Indicators**

Story: As a player, I want to see highlighted legal moves when I select a piece so that I can easily understand my available options.

Elaboration: When a piece is selected, the game should visually highlight all valid squares where it can move. Special abilities should also indicate their activation zones.

Effort Estimation: 21

Constraints: Highlights must be color-coded

Acceptance Test: Select each type of piece and verify that the correct movement options are highlighted. Check that special ability zones are displayed properly.