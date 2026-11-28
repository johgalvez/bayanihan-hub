# BayaniHan Team Hub: Setup and Maintenance

How the BayaniHan Team Hub website is built, deployed and maintained. For the project itself, see the [README](README.md).

## Who Can Do What on the Hub

| Who | What they can do |
| :--- | :--- |
| **Guests** | View every page without an account: mission, problem, platform, pitch deck, videos, map, impact, plan and team. |
| **Members** (signed in) | Register as a volunteer in four steps, comment on announcements, report abusive comments, and share a testimonial with an optional photo or video. |
| **Admins** (listed in Firestore `admins`) | Edit any text, image, list, video or slide; confirm or decline volunteers; keep private notes; publish stories; post announcements; moderate comments; load or remove sample data. |


## System Architecture

The Team Hub is a **static single-page site**. There is no server code: the page talks to Firebase directly from the browser, and **all protection lives in the Firebase security rules**, not in the page.

```mermaid
flowchart LR
    U[Visitor's browser] -->|HTTPS| P[GitHub Pages<br/>index.html, img/, deck/, videos]
    U -->|Email/Password or Google| A[Firebase Authentication]
    U -->|read / write| F[(Cloud Firestore<br/>guarded by firestore.rules)]
    U -->|photos and videos ≤ 20 MB| S[(Firebase Storage<br/>guarded by storage.rules)]
    A --> F
    A --> S
```

### Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | One self-contained `index.html`: HTML, CSS and vanilla JavaScript, with an animated city-network background, hero carousel, deck viewer and in-page editor |
| **Typography** | [Poppins](https://fonts.google.com/specimen/Poppins) (headings) and [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) (body), from Google Fonts |
| **Auth** | Firebase Authentication `13.4.0`: Email/Password and Google sign-in |
| **Database** | Cloud Firestore, protected by [`firestore.rules`](firestore.rules) |
| **Uploads** | Firebase Storage (optional), protected by [`storage.rules`](storage.rules) |
| **Hosting** | GitHub Pages, deployed from the `main` branch root |

### Site Pages

| Page | What's on it |
| :--- | :--- |
| **Home** | Hero carousel, headline stats, mission and values |
| **About** | Mission, vision, objective and the story behind the project |
| **Project** | The problem, the solution and the seven-stage pipeline |
| **App** | Core features and the five user groups, with swipeable phone screens |
| **Videos** | The app demo, the prototype walkthrough and testimonials (written or video) |
| **News** | Announcements and comments, with abuse reporting |
| **Map** | Volunteers per barangay and the `32` safe places |
| **Impact** | Targets, who benefits, safeguards and risks |
| **Plan** | Six-month roadmap, budget and partners |
| **Team** | Team cards and the journey timeline |
| **Join** | Recruitment pitch, volunteer duties, four-step registration and the volunteer wall |

Grouped navigation with **search** is built in. Try “budget”, “register” or “timeline”.

### Firestore Collections

| Collection | Who can read | Who can write | Holds |
| :--- | :--- | :--- | :--- |
| `admins/{uid}` | That user, admins | Nobody (console only) | The admin list |
| `profiles/{uid}` | Everyone | That user (`name` only, `≤ 60` chars) | Public display names for comments |
| `site/{doc}` | Everyone | Admins | All editable site content |
| `approvals/{uid}` | Everyone | Admins | Volunteer confirm / decline decisions |
| `pubstories/{id}` | Everyone | Admins | Published testimonials |
| `announcements/{id}` | Everyone | Admins | News posts |
| `volunteers/{uid}` | That user, admins | That user, admins | **Private** volunteer applications |
| `stories/{uid}` | That user, admins | That user, admins | **Private** submitted stories awaiting review |
| `adminnotes/{uid}` | Admins | Admins | Internal notes on volunteers |
| `comments/{uid}` | Everyone | That user (`≤ 200` items), admins | Comment threads |
| `flags/{uid}` | That user, admins | That user, admins | Reports of abusive comments |

**Storage** accepts **images and videos only**, under `uploads/{uid}/`, at most `20 MB` per file, written only by the signed-in owner.

### How a Testimonial Gets Published

```mermaid
sequenceDiagram
    participant M as Member
    participant H as Hub (index.html)
    participant FS as Firestore
    participant A as Admin
    M->>H: Write story, add optional photo or video
    H->>FS: Save to stories/{uid} (private)
    A->>FS: Review the story
    A->>FS: Publish to pubstories/{id}
    FS-->>H: Story appears on the Videos page
    Note over M,FS: Editing a story sends it back for review
```

---

## Run It Yourself

### 1. Firebase Setup (one time)

1. **Authentication**: Build → Authentication → Sign-in method → enable **Email/Password** (and **Google** if you want).
2. **Authorized domain**: Authentication → Settings → Authorized domains → **Add domain** → `YOUR-GITHUB-USERNAME.github.io`
3. **Firestore rules**: Build → Firestore Database → **Rules** → delete everything, paste the contents of [`firestore.rules`](firestore.rules), click **Publish**.
4. **Storage** (for photo and video uploads): Build → Storage → Get started. If Firebase asks you to move to the Blaze plan, you can upgrade (it has a free monthly allowance; set a budget alert) or skip Storage. Without Storage the site works, but uploads are switched off. If you enable it: Storage → **Rules** → paste [`storage.rules`](storage.rules) → **Publish**.
5. **Admins**: Firestore → collection `admins` → one document per admin. The document ID is the person's **User UID** from Authentication → Users. Add a field `role` = `admin`.

### 2. Put the Site on GitHub Pages

1. On github.com click **New repository**, name it `bayanihan-hub`, make it **Public**, click **Create repository**.
2. Click **uploading an existing file**, drag in **everything in this folder** (`index.html`, `seed.json`, the `img` and `deck` folders, `demo.mp4`, `demo5.mp4`), then **Commit changes**.
   - The folders must keep their names. If drag-and-drop flattens them, upload with GitHub Desktop or the command line instead:

   ```bash
   git clone https://github.com/YOUR-GITHUB-USERNAME/bayanihan-hub.git
   cd bayanihan-hub
   # copy the project files in, then:
   git add .
   git commit -m "Add BayaniHan Team Hub"
   git push
   ```

3. Repository **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save**.
4. After a minute your site is at `https://YOUR-GITHUB-USERNAME.github.io/bayanihan-hub/`.

### 3. First Sign-In

1. Open the site, click **Sign in**, and sign in with the account you added to `admins`. The header shows **Admin**.
2. *Optional*: on **More → Join us**, scroll to *Volunteer applications* and click **Load 50 sample volunteers** (click twice). Remove them later with **Remove sample data**.
3. Click **Edit site** to change any text, image, list, video or the pitch deck, then **Save for everyone**.

### 4. Everyday Admin Tasks

| Task | How |
| :--- | :--- |
| **Edit the site** | Click **Edit site**, then click any outlined text or image, or use the **Edit** buttons on lists. Press **Save for everyone** when done. |
| **Write long text** | Long fields are plain text. Start a line with `# ` to make a heading. |
| **Confirm a volunteer** | On **Join us → Volunteer applications**, open an application, then confirm, decline or ask for more information. Minors are marked *guardian consent needed*. |
| **Publish a testimonial** | Review submitted stories and publish the ones with consent. Editing a story sends it back for review. |
| **Post news** | Add an announcement on the **News** page. Members can comment; admins moderate comments and review reports. |
| **Add a new admin** | They create an account on the site → copy their UID from **Authentication → Users** → add a document `admins/<UID>` with `role` = `admin`. |
| **Remove demo data** | Click **Remove sample data** before launch. Sample records are flagged `"sample": true`. |

### Troubleshooting

| Problem | Fix |
| :--- | :--- |
| Sign-in does nothing when opening `index.html` from your computer | Use the GitHub Pages address. Firebase only allows sign-in from authorized domains. |
| Sign-in works locally but fails on the live site | Add `YOUR-GITHUB-USERNAME.github.io` under Authentication → Settings → Authorized domains. |
| The header doesn't show **Admin** | Check the document ID in `admins` is exactly the user's UID (not their email). |
| Uploads are switched off | Storage isn't enabled, or `storage.rules` wasn't published. |
| *"Announcements could not be loaded"* | Check your connection, then confirm `firestore.rules` was published. |
| Images or slides are missing | The `img/` and `deck/` folders were flattened on upload. Re-upload them with their folder names. |

---

## Repository Structure

```text
bayanihan-hub/
├── index.html          # The whole site: pages, styles, Firebase logic, admin editor
├── seed.json           # 50 sample volunteers, 42 approvals and 1 announcement (demo data)
├── firestore.rules     # Firestore security rules: paste into the Firebase console
├── storage.rules       # Storage rules: images/videos only, ≤ 20 MB, owner writes
├── demo.mp4            # Prototype walkthrough (City Intelligence Interface)
├── demo5.mp4           # Five-minute BayaniHan app demo
├── deck/               # Pitch deck, 26 slides (s-01.jpg … s-26.jpg, 1600×900)
└── img/                # Logo, photos, maps and app screenshots
    ├── logo.png                            # BayaniHan logo
    ├── street_day.jpg, night1/2.jpg        # Hero and problem photos
    ├── crowd.jpg, path.jpg                 # Join-us and pilot photos
    ├── naga_map.jpg, naga_vi.jpg           # Street map and vulnerability index map
    ├── web_dash.jpg, web_map.jpg           # Web dashboard and safety map
    ├── poster.jpg, demo5_poster.jpg        # Video posters
    ├── x0_login.jpg                        # Sign-in screen
    ├── r*_*.jpg                            # Residents and youth screens
    ├── v*_*.jpg                            # Youth volunteer screens
    ├── b*_*.jpg                            # Barangay and SK screens
    ├── o*_*.jpg                            # City office screens
    └── s*_*.jpg                            # Council and admin screens
```

---

## Security Notes for Maintainers

- Opening `index.html` straight from your computer will **not** sign you in; use the GitHub Pages address.
- `firestore.rules` and `storage.rules` are what protect the data. **Do not loosen them.**
- Never put passwords in these files. The Firebase config inside `index.html` is meant to be public.
- Sample volunteers in `seed.json` are flagged `"sample": true` and use placeholder phone numbers. Remove them before launch.

