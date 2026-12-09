<picture>  
<source media="(prefers-color-scheme: dark)" srcset="https://i.imgur.com/8qsV6MH.png">  
<source media="(prefers-color-scheme: light)" srcset="https://i.imgur.com/4cpzGnB.png">  
<img src="https://i.imgur.com/8qsV6MH.png" width="200">  
</picture>

The first custom emulation frontend for Nintendo Switch. A controller-first interface built for performance and simplicity.

 [![Homepage](https://img.shields.io/badge/Homepage-009BD5.svg?style=for-the-badge&logo=Homepage&logoColor=white)](https://ticoverse.com) [![Discord](https://img.shields.io/badge/Discord-5865F2.svg?style=for-the-badge&logo=Discord&logoColor=white)](https://discord.gg/DPgXGqJMkJ) [![Ko-fi](https://img.shields.io/badge/Kofi-FF6433.svg?style=for-the-badge&logo=Ko-fi&logoColor=white)](https://ko-fi.com/ticoverse)

---

## What is tico?

tico is a game launcher that supports libretro cores and custom emulators.

It organizes your games automatically, manages assets, and launches everything from one place. No file browsers, no fragmented tools, no config menus. Just pick a game and play.

---

### Screenshots

![Homescreen](https://github.com/ticohq/tico/blob/main/images/homescreen.webp?raw=true)

![Launch Consoles](https://github.com/ticohq/tico/blob/main/images/game-launch.webp?raw=true)

---

## This repository

- Release distribution
- Update tracking
- Issue reporting

---

## Legal

tico does not include ROMs, BIOS files, system firmware, DRM circumvention tools, or emulator cores. Users are responsible for legal ownership of their games and compliance with local laws.

Full license at [ticoverse.com/license](https://ticoverse.com/license).

---

*tico is an independent homebrew project. Not affiliated with Nintendo, Sony, or any console manufacturer. Nintendo Switch is a trademark of Nintendo Co., Ltd.*

## Breaking Changes

### Migration from v1.x to v2.0

v2.0 is a major release with several breaking changes.
**Please read this section carefully before upgrading.**

#### 1. Package rename
```java
// Before (v1)
import com.example.old.tico;
// After (v2)
import com.example.tico;
```

#### 2. Database migration
Run the migration script: `flyway migrate`

#### 3. API response shape
`{ data: {...} }` → `{ items: [...] }` (paginated)

See [MIGRATION-v2.md](MIGRATION-v2.md) for full details.


## Spring Profiles

### Built-in profiles
| Profile | Purpose | Active By |
|---------|---------|-----------|
| `dev` | Local development | IDE / `SPRING_PROFILES_ACTIVE=dev` |
| `test` | Unit/integration tests | JUnit auto-activates |
| `staging` | Pre-production verification | K8s namespace |
| `prod` | Live production | Default |

### Profile-specific config
```
src/main/resources/
├── application.yaml          # shared defaults
├── application-dev.yaml       # dev overrides (SQLite, verbose logging)
├── application-test.yaml      # test overrides (H2, disabled async)
├── application-staging.yaml   # staging overrides
└── application-prod.yaml      # prod overrides (Postgres, WARN logging)
```

### Profile in code
```java
@Profile("dev")
@Component
public class DevDataSeeder implements DataSeeder {
    // Loads demo data on startup
}
```

### Activate
```bash
java -jar tico.jar --spring.profiles.active=staging
```
