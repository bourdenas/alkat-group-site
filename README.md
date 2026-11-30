# ΑΛΚΑΤ GROUP ΜΟΝΟΠΡΟΣΩΠΗ Ι.Κ.Ε. — Εταιρική Ιστοσελίδα

Στατική εταιρική ιστοσελίδα συμμόρφωσης με το **άρθρο 47 του Ν. 4072/2012** για την εταιρεία **ΑΛΚΑΤ GROUP ΜΟΝΟΠΡΟΣΩΠΗ Ι.Κ.Ε.** (Αρ. Γ.Ε.ΜΗ. `178069703000`).

## Αρχεία
- `index.html` — Η εταιρική σελίδα με όλα τα υποχρεωτικά στοιχεία Γ.Ε.ΜΗ.
- `styles.css` — Σύγχρονο responsive CSS με αυτόματη υποστήριξη light/dark mode.

## Τοπική προεπισκόπηση
Ανοίξτε απευθείας το `index.html` στον browser ή τρέξτε έναν τοπικό server:

```bash
npx serve .
```

## Επιλογές Δωρεάν Hosting

### 1. GitHub Pages
1. Δημιουργήστε ένα repository στο GitHub (π.χ. `alkat-group-site`) και κάντε push αυτό το repo.
2. Πηγαίνετε **Settings → Pages → Source: Deploy from a branch (`main` / `/ (root)`)**.
3. *(Προαιρετικά / Συνιστάται)* Προσθέστε το δικό σας custom domain (π.χ. `alkatgroup.gr`) στο πεδίο **Custom domain** και ενεργοποιήστε το **Enforce HTTPS**.

### 2. Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init hosting   # Public directory: . (dot), Single-page app: No
firebase deploy
```
*(Προαιρετικά / Συνιστάται)* Συνδέστε το custom domain σας από το Firebase Console (**Hosting → Add custom domain**).
