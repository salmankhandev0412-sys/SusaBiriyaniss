
# 🍽️ Susa Biriyanis – Weekend Takeaway Site

Your complete single-page order website with admin control.

## 🌐 Deploy Instructions (GitHub + Vercel)

1. **Create a new public repository** on GitHub named `SusaBiriyanis`.
2. Upload all files from this ZIP (index.html, vercel.json, README.md, .gitignore).
3. Go to [https://vercel.com/import/git](https://vercel.com/import/git)
4. Click **Continue with GitHub → select `SusaBiriyanis` repository**.
5. Vercel will detect `index.html` automatically and deploy.
6. Your site will be live at `https://susa-biriyanis.vercel.app`.

---

✅ **Admin PIN**: 2580  
📞 **WhatsApp Number**: 19012702130  
📍 **Pickup Address**: 366 S Highland St, Memphis, TN 38111

---

### 🧾 Features
- Order via WhatsApp (no payment gateway fees)
- Admin panel with Accept / Ready / Cancel order control
- Local order storage and confirmation messages
- Biryani + Chicken Curry menu (add more easily)
- Mobile-first responsive layout

---

### 🛠️ Editing
Open `index.html` in VS Code → find and update these lines near the top:
```js
const YOUR_WHATSAPP_NUMBER = "19012702130";
const ADMIN_PIN = "2580";
const pickupAddress = "366 S Highland St, Memphis, TN 38111";
```

---

After editing, re-upload to GitHub → Vercel auto-deploys your new version.
