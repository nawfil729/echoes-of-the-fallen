MULTIPLAYER ARCHITECTURE

ECHOES OF THE FALLEN

1. Purpose

ECHOES OF THE FALLEN must support both single-player and cooperative multiplayer.

Multiplayer is a core part of the game's identity, not an unrelated feature.

2. Game Modes

Single-player

- One human player.
- AI-controlled companions.
- Persistent companion memories.
- Permanent companion death.
- Echo encounters.

Cooperative Multiplayer

- Two players in the initial prototype.
- Players explore the same dungeon.
- Each player can have AI companions.
- Players cooperate during combat and exploration.
- Companion memories remain meaningful.

3. Initial Networking Model

The proposed prototype will evaluate a host-authoritative architecture.

One player hosts the session, and another player joins.

The host is responsible for coordinating important shared game state.

The final networking design will be decided by the technical lead after testing.

4. Shared Game State

The multiplayer system must coordinate:

- Player positions.
- Player actions.
- Combat events.
- Enemy states.
- Companion behavior.
- Important memory events.
- Companion death events.

5. Companion Memory

Companion memories should be associated with the correct character and player interactions.

The game must avoid incorrectly assigning one player's experiences to another player's companion.

6. Persistence

The prototype should save important character information, including:

- Character identity.
- Personality traits.
- Memory records.
- Alive or dead status.
- Echo information.

7. Initial Prototype Goals

- Start a single-player adventure.
- Start a two-player cooperative adventure.
- Complete a small dungeon.
- Synchronize basic combat and companion events.
- Save companion memories.
- Load memories in a later session.
- Encounter a fallen companion as an Echo.

8. Future Possibilities

After the initial prototype is successful:

- Larger cooperative groups.
- Improved matchmaking.
- Dedicated servers.
- Cross-platform multiplayer.
- Shared Echo Network.

These features are future ambitions, not current commitments.

9. Technical Requirements

The technical team should evaluate:

- Godot multiplayer capabilities.
- Network synchronization.
- Session hosting.
- Save data integrity.
- Connection recovery.
- Multiplayer testing.

10. Design Principle

Single-player must remain a complete experience.

Multiplayer must provide meaningful cooperation without weakening the companion memory system.

---

Document status: Initial architecture proposal. Technical implementation requires evaluation by the founding programming team.
