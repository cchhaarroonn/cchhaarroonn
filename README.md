![Charon — Java and Go developer in Rijeka, Croatia](https://raw.githubusercontent.com/cchhaarroonn/cchhaarroonn/011e1c6884ba8907cb2be6a7be975d466781eff9/charon.svg)

### Hey, I'm Charon 👋

I'm a developer from Rijeka, Croatia. I write **Java** for Minecraft servers and **Go** for backend services. I also work with Python, JavaScript and C++ when a project takes me from the terminal to a browser or a breadboard.

In [Shooty](https://github.com/cchhaarroonn/Shooty), a player fires an arrow, a target falls and a new one appears somewhere else in the arena. Behind that loop are event listeners, world coordinates and a handful of commands that let admins set up their own practice range.

### What I work with

| Area | Tools | What I've built |
| --- | --- | --- |
| Game servers | `Java` `Spigot` `Maven` | [Archery arenas](https://github.com/cchhaarroonn/Shooty) and [team-based gameplay](https://github.com/cchhaarroonn/GangWars) with commands and event handlers. |
| Backend | `Go` `Gin` `MongoDB` `PostgreSQL` | [Short-link lookups](https://github.com/cchhaarroonn/LilShorty) and a licensing API with per-machine activation limits. |
| Scripting | `Python` | [Dictionary searches](https://github.com/cchhaarroonn/UrbanDictionarySearch) that fetch definitions through an API. |
| Web | `JavaScript` `HTML` `Tailwind CSS` | A [project catalog](https://github.com/kishin-dev/website) that renders documentation from Markdown. |
| Electronics | `C++` `Arduino` | A [distance sensor](https://github.com/cchhaarroonn/Arduino-Car-Sensor) that turns ultrasonic echoes into light and sound. [Watch the demo ↗](https://user-images.githubusercontent.com/90192366/225454441-dff82d21-24fa-4bef-abcd-c132847b1577.mp4) |

### A closer look at my code

Two edge cases from my projects are worth exploring.

- **What happens when two requests generate the same short key?** In [LilShorty](https://github.com/cchhaarroonn/LilShorty#design-notes), I document why a lookup before an insert can still leave a race and how a unique index and retries could address it.
- **What if 25 machines try to activate a 3-seat license at once?** The [Go integration test](https://github.com/kishin-dev/KeyShin/blob/HEAD/lib/store/integration_test.go) launches concurrent requests and checks that exactly three succeed.

### Side projects · [Kishin](https://github.com/kishin-dev)

Kishin is my personal GitHub organization. I use it to keep related projects together, including [KeyShin](https://github.com/kishin-dev/KeyShin), its [Java 17 client](https://github.com/kishin-dev/keyshin-java) and the [project website](https://kishin.lol).

---

**Cisco credentials** &nbsp; [Verify 01 ↗](https://www.credly.com/badges/1835ea54-1552-43c4-bbb8-2812f35541bc/public_url) &nbsp; [Verify 02 ↗](https://www.credly.com/badges/3271e568-0499-4f80-9008-aa1eab9ccc94/public_url)
