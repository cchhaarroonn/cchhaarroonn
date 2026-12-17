![Charon — Java & Go developer at Kishin, Rijeka, Croatia](./charon.svg)

<p align="center"><a href="https://github.com/kishin-dev"><b>✦ Kishin</b></a> &nbsp; · &nbsp; <a href="https://kishin.lol">Project hub ↗</a> &nbsp; · &nbsp; <a href="https://github.com/kishin-dev/keyshin-java#installation">Java quickstart ↗</a></p>

I build Minecraft plugins and the services behind them. In [KeyShin](https://github.com/kishin-dev/KeyShin) the API has to enforce license limits even when requests arrive together.

> **What if 25 machines try to activate a 3-seat license at once?**
>
> Exactly three should get in. [The Go integration test](https://github.com/kishin-dev/KeyShin/blob/HEAD/lib/store/integration_test.go) launches 25 concurrent requests, waits for all of them and counts the successful activations.

### ✦ Inside Kishin

| Project | Under the hood |
| --- | --- |
| **[KeyShin](https://github.com/kishin-dev/KeyShin)** | `Go` `PostgreSQL` &nbsp; Issue keys, track machine activations and revoke access from a dashboard. |
| **[keyshin-java](https://github.com/kishin-dev/keyshin-java)** | `Java 17` &nbsp; A dependency-free client. [See how it handles](https://github.com/kishin-dev/keyshin-java/blob/HEAD/src/test/java/lol/kishin/keyshin/KeyShinClientTest.java) an invalid key versus an unreachable server. |
| **[Kishin web](https://github.com/kishin-dev/website)** | `JavaScript` `Tailwind` &nbsp; A static project catalog with Markdown docs and a generated plugin reference. |

### Beyond licensing

**[Shooty](https://github.com/cchhaarroonn/Shooty)** · Build an archery arena in Minecraft and practice against respawning targets.  
**[LilShorty](https://github.com/cchhaarroonn/LilShorty)** · Trace a six-character link key from a Gin request to MongoDB.  
**[Proximity sensor](https://github.com/cchhaarroonn/Arduino-Car-Sensor)** · Turn ultrasonic echoes into light and sound. [Watch the demo ↗](https://user-images.githubusercontent.com/90192366/225454441-dff82d21-24fa-4bef-abcd-c132847b1577.mp4)

---

**Cisco credentials** &nbsp; [Verify 01 ↗](https://www.credly.com/badges/1835ea54-1552-43c4-bbb8-2812f35541bc/public_url) &nbsp; [Verify 02 ↗](https://www.credly.com/badges/3271e568-0499-4f80-9008-aa1eab9ccc94/public_url)
