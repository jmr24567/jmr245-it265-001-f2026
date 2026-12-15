# Cat Café Showdown
## Game Design Document

**Designer:** Jessica Ramirez  
**Course:** IT265  
**Engine:** Unity 2022.3.62f1  
**Version:** 1.0

## Project Links

- [Showcase Recording](https://www.youtube.com/watch?v=tg7J9XUaJlg)
- [Playable Game](https://jmr245njitedu.itch.io/cat-cafe-showdown)
  
## Overview

### Game Concept
Cat Café Showdown is a competitive, turn-based strategy and café management game in which two players compete to become the most successful employee at a cat café. Players are responsible for serving customers, cleaning coffee spills, and entertaining the café's resident cat, Mochi.
During each round, both players secretly select an action before their decisions are revealed and resolved. Players must consider the current condition of the café while anticipating their opponent's decisions. Selecting the same action can create conflicts, unexpected consequences, or missed opportunities.
The player who earns the most Reputation Stars by the end of the café shift wins the game.
### Genre

- Turn-based strategy
- Café management
- Competitive multiplayer
- Casual simulation

### Target Audience

Cat Café Showdown is intended for casual players who enjoy cozy games, cats, management simulations, and competitive strategy games.

The game is designed to be accessible to players with different levels of gaming experience through simple controls, clear instructions, and a limited number of actions.

The intended audience is players ages 10 and older.

### Game Flow Summary

A complete game consists of ten rounds representing a café shift.

1. Players start the game from the main menu.
2. Player 1 secretly selects an action.
3. Player 1 locks in their decision.
4. A transition screen instructs players to pass the device.
5. Player 2 secretly selects and locks in an action.
6. Both actions are revealed.
7. The game automatically resolves the actions and any conflicts.
8. Reputation scores and café statistics are updated.
9. Players advance to the next round.
10. After ten rounds, the game determines the winner.

If both players earn the same number of Reputation Stars, the game ends in a tie.

### Look and Feel

The intended visual direction is a cozy and welcoming cat café featuring warm colors, rounded shapes, expressive characters, and playful animations.

The relaxing atmosphere contrasts with the competitive gameplay, creating a lighthearted experience in which unexpected situations can produce humorous moments of chaos.

The current digital prototype uses grayboxing, basic shapes, simple sprites, and emotional icons to prioritize functionality and communicate gameplay mechanics.

## Gameplay and Mechanics

### Gameplay

#### Game progression

The game progresses through ten rounds.

As the café shift continues, the starting patience of newly arriving customers decreases, and new coffee spills can appear.

These changes are intended to gradually increase the pressure on players and encourage them to reconsider their strategies throughout the session.

#### Mission/challenge Structure

Players are responsible for three main tasks:

- Serving customers before they lose patience.
- Cleaning coffee spills to maintain café cleanliness.
- Playing with Mochi to maintain his happiness.

The challenge is determining which action provides the greatest benefit while anticipating the opposing player's decision.

#### Puzzle Structure

The game does not contain traditional puzzles.

Instead, its strategic challenge comes from evaluating the current conditions of the café, predicting another player's behavior, and selecting an appropriate action.

#### Objectives

**Primary Objective:**

Earn more Reputation Stars than the opposing player by the end of ten rounds.

**Secondary Objectives:**

- Maintain customer satisfaction.
- Improve café cleanliness.
- Maintain Mochi's happiness.
- Avoid unnecessary action conflicts.
- Make strategic decisions based on available tasks.

#### Play Flow

How does the game flow for the game player?

The core gameplay loop consists of the following stages:

**Select Action → Lock In → Pass Device → Select Action → Reveal → Resolve → Update Scores → Next Round**

Each player selects one action per round.

Actions remain hidden on the game screen until both players confirm their decisions. Once the actions are revealed, the game automatically determines their outcomes.

The process repeats until the end of round ten.


### Mechanics

#### Physics

The game does not rely on realistic physics or physical character movement.

Interactions are primarily controlled through programmed rules. Visual animations, including bouncing, shaking, and shrinking, communicate the results of player actions.

#### Movement

Players do not directly control an employee character or navigate the café.

Unlike the physical prototype, which used dice rolls and board movement, the digital prototype allows players to directly select actions and interact with café objects.

#### Objects

| Game Object | Function |
| --- | --- |
| Customers | Can be selected and served to earn Reputation Stars. |
| Mochi | Can be entertained to increase happiness. |
| Coffee Spills | Can be cleaned to improve café cleanliness. |
| Café Counter | Represents the customer service area. |
| Tables | Represent customer seating areas. |
| Emotion Icons | Communicate customer and cat reactions. |
| Selection Indicators | Identify the customer selected by a player. |

#### Actions

Players have access to three main actions.

| Action | Description | Successful Reward |
| --- | --- | --- |
| Serve | Select and serve an available customer. | +2 Reputation Stars |
| Clean | Remove an available coffee spill. | +1 Reputation Star and +20 Café Cleanliness |
| Play | Entertain Mochi. | +1 Reputation Star and +20 Mochi Happiness |

#### Serve

The Serve action allows a player to select a specific customer.

The player must select an available customer before confirming the action. A visual selection indicator communicates which customer has been selected.

Successfully serving a customer awards two Reputation Stars.

If both players select the same customer, a conflict occurs.

#### Clean

The Clean action allows a player to remove an available coffee spill.

Successfully cleaning a spill awards one Reputation Star and increases café cleanliness by 20.

If no spills are available, the action does not award Reputation Stars.

#### Play

The Play action allows a player to interact with Mochi.

A successful Play action awards one Reputation Star and increases Mochi's happiness by 20.

However, if both players select Play during the same round, Mochi becomes overwhelmed.

### Secret Action Selection

Both players select their actions independently.

Player 1 selects an action and confirms their decision using the Lock In Action button. A transition screen then instructs the players to pass the device to Player 2.

Player 2 selects and confirms an action without the game displaying Player 1's selected action.

Once both players have confirmed, the game reveals and resolves their decisions.

This system preserves the secret decision-making mechanic from the physical prototype while adapting it to same-device digital multiplayer.

#### Combat

The game does not contain physical combat.

Instead, competition occurs through conflicts between player actions.

| Player Decisions | Outcome |
| --- | --- |
| Players select different actions. | Both actions can succeed if their targets are available. |
| Both players serve different customers. | Both players earn two Reputation Stars. |
| Both players serve the same customer. | One player is randomly selected to successfully serve the customer and earn two Reputation Stars. |
| Both players clean when two spills are available. | Both players successfully clean a spill and earn one Reputation Star each. |
| Both players clean when only one spill is available. | One player is randomly selected to clean the spill and earn one Reputation Star. |
| Players clean when no spills are available. | No Reputation Stars are awarded for cleaning. |
| Both players play with Mochi. | Mochi becomes overwhelmed. Happiness and cleanliness decrease by 20, neither player earns points, and a coffee spill may appear. |

These conflicts encourage players to anticipate their opponent's decisions rather than simply selecting the action with the highest reward.


### Customer Patience

Customers have a limited amount of patience.

If customers are not served, their patience decreases as rounds progress.

Their emotional expressions communicate their remaining patience.

| Expression | Meaning |
| --- | --- |
| Happy | The customer is willing to wait. |
| Neutral | The customer's patience is decreasing. |
| Angry | The customer is close to leaving. |

Customers who lose all their patience leave the café. New customers become available as the game progresses.

This mechanic introduces additional pressure and encourages players to consider the needs of customers when selecting actions.

### Mochi Happiness

Mochi Happiness is a shared statistic representing the emotional condition of the café's resident cat.

- Starting value: 50
- Minimum value: 0
- Maximum value: 100
- Successful Play action: +20 Happiness
- Both players selecting Play: -20 Happiness

Mochi communicates his reactions through emotional icons and animations.

In the ultimate game, different happiness levels would have more significant effects on Mochi's behavior and the overall condition of the café.

### Café Cleanliness

Café Cleanliness is a shared statistic representing the condition of the café.

- Starting value: 50
- Minimum value: 0
- Maximum value: 100
- Successfully cleaning a spill: +20 Cleanliness
- Mochi becoming overwhelmed: -20 Cleanliness

Coffee spills provide opportunities for players to improve cleanliness and earn Reputation Stars.

The ultimate game would introduce additional consequences for poor café cleanliness, such as reduced customer satisfaction or increased management challenges.

#### Economy

The game uses Reputation Stars as its primary scoring system.

Both players begin with zero Reputation Stars.

Players earn stars by successfully completing actions.

The current prototype does not include a monetary economy, purchasable upgrades, or inventory management.

The ultimate game could expand the economy through café income, upgrades, and unlockable items.

### Win and Lose Conditions

The game ends after ten rounds.

- If Player 1 has more Reputation Stars, Player 1 wins.
- If Player 2 has more Reputation Stars, Player 2 wins.
- If both players have the same score, the game ends in a tie.

Mochi Happiness and Café Cleanliness are shared statistics but do not directly determine the winner in the current prototype.

#### Screen Flow

The digital prototype contains the following screens:

1. Main Menu
2. Rules Screen
3. Gameplay Screen
4. Player Transition Screen
5. Round Resolution Display
6. Final Results Screen

### Game Options

The current digital prototype supports a standard ten-round session with two players sharing the same device.

The ultimate game could include:

- Customizable shift lengths.
- Different difficulty settings.
- Additional café layouts.
- Alternative game modes.
- Customizable player appearances.
- Audio and accessibility settings.

### Replay and Savings

Players can restart the game after completing a session.

Replayability is created through different player decisions, randomized conflict outcomes, customer behavior, and changing café conditions.

The current prototype does not save ongoing sessions or maintain persistent player statistics.

Future versions could introduce player profiles, saved progress, and match history.

### Cheats and Easter Eggs

The current prototype does not contain cheats or Easter eggs.

Future versions could introduce hidden cat animations, humorous customer dialogue, and unlockable cosmetic items.

## The Story, Setting, and Character

### Story and Narrative

Two employees are working at a small neighborhood cat café. Both want to prove that they are the café's most valuable employee by providing excellent customer service, maintaining a clean environment, and caring for Mochi.

Although the employees share responsibilities, their desire to earn recognition creates competition throughout the shift.

The narrative is communicated through gameplay and character reactions rather than dialogue or cinematic sequences.

### Game World

The game takes place inside a cozy cat café featuring warm colors, wooden furniture, customer seating, a service counter, and areas for Mochi to relax.

The café serves as a shared environment in which both players perform their responsibilities.

#### General look and feel of the World

#### Areas

- Service counter
- Customer seating area
- Mochi's play area
- Café floor and cleaning areas

The current digital prototype contains one café layout.

The ultimate game would introduce additional café environments with different layouts, customers, and management challenges.

### Characters

### Mochi

Mochi is the café's resident orange cat.

He is playful, affectionate, and easily overwhelmed when receiving too much attention.

Mochi's behavior introduces unexpected situations that can affect both players.

His emotional state is communicated through happiness statistics, expressions, and animations.

### Customers

Customers visit the café and expect timely service.

Their emotional expressions communicate their satisfaction and remaining patience.

Customers who are not served before their patience runs out leave the café.

Future versions could introduce different customer personalities, preferences, orders, and patience levels.

### Player 1 and Player 2

Both players represent competing café employees.

They have access to the same actions and begin with equal opportunities to earn Reputation Stars.

The current prototype does not include visible employee avatars.

## Levels

### Playing Levels

The current digital prototype contains one playable café environment and ten rounds.

Rather than introducing separate levels, difficulty increases throughout the café shift.

| Rounds | Starting Patience of New Customers | Difficulty |
| --- | --- | --- |
| 1–3 | 4 | Introduction |
| 4–6 | 3 | Moderate |
| 7–9 | 2 | Increased Pressure |
| 10 | 1 | Final Challenge |

Newly arriving customers have less patience during later rounds, creating additional pressure.

The ultimate game could introduce multiple café locations, each featuring different layouts, customers, cats, and challenges.

### Training level

The current prototype provides a rules screen explaining the objective and available actions.

Instructional text also guides players throughout the session.

A separate interactive tutorial is not currently implemented.

The ultimate game could include a guided practice round introducing action selection, secret decisions, and conflict resolution.

## Interface

The user interface displays the information players need to make decisions and understand the current game state.

### Visual System

### Heads-Up Display (HUD)

- Current round number
- Current player's turn
- Player 1 Reputation Stars
- Player 2 Reputation Stars
- Mochi Happiness
- Café Cleanliness
- Action instructions

### Action Interface

- Serve button
- Clean button
- Play button
- Lock In Action button
- Continue button
- Next Round button

### Visual Feedback

| Feedback | Purpose |
| --- | --- |
| Customer selection ring | Identifies the selected customer. |
| Bounce animation | Communicates selection or successful interactions. |
| Shake animation | Communicates frustration or negative reactions. |
| Customer expressions | Communicate remaining patience. |
| Mochi expressions | Communicate positive or negative reactions. |
| Spill shrinking animation | Communicates successful cleaning. |
| Round outcome messages | Explain the results of player actions. |
| Updated statistics | Communicate changes to scores and café conditions. |
| Final results screen | Announces the winner or tie. |

### Main Menu

The main menu allows players to start the game or view the rules.

### Player Transition Screen

The transition screen separates the players' action selection phases.

It instructs Player 1 to pass the device to Player 2 after locking in an action.

### Round Resolution Display

After both players confirm their actions, the game reveals their decisions and displays the results.

### Final Results Screen

After ten rounds, the game displays the final scores and announces the winner or tie.

Players can restart the game to begin another session.

### Control System

The game uses mouse-based controls.

| Input | Function |
| --- | --- |
| Click Start | Begin a new session. |
| Click Rules | View the game instructions. |
| Click Serve | Begin customer selection. |
| Click a customer | Select the customer to serve. |
| Click Clean | Select the cleaning action. |
| Click Play | Select the action to entertain Mochi. |
| Click Lock In Action | Confirm the selected action. |
| Click Continue | Begin Player 2's turn. |
| Click Next Round | Advance the session. |
| Click Restart | Begin a new session. |

The controls are designed to be simple, responsive, and accessible.

### Audio, Music, Sound Effects

The current digital prototype prioritizes visual feedback and functional gameplay mechanics.

Audio is not part of the current prototype's core gameplay requirements.

Potential future enhancements include:

- Relaxing café background music.
- Café ambience.
- Cat meows and purring.
- Button interaction sounds.
- Coffee spill sounds.
- Successful action sounds.
- Victory music.

These features would strengthen the atmosphere and provide additional feedback.

### Help System

The main menu includes a rules screen explaining the game objective and available actions.

During gameplay, instructional text informs players whose turn it is, what action has been selected, and when to confirm a decision.

Round resolution messages explain what happened and how players earned points.

This reduces the need for players to memorize complex rules or manually calculate outcomes.

## Artificial Intelligence

### Opponent and Enemy AI

The current prototype does not include a computer-controlled opponent because the game is designed for two human players.

There are no enemies or traditional combat systems.

A possible future single-player mode could introduce a computer-controlled café employee capable of selecting actions based on café conditions and predicting player behavior.

### Non-combat and Friendly Characters

Customers and Mochi use rule-based behavior systems.

### Customer Behavior

Customers respond to their remaining patience through emotional expressions.

Customers who lose their patience leave the café, and new customers become available as the game progresses.

### Mochi Behavior

Mochi responds to player actions by displaying positive or negative reactions.

When one player successfully interacts with Mochi, his happiness increases.

When both players select Play, Mochi becomes overwhelmed and negatively affects the café.

These behaviors are controlled through programmed conditions rather than advanced artificial intelligence.

### Support AI

The current prototype does not include a dedicated support AI system.

However, the game automatically manages:

- Customer availability
- Customer patience
- Coffee spill availability
- Action validation
- Action conflict resolution
- Reputation scoring
- Café statistic updates
- Round progression
- Winner determination

These automated systems reduce the amount of manual rule tracking required from players.

## Technical

### Target Hardware

The game is intended for desktop and laptop computers with a mouse and a modern WebGL-compatible browser.

The current digital prototype supports two players sharing the same computer.

Mobile compatibility is not part of the current prototype's tested scope.

### Development Hardware and Software (including game engine)

| Technology | Purpose |
| --- | --- |
| Unity 2022.3.62f1 | Game engine and development environment |
| C# | Gameplay programming |
| TextMesh Pro | Interface text |
| Unity UI | Menus, buttons, and panels |
| Unity 2D | Café environment and interactive objects |
| GitHub | Source repository and project documentation |
| GitHub Desktop | Source control and project uploading |
| WebGL | Browser build format |
| itch.io | Browser-based game hosting |

### Main Scripts

#### GameManager.cs

Responsible for managing:

- Game states
- Player turns
- Secret action selection
- Action confirmation
- Conflict resolution
- Reputation scoring
- Café statistics
- Round progression
- Winner determination

#### CafeObject.cs

Responsible for managing:

- Interactive café objects
- Customer selection
- Customer patience
- Object availability
- Customer respawning
- Coffee spill removal
- Selection indicators

#### CharacterFeedback.cs

Responsible for managing visual animations, including bouncing and shaking.

#### EmotionFeedback.cs

Responsible for managing character expressions and emotional feedback.

### Digital Rule Handling

The digital prototype automatically enforces the core rules of the game.

| Rule | Digital Implementation | Player Feedback |
| --- | --- | --- |
| Action selection | Players select one action per round. | Instruction text and visual selection feedback. |
| Customer validation | Serving requires selecting an available customer. | Customer selection ring and action confirmation. |
| Turn management | Players take turns selecting actions. | Turn indicator and transition screen. |
| Secret decisions | Actions are revealed after both players confirm. | Round resolution messages. |
| Conflict resolution | The game determines the outcomes of competing actions. | Outcome messages and animations. |
| Reputation scoring | Successful actions automatically award points. | Updated Reputation Stars. |
| Customer patience | Unserved customers lose patience. | Changing emotional expressions. |
| Café management | Happiness and cleanliness update according to action outcomes. | Updated statistics and character reactions. |
| Round progression | The game tracks completed rounds. | Round counter. |
| Win condition | The game compares scores after ten rounds. | Final results screen. |

Unlike the physical prototype, players do not need to manually calculate scores, resolve action conflicts, or track customer patience.

### Network requirements

The current prototype does not require multiplayer networking because both players share the same device.

An internet connection is required to access and initially load the hosted browser build.

Online multiplayer could be explored in future development but is outside the scope of the current prototype.

## Game Art

## Artistic Direction

The intended artistic direction is a cozy, stylized 2D café environment.

The visual style emphasizes warmth, simplicity, and expressive characters.

The ultimate game would include:

- Illustrated café interiors.
- Detailed customer sprites.
- Animated cat characters.
- Furniture and café decorations.
- Food and beverage illustrations.
- Custom interface graphics.
- Emotional expressions.
- Additional visual effects.

## Color Palette

The game uses a warm café-inspired color palette.

| Color | Purpose |
| --- | --- |
| Cream and Beige | Café background and interface |
| Brown | Furniture, counter, and coffee spills |
| Pink | Customer identification |
| Blue | Customer identification |
| Orange | Mochi |
| Green | Customer selection feedback |

The color palette helps distinguish interactive objects while maintaining a consistent café atmosphere.

## Current Digital Prototype

The current digital prototype uses grayboxing to prioritize gameplay functionality over finished artwork.

Basic geometric shapes represent customers, tables, the café counter, and coffee spills.

Emotional icons and animations communicate changes in character behavior.

The purpose of the current visual design is to ensure players can identify interactive objects, understand their available actions, and recognize the outcomes of their decisions.

## Future Visual Development

Future development would replace placeholder shapes with fully illustrated characters, furniture, and environmental assets.

Additional animations and visual effects would improve the personality of the café and strengthen player feedback.

---

# Playtesting and Design Revisions

## Physical Prototype

The original physical prototype was developed as a competitive board game.

Its components included:

- A café-themed game board.
- A shared six-sided die.
- Serve, Clean, and Play action cards.
- Café event cards.
- A shared Mochi token.
- Mess markers.
- A mood tracker.
- Reputation Stars.

Players competed over ten rounds while managing café responsibilities.

The physical prototype established the game's central concept, including secret action selection, shared responsibilities, and competitive decision-making.

## Physical Playtest Observations

During physical prototype testing, several observations were identified.

### Observation 1: Disconnected Mood Tracker

The mood tracker felt disconnected from player actions.

Players could track Mochi's mood, but the relationship between their decisions and Mochi's emotional state was not always immediately clear.

### Observation 2: Forgotten Rules

Players sometimes forgot specific rules associated with Sleepy Mochi.

This demonstrated that manually remembering character states and their associated rules could interrupt the gameplay experience.

### Observation 3: Positive Response to Cleaning Mechanics

Players responded positively to the connection between mess hazards and Clean cards.

This demonstrated that players appreciated having actions that directly responded to visible problems within the café.

## Design Revisions Informed by Playtesting

| Playtest Observation | Digital Design Revision | Intended Improvement |
| --- | --- | --- |
| The mood tracker felt disconnected from player actions. | Connected Play directly to Mochi's happiness and introduced emotional expressions and animations. | Make the consequences of player actions more immediate and understandable. |
| Players sometimes forgot specific rules associated with Sleepy Mochi. | Simplified Mochi's interaction rules and automated conflict resolution. | Reduce manual rule tracking and improve gameplay clarity. |
| Players responded positively to the connection between mess hazards and Clean cards. | Retained coffee spills as interactive objects with automatic removal, scoring, and cleanliness updates. | Preserve a successful mechanic while strengthening visual feedback. |

These revisions were intended to improve the connection between player decisions and their consequences while reducing the amount of manual tracking required during gameplay.

## Additional Digital Design Changes

In addition to revisions informed by playtesting, several mechanics were adapted to better suit a digital environment.

| Physical Prototype | Digital Prototype |
| --- | --- |
| Physical board | Interactive café environment |
| Dice rolls and board movement | Direct action selection |
| Physical action cards | Digital action buttons |
| Mochi token | Interactive character |
| Mess markers | Interactive coffee spills |
| Manual mood tracking | Automatically updated happiness statistic |
| Manual reputation tracking | Automatically updated scores |
| Manual rule resolution | Programmed conflict resolution |
| Secret card selection | Secret action selection with a transition screen |

Removing dice-based movement allows players to have more direct control over their decisions.

Introducing customer targeting creates additional opportunities for strategic competition between players.

## Digital Prototype Development

The digital prototype was developed using Unity and C#.

The development process prioritized implementing the core gameplay loop before introducing additional visual feedback.

The main development stages included:

1. Creating the grayboxed café environment.
2. Implementing player turns and action selection.
3. Implementing Reputation Stars and café statistics.
4. Adding secret action selection and device transitions.
5. Developing action conflict resolution.
6. Introducing customer patience and customer targeting.
7. Adding emotional expressions and animations.
8. Implementing menus, instructions, and final results.
9. Testing the complete ten-round session.
10. Exporting and hosting the WebGL build.

The digital prototype demonstrates the transition from manually managed board game mechanics to an automated interactive system.

---

# Digital Prototype Feature Status

The following table compares the intended game design with the functionality of the current digital prototype.

- **Met:** The feature works as described in the GDD.
- **Partially Met:** Some aspects of the feature are implemented.
- **Unmet:** The feature is absent from the current build.

| Main Feature | GDD Section or Rule | Status | What Works or What's Missing |
| --- | --- | --- | --- |
| Two-player competition | 2.1 Gameplay | Met | Two players compete using the same device. |
| Secret action selection | 2.2 Secret Action Selection | Met | Players independently select and confirm actions before the reveal. |
| Serve, Clean, and Play | 2.2 Player Actions | Met | All three main actions are functional. |
| Customer targeting | 2.2 Player Actions | Met | Players can select a specific customer to serve. |
| Action conflict resolution | 2.2 Combat and Conflict Resolution | Met | Competing actions produce automatically calculated outcomes. |
| Reputation scoring | 2.2 Economy and Scoring System | Met | Reputation Stars are automatically awarded and tracked. |
| Customer patience | 2.2 Customer Patience | Met | Customer patience decreases and emotional expressions communicate their condition. |
| Difficulty progression | 4.1 Playing Levels | Met | Newly arriving customers have less patience during later rounds. |
| Café resource management | 2.2 Mochi Happiness and Café Cleanliness | Partially Met | Shared statistics update, but their broader gameplay consequences are limited. |
| Complete game session | 2.2 Win and Lose Conditions | Met | The game determines a winner or tie after ten rounds. |
| Visual feedback | 5.1 Visual System | Met | Animations, emotional icons, and messages communicate player actions and outcomes. |
| Rules and tutorial | 4.2 Training Level | Partially Met | A rules screen exists, but a guided interactive tutorial is not implemented. |
| Final game artwork | 8. Game Art | Partially Met | Grayboxed visuals and basic sprites represent the intended environment. |
| Additional café environments | 4.1 Playing Levels | Unmet | Only one café environment is available in the current prototype. |

# Known Limitations and Future Development

## 11.1 Known Limitations

The current digital prototype focuses on demonstrating functional gameplay mechanics rather than delivering a fully polished commercial game.

### Placeholder Artwork

The café environment and several interactive objects use grayboxed shapes rather than finished illustrations.

### Limited Café Environment

The current prototype contains one café layout with a limited number of interactive objects.

### Limited Resource Consequences

Mochi Happiness and Café Cleanliness update according to player actions.

However, these statistics do not currently have significant effects on the final win condition or the overall difficulty of the game.

### Gameplay Balancing

Serving customers awards more Reputation Stars than cleaning or playing with Mochi.

Although action conflicts introduce risk, additional playtesting would help determine whether the available actions are sufficiently balanced.

### Limited Character Behavior

Customers and Mochi use relatively simple rule-based behaviors.

Additional personalities, preferences, and unpredictable events could increase gameplay variety.

### Multiplayer Scope

The current prototype supports two players sharing the same device.

Online multiplayer and computer-controlled opponents are not currently implemented.

## Future Development

Future development would focus on the following areas:

### Expanded Strategic Depth

Introduce more meaningful consequences for low happiness and cleanliness, encouraging players to balance individual competition with shared café responsibilities.

### Additional Customer Behaviors

Introduce customers with different patience levels, personalities, preferences, and orders.

### Dynamic Café Events

Introduce additional events that change the conditions of the café and require players to adapt their strategies.

### Improved Gameplay Balancing

Conduct additional playtesting to evaluate action rewards, conflict outcomes, difficulty progression, and overall pacing.

### Visual Improvements

Replace placeholder shapes with illustrated characters, furniture, and environmental assets.

### Enhanced Feedback

Introduce additional animations, sound effects, and background music to strengthen the atmosphere and communicate gameplay outcomes.

### Additional Game Modes

Explore alternative café layouts, customizable shift lengths, single-player gameplay, and online multiplayer.

# Conclusion

Cat Café Showdown explores how a traditionally relaxing café management experience can be transformed into a competitive strategy game through secret decisions, shared responsibilities, and unpredictable action conflicts.

The digital prototype successfully demonstrates the central gameplay loop, two-player competition, automated rule handling, customer behavior, visual feedback, and a complete ten-round session.

The transition from the physical prototype to the digital prototype provided opportunities to improve player control, reduce manual rule tracking, and strengthen the connection between player decisions and their consequences.

Although the current prototype does not contain every feature envisioned for the ultimate game, it establishes a functional foundation for future development.

Source: [cs.unc.edu](http://wwwx.cs.unc.edu/Courses/comp585-s11/585GameDesignDocumentTemplate.docx)
