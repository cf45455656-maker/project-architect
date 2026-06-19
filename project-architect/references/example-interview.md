# Example Interview

This is a complete example of an interview session. Use it as a reference for tone, pacing, and depth.

---

## Scenario

User says: "I want to build a bookmark manager"

---

## Interview

### Section 1: Product Definition

**AI:** A bookmark manager — got it. Let me make sure I understand. When you say bookmark manager, do you mean:

(A) A browser extension that saves web pages
(B) A standalone web app for organizing links
(C) A mobile app for saving articles to read later

**User:** B, a web app. I want to save links and organize them with tags.

**AI:** Great. So a web-based bookmark manager with tag organization. Let's call it "LinkVault" for now. Does that work?

**User:** Yeah, LinkVault is fine.

**Recorded:**
- Product name: LinkVault
- One-line description: A web app for saving and organizing bookmarks with tags

---

### Section 2: Target Users

**AI:** Who is this for? Is it:

(A) Just for yourself (personal tool)
(B) For a team to share bookmarks
(C) For the public to use

**User:** Just for me, personal use.

**Recorded:**
- Target users: Individual user (personal tool)

---

### Section 3: Usage Context

**AI:** Where and how do you see yourself using this?

**User:** Mostly on my desktop browser. When I'm reading articles and want to save them for later.

**AI:** So desktop-first, used during reading sessions. How often?

**User:** A few times a week.

**Recorded:**
- Primary device: Desktop
- Usage scenario: Saving articles during reading sessions
- Usage frequency: A few times per week
- User mode: Single-user

---

### Section 4: User Pain Points

**AI:** What's wrong with your current approach? How do you save bookmarks now?

**User:** I use the browser's built-in bookmark feature, but it's a mess. I have hundreds of bookmarks in a flat list and can never find anything.

**AI:** So the main pain is organization — too many bookmarks, no good way to categorize and search them?

**User:** Exactly.

**Recorded:**
- Pain point: Browser bookmarks are unorganized, hard to search, become a flat mess over time

---

### Section 5: Core Value

**AI:** So LinkVault solves this by letting you tag and search bookmarks easily. Is the core value "find any saved link in seconds"?

**User:** Yes, that's it.

**Recorded:**
- Core value: Find any saved link in seconds through tags and search

---

### Section 6: MVP Scope

**AI:** What are the absolute must-haves for v1? If you could only ship 3 things, what would they be?

**User:** Save a link with a title and tags. Search by tag. See all my bookmarks in a list.

**AI:** That's a clean v1. Anything else you'd want on day one?

**User:** Maybe edit and delete bookmarks?

**AI:** Got it. So: save, list, search, edit, delete. That's 5 features — solid for v1.

**Recorded:**
- MVP features: Save bookmark, List all bookmarks, Search by tag, Edit bookmark, Delete bookmark

---

### Section 7: Non-Goals

**AI:** What should we NOT build in v1? Things that would be nice but would slow us down?

**User:** I was thinking about sharing collections with others, but that can wait.

**AI:** Good call. What about:

- Import/export bookmarks from browser?
- AI-powered auto-tagging?
- Browser extension?

**User:** All of those can wait. Let's keep v1 simple.

**Recorded:**
- Non-goals: Sharing, import/export, AI auto-tagging, browser extension

---

### Section 8: Core Features

**AI:** Let's go deeper on each feature.

**Save Bookmark:**
- User pastes a URL, enters a title, adds tags
- System fetches the page title automatically if user leaves title blank
- Acceptance: bookmark appears in the list with correct title and tags

**List Bookmarks:**
- User sees all bookmarks sorted by newest first
- Each bookmark shows title, URL, tags, and save date
- Acceptance: all saved bookmarks are displayed correctly

**Search by Tag:**
- User clicks a tag or types in search box
- System filters bookmarks to matching tags
- Acceptance: only bookmarks with the selected tag are shown

**Edit Bookmark:**
- User clicks edit on a bookmark, changes title or tags, saves
- Acceptance: changes are reflected immediately in the list

**Delete Bookmark:**
- User clicks delete, confirms, bookmark is removed
- Acceptance: bookmark no longer appears in the list

**User:** That looks right.

**Recorded:**
- All 5 features with user actions, system behavior, and acceptance criteria

---

### Section 9: Feature Priority

**AI:** All 5 are in MVP, so they're all P0. Agreed?

**User:** Yes, all P0.

**Recorded:**
- All features: P0

---

### Section 10: Technical Constraints

**AI:** Any tech preferences? Language, framework, hosting?

**User:** I'd like to use Next.js and deploy on Vercel. SQLite for the database is fine.

**AI:** Any existing APIs or systems to integrate with?

**User:** No, it's standalone.

**Recorded:**
- Preferred stack: Next.js, SQLite
- Hosting: Vercel
- Integrations: None
- Timeline: None

---

### Section 11: User Flow

**AI:** Let me sketch the flow. Tell me if this matches your vision:

```
Landing Page → Add Bookmark (paste URL + tags)
     ↓
Bookmark List (all bookmarks, sorted by newest)
     ↓
Search/Filter by tag
     ↓
Click bookmark → View detail / Edit / Delete
```

**User:** That's exactly it. Simple.

**Recorded:**
- Pages: Landing, Bookmark List, Add Bookmark, Bookmark Detail
- Flow: Landing → Add → List → Search → Detail/Edit/Delete

---

### Section 12: Success Metrics

**AI:** How will you know LinkVault is working well?

**User:** If I can find any bookmark I saved within 10 seconds.

**AI:** Great metric. Anything else?

**User:** If I actually use it instead of browser bookmarks — so maybe track how many bookmarks I save per week.

**Recorded:**
- Metric 1: Time to find any bookmark — target: under 10 seconds
- Metric 2: Bookmarks saved per week — target: more than 5

---

## Interview Complete

**AI:** Here's what I collected:

- **Product:** LinkVault — web app for saving and organizing bookmarks with tags
- **Users:** You (personal use)
- **Context:** Desktop, during reading sessions, a few times per week
- **Pain:** Browser bookmarks are a mess
- **Value:** Find any saved link in seconds
- **MVP:** Save, list, search by tag, edit, delete
- **Non-goals:** Sharing, import/export, AI tagging, browser extension
- **Tech:** Next.js, SQLite, Vercel
- **Flow:** Landing → Add → List → Search → Detail
- **Metrics:** Find time <10s, >5 saves/week

Shall I generate the Spec?

**User:** Yes, go ahead.

---

## Generated Spec

[The skill would then generate the spec.md following the template in spec-template.md]

---

## Notes on Interview Technique

1. **One topic at a time** — The AI never dumped all questions. It worked through one section, confirmed, then moved on.

2. **Proposed options when vague** — Instead of asking open-ended questions, the AI offered 2-3 concrete choices. This is faster and produces better answers.

3. **Summarized before moving on** — Each section ended with a clear "here's what I recorded" confirmation.

4. **Quick mode trigger** — If the user had said "Next.js bookmark app with tags, save and search, deploy on Vercel", the AI could have filled in most sections and only asked about missing pieces (non-goals, success metrics, user flow).

5. **Respected the user's pace** — The AI didn't push for more detail than the user wanted to give. When the user said "simple", the AI kept it simple.
