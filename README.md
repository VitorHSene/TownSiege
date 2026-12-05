# TownSiege

A territory siege mod for Hytale, made in the first weeks of Early Access while I was learning the server API. Built on top of the SimpleClaims mod, which it needs to run.

## How it works

- A player places the siege banner within 40 blocks of a claim owned by another party. That starts a siege: the placer's party attacks, the claim owner's party defends.
- The siege lasts 24 minutes. Every 3 minutes the banner is active for 1 minute, and players within 40 blocks of it earn 10 points every 300 ticks.
- A kill is worth 100 points.
- When time runs out, the team with more points wins. If the attackers win, the claim goes to their party. A tie changes nothing.
- While a siege is on, blocks near the banner can't be broken, except by defenders inside their own claim.

The banner is a placeholder for now (`Furniture_Temple_Light_Brazier`).

## Tests

The siege rules (`Siege`, `SiegeManager`, `Team`) don't depend on Hytale, so they're covered by JUnit tests in `TownsSiegeTest`. Time comes from a `TimeProvider`, and the tests use a fake clock to move through banner windows and the end of the siege without waiting.

```
./gradlew test
```

## Build

```
./gradlew build
```

Compiling needs `libs/SimpleClaims.jar`. Put the jar from `build/libs` and SimpleClaims in the server's `mods` folder. `/siege info` shows the current siege.
