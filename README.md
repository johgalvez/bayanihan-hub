# BayaniHan Team Hub (GitHub Pages + Firebase)

Guests can view the site without an account. Signed-in **members** can register as volunteers, comment and share stories. **Admins** (listed in Firestore `admins`) can edit the site, approve or delete volunteers, publish stories and moderate comments.

## 1. Firebase setup (one time)

1. **Authentication**: Build → Authentication → Sign-in method → enable **Email/Password** (and **Google** if you want).
2. **Authorized domain**: Authentication → Settings → Authorized domains → **Add domain** → `YOUR-GITHUB-USERNAME.github.io`
3. **Firestore rules**: Build → Firestore Database → **Rules** → delete everything, paste the contents of `firestore.rules`, click **Publish**.
4. **Storage** (for photo and video uploads): Build → Storage → Get started. If Firebase asks you to move to the Blaze plan, you can upgrade (it has a free monthly allowance; set a budget alert) or skip Storage. Without Storage the site works, but uploads are switched off. If you enable it: Storage → **Rules** → paste `storage.rules` → **Publish**.
5. **Admins**: Firestore → collection `admins` → one document per admin. The document ID is the person's **User UID** from Authentication → Users. Add a field `role` = `admin`.

## 2. Put the site on GitHub Pages

1. On github.com click **New repository**, name it `bayanihan-hub`, make it **Public**, click **Create repository**.
2. Click **uploading an existing file**, drag in **everything in this folder** (`index.html`, `seed.json`, the `img` and `deck` folders, `demo.mp4`, `demo5.mp4`), then **Commit changes**.
   - The folders must keep their names. If drag-and-drop flattens them, upload with GitHub Desktop instead.
3. Repository **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save**.
4. After a minute your site is at `https://YOUR-GITHUB-USERNAME.github.io/bayanihan-hub/`.

## 3. First sign-in

1. Open the site, click **Sign in**, and sign in with the account you added to `admins`. The header shows **Admin**.
2. Optional: on **More → Join us**, scroll to *Volunteer applications* and click **Load 50 sample volunteers** (click twice). Remove them later with **Remove sample data**.
3. Click **Edit site** to change any text, image, list, video or the pitch deck, then **Save for everyone**.

## Notes

- Opening `index.html` straight from your computer will not sign you in; use the GitHub Pages address.
- The files `firestore.rules` and `storage.rules` are what protect the data. Do not loosen them.
- Never put passwords in these files. The Firebase config inside `index.html` is meant to be public.
- To add a new admin later: they create an account on the site, you copy their UID from Authentication → Users, and add `admins/<UID>`.
