# Explanation

Documents that say why SteamSelfGifter is built the way it is: the design, its
reasons and its trade-offs.

- [Backend architecture](backend-architecture.md): the layers, the two entry
  points, the automation cycle, eligibility, safety checks and the Steam
  cool-down.
- [Security model](security.md): what running without authentication exposes,
  what the SteamGifts session is worth and what follows for a deployment.
- [Toolchain decisions](toolchain-decisions.md): why some dependencies are
  held back and when to revisit them, and why one lint rule has no exceptions.
