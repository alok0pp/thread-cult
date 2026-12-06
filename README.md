# Thread Cult

Ye website ek hi file me hai — `index.html`. Koi build step nahi,
koi package install nahi. File kholo, website chalegi.

## Files

- `index.html` — poori website (design, text, sab kuch isi me hai)
- `README.md` — ye wali file
- `.gitignore` — Git ko batata hai kaun si local files upload nahi karni

## Apne computer par chalao

Sabse aasan: `index.html` par double-click karo, browser me khul jayegi.

Local server se chalana ho to is folder me terminal khol kar:

```bash
python3 -m http.server 8000
```

Phir browser me `http://localhost:8000` kholo. Band karne ke liye
terminal me Ctrl+C dabao.

## GitHub Pages par live karo (free)

1. Ye teeno files GitHub repository ke root me upload karo
   (Add file → Upload files → drag-drop → Commit changes).
2. Repository me **Settings → Pages** kholo.
3. **Source** me "Deploy from a branch" chuno, branch `main` aur
   folder `/(root)` rakho, **Save** dabao.
4. 1–2 minute me site live hogi:
   `https://<tumhara-github-username>.github.io/<repository-ka-naam>/`

Note: private repository par GitHub Pages free plan me nahi chalta —
Pages ke liye repository public rakho, ya neeche wala Vercel/Netlify
tareeka use karo.

## Vercel par live karo

1. [vercel.com](https://vercel.com) par login karo.
2. **Add New → Project** me ye GitHub repository import karo.
3. Framework preset "Other" rakho, build command khaali chhodo,
   **Deploy** dabao. Koi setting badalne ki zaroorat nahi — static
   `index.html` seedha serve ho jati hai.

## Netlify par live karo

1. [netlify.com](https://netlify.com) par login karo.
2. **Add new site → Import an existing project** me ye repository
   chuno, build command khaali aur publish directory `.` rakho,
   **Deploy** dabao.
3. Bina GitHub ke bhi chalega: Netlify ke "Sites" page par is folder
   ko drag-drop kar do.

## Ek sach wali baat — form

Agar website me contact/order form hai, to is downloaded copy me form
submit karne par sirf demo note dikhega — replies yahan save nahi
hote. Form replies Base69 ke share link par save hote hain aur owner
ko My Projects ke inbox me dikhte hain. Apna khud ka form backend
lagana ho to `index.html` edit karke apni service jod sakte ho.

## Badlav karna ho to

`index.html` kisi bhi text editor me kholo aur text/design badlo.
Galti ho jaye to GitHub par purana version history me safe rehta hai.

---

Made with [Base69](https://base69.vercel.app) — ye credit line
optional hai, chaho to hata sakte ho.
