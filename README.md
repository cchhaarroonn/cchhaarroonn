# Charon

**Java & Go developer · Rijeka, Croatia**

I build Minecraft server plugins and the services behind them. At [Kishin](https://github.com/kishin-dev), that work spans a Go licensing API, a Java client and the documentation developers use to connect the two.

## Inside KeyShin

What happens when **25 machines try to activate a license with only 3 slots**? That's the scenario behind [TestConcurrentActivations](https://github.com/kishin-dev/KeyShin/blob/HEAD/lib/store/integration_test.go). It's a good place to start reading the code.

| Project | What to look for |
| --- | --- |
| [KeyShin](https://github.com/kishin-dev/KeyShin) · Go, PostgreSQL | Follow a license from issuance through machine activation, expiry and revocation. |
| [keyshin-java](https://github.com/kishin-dev/keyshin-java) · Java 17 | A dependency-free client with two ways to handle failure. [The tests](https://github.com/kishin-dev/keyshin-java/blob/HEAD/src/test/java/lol/kishin/keyshin/KeyShinClientTest.java) show how callers can distinguish a rejected key from an unreachable server. |
| [Kishin website](https://github.com/kishin-dev/website) · JavaScript | A static project catalog with Markdown documentation and a generated plugin reference. |

## More projects

- **[Shooty](https://github.com/cchhaarroonn/Shooty)** · A Minecraft archery arena. Set the boundaries, join a world and shoot targets that respawn at random positions.
- **[LilShorty](https://github.com/cchhaarroonn/LilShorty)** · A Go and MongoDB exercise in mapping short keys to links and handling duplicate submissions.
- **[Ultrasonic distance sensor](https://github.com/cchhaarroonn/Arduino-Car-Sensor)** · An Arduino prototype that turns echo timing into light and sound. Includes a wiring diagram and video.

---

[Explore Kishin](https://kishin.lol) · [Cisco credential 1](https://www.credly.com/badges/1835ea54-1552-43c4-bbb8-2812f35541bc/public_url) · [Cisco credential 2](https://www.credly.com/badges/3271e568-0499-4f80-9008-aa1eab9ccc94/public_url)
