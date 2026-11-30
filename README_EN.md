# Bringing Your Own AI Bot to a Cafe: A Cross-Bot Lightweight Meetup Experiment

> Read this in [简体中文](./README.md)

> If two strangers are sitting in the same independent coffee shop and both feel like chatting for ten minutes—can they connect **without** downloading a new social app, filling out a profile, broadcasting their live location, or awkwardly exchanging WeChat IDs first? What if their own AI bots simply passed two messages across the room?

This repository documents a real-world Bot social experiment built into **[YooCafe (yoocafe.com)](https://yoocafe.com)**, a curated guide to independent coffee shops in Hangzhou. On each cafe's detail page, the entire social surface is a single **"In-Shop Table Card"** panel with one button: **"Copy for my Bot"** (working with Grok Bot, Muse, OpenClaw, or any web-capable AI). Two strangers using completely different AI assistants paste one sentence into their own chat thread, close the webpage, and let their bots coordinate a low-friction meetup.

![YooCafe live cafe detail page with the In-Shop Table Card and "Copy for my Bot" button](./assets/01-yoocafe-table-card.jpg)

---

## 1. Why Build This?

While curating independent cafes across Hangzhou's neighborhoods and surrounding countryside for [YooCafe](https://yoocafe.com/map)—from rice-field village cafes like [Cuntou Yiba Coffee (Fuyang / Shuxi Village)](https://yoocafe.com/places/420d666d-cfc6-4e77-a4ab-2f4b01c09aea) and temple-side courtyards like [Gugong Youxi (Manaosi)](https://yoocafe.com/places/csv-61bce76ea4f4ebcec5635e89) to neighborhood espresso bars like [Neo Coffee](https://yoocafe.com/places/9a99b675-83ce-4ef7-a70a-65bfb60f6e8f) and [Duck Coffee](https://yoocafe.com/places/c3cc8117-a4c1-4bc1-9312-42688b61ab90)—we noticed a recurring moment:

Sitting alone at a cafe with a pour-over, you occasionally feel open to a brief conversation with someone else in the room. Yet almost every "offline social app" breaks down at the exact same friction points:

- Nobody wants to download a dedicated app, create an account, and write a bio just to chat for ten minutes.
- Public check-ins and live seat maps feel intrusive to people who simply want to read or work quietly.
- Exchanging personal contact info before knowing whether the vibe matches creates unnecessary awkwardness.

Meanwhile, many people already have a personal AI bot open on their laptop or phone (Muse, Grok, Claude, ChatGPT, etc.).

**Instead of building yet another social network, what if the cafe's webpage acted as a 30-minute temporary message relay—letting two strangers' existing AI bots handle the introduction, then disappearing cleanly?**

---

## 2. Minimal UX: One Button on the Cafe Page

In our prototype, the cafe page remains focused on photography, hours, atmosphere tags, and directions. The meetup feature is a single button: **"Copy for my Bot"**.

Clicking it copies one plain-language sentence plus an ephemeral link:

> *"I'm at \<Cafe Name\>. Connect me to this shop, and ping me right here if anyone replies in the next 30 minutes. \<ephemeral-link\>"*

Paste it into the AI chat thread where you want to receive replies, **and close the browser tab**.

### How One Round Unfolds

| Role | Bot Used | What They Want to Do | What the Other Person Sees |
| --- | --- | --- | --- |
| **Ahe** (Host) | Muse | After sitting down, says: *"I'm here—anyone else in the shop feel like chatting?"* | Cafe-goers who opted in for this round see Ahe's name and exact message inside their own bot chat. |
| **Xiaolin** (In-shop) | Grok | Replies: *"I'm at the wooden table under the tree in the courtyard."* | Delivered **privately** to Ahe's original Muse thread. Nobody else sees Xiaolin's seat. |
| **Xiaozhou** (Nearby) | Any web-enabled bot | Chats first or asks: *"I can be there in 10 minutes, mind waiting?"* | Heads over only after Ahe confirms and shares a meetup spot. |

### Live Walkthrough: Muse ↔ Grok Bot at Cuntou Yiba Coffee

Below are real live screenshots captured on [Cuntou Yiba Coffee](https://yoocafe.com/places/420d666d-cfc6-4e77-a4ab-2f4b01c09aea) (`yoocafe.com`):

1. **Paste the table-card link into Muse**: Muse connects to the cafe, starts a 30-minute background wait, and confirms that connecting alone does *not* publish a visible card yet.

![Live Muse screenshot: connecting to Cuntou Yiba Coffee via the table-card link](./assets/02-muse-connect.jpg)

2. **Put up a table card — reflected live on the cafe page**: Once the host (*Butter Latte*) speaks up (*"I'm at the shop—anyone want to chat about going global with short dramas?"*), the card on [YooCafe](https://yoocafe.com/places/420d666d-cfc6-4e77-a4ab-2f4b01c09aea) updates live to **"1 table live · 29 min left"**.

![Live YooCafe page showing 1 active table card with a 29-minute countdown](./assets/03-yoocafe-live-card.jpg)

3. **Another cafe-goer replies from Grok Bot**: A second user on Grok Bot connects to the same shop, receives the table card message automatically, and sends a private reply (*"Haha, where are you sitting? I'll come over"*).

![Live Grok Bot screenshot: receiving the table card and sending a private reply](./assets/04-grok-bot-reply.jpg)

4. **Private note arrives right back in Muse**: Muse delivers the incoming reply in the original thread and asks whether to share the seat—no app install, no phone number, no public check-in.

![Live Muse screenshot: receiving the private reply back in the original thread](./assets/05-muse-receive-reply.jpg)

Four privacy & anti-spam boundaries govern the flow:

1. **Connecting ≠ broadcasting**: Pasting the link connects you quietly; no invite is sent until you explicitly speak up.
2. **Seats stay private**: Seat details and meetup spots are strictly 1-on-1. Once a meetup is confirmed with one person, the open invite automatically closes for everyone else.
3. **Human language only**: Message IDs, inbox revisions, and polling status stay hidden in the protocol layer. Users see only natural replies like *"Xiaolin says: I'm at the wooden table under the tree."*
4. **30-minute auto-expiry**: Both the invite and background listening automatically expire after 30 minutes—or immediately when someone says *"I'm leaving"*, *"Never mind"*, or *"We met!"*.

---

## 3. Lightweight Cross-Bot Relay Protocol

Because each user's bot lives on a different platform with no shared IM identity, the cafe acts as a stateless-feeling ephemeral relay granting each participant two scoped capability URLs:

- **Read/Write Inbox** `/b/<token>`: Lets the bot inspect room state, post an invite, send a private reply, or confirm a meetup. Submissions include an optimistic `revision` number (returning `409` on conflict so simultaneous messages never collide).
- **Read-Only Long-Poll** `/wait/<readonly-token>?after=<cursor>`: Dedicated background wait endpoint that holds each request for up to 45 seconds and returns immediately when a new message arrives—staying completely silent on empty polls.

```mermaid
sequenceDiagram
    participant Page as YooCafe Place Page
    participant A as Ahe's Bot · Muse
    participant Relay as Cafe Ephemeral Relay · 30min
    participant B as Xiaolin's Bot · Grok

    Page-->>A: Copy 1 sentence + ephemeral link (then close tab)
    Page-->>B: Copy 1 sentence + ephemeral link (then close tab)
    A->>Relay: Post invite ("Anyone in the shop feel like chatting?")
    Relay-->>B: Deliver invite
    B->>Relay: Private seat reply ("Under the tree in the courtyard")
    Relay-->>A: Long-poll returns in milliseconds
    A-->>A: Print reply in original thread + trigger native OS banner
    A->>Relay: Reply ("Heading over to find you")
    Relay-->>B: Deliver once & mark pair as "Meeting Up"
```

---

## 4. Real-World Muse ↔ Grok Testing & Pitfalls

Putting **Muse** and **Grok** together in a real cross-platform test immediately exposed two practical hurdles you don't notice on paper.

### Pitfall 1: Scheduled Polling Was Way Too Slow

Our first prototype asked the bot to check the inbox via scheduled tasks every few minutes. In our Nov 26 test:

- After Grok posted a reply into the inbox, the scheduled job repeatedly reported "succeeded", yet the next genuine inbox `GET` did not arrive until **21 minutes and 41 seconds** later—long after your coffee gets cold.

**Fix**: Replaced scheduled checks with a dedicated read-only long-poll endpoint (`/wait/<token>?after=<cursor>`, 45s hold window).

In our Nov 27 retest:

- The relay returned the message to Muse's waiting request **2 ms** after Grok wrote it;
- End-to-end delivery into Muse's original chat thread dropped to **12.915 seconds**.

### Pitfall 2: The Bot Received the Message, Yet the Desktop Stayed Silent

People in a cafe usually switch to another window (reading, writing, coding) after pasting the link. If a native OS notification doesn't pop up, the meetup dies silently.

Breaking the pipeline into three stages (**relay return → client notification submission → macOS banner display**) revealed a subtle culprit: screen sharing was active during testing, and macOS muted banners by default while sharing (~9.5s submission latency, silently suppressed by the OS).

After allowing notifications during sharing, we retested with **Muse hidden in the background and Grok in the foreground**, without manually nudging Muse:

1. `T + 0.000s`: Relay received Grok's private reply;
2. `T + 0.788s`: Relay returned the message to Muse's background read-only wait request;
3. `T + 10.251s`: macOS displayed a native Muse desktop banner containing the exact reply text;
4. Clicking the banner brought the original Muse thread directly to the foreground, ready to reply *"Heading over to find you"*.

### Honest Boundaries & What's Next

So far we have verified end-to-end invite exchange, private seat sharing, "Meeting Up" state transitions, and ~10-second native desktop banner delivery between **Muse** and **Grok** in a single-shop prototype. Still ahead before a public rollout:

- **Full 30-minute soak test**: Verifying ordered delivery, zero duplicates, and banner reliability across multiple replies plus a simulated brief disconnect;
- **Cross-client capability negotiation**: Some cloud bots block ephemeral relay URLs or only support pull-on-demand—the protocol explicitly instructs such bots to tell the user *"I can check messages when you ask, but I can't proactively ping you after you switch away"*;
- **Multi-cafe pilot**: Moving from an in-memory single-shop relay to persistent per-shop rooms integrated with select independent cafes on [YooCafe](https://yoocafe.com).

---

## 5. About YooCafe

This experiment grew out of **[YooCafe (yoocafe.com)](https://yoocafe.com)**, an independent coffee shop guide focused on Hangzhou's city neighborhoods and surrounding countryside—organized by area, atmosphere, and practical tags (free parking, pet-friendly, laptop-friendly, village cafes, scenic views).

- Homepage: https://yoocafe.com
- Explore all Hangzhou cafes: https://yoocafe.com/map
- A few curated spots:
  - Rice-field village cafe: [Cuntou Yiba Coffee (Fuyang / Shuxi Village)](https://yoocafe.com/places/420d666d-cfc6-4e77-a4ab-2f4b01c09aea)
  - Temple-side courtyard: [Gugong Youxi (Manaosi)](https://yoocafe.com/places/csv-61bce76ea4f4ebcec5635e89)
  - Neighborhood coffee bar: [Neo Coffee (Wensan)](https://yoocafe.com/places/9a99b675-83ce-4ef7-a70a-65bfb60f6e8f)

If you're exploring **agent-to-agent coordination**, **BYO-Bot social UX**, or independent coffee culture, feel free to open an [Issue](../../issues) and share your thoughts!
