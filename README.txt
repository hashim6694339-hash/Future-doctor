FUTURE DOCTOR — chalane ka tareeqa

A) INSTALL (HTTPS link zaroori hai; file ko seedha kholne se app install nahi hoti)
1. Browser mein app.netlify.com/drop kholein, free account banayein aur yeh zip (ya unzip kiya folder) upload karein.
   (Doosra tareeqa: GitHub Pages par saari files daalein.)
2. Jo https:// link mile, usay Android Chrome mein kholein.
3. "Install" button dabayein, ya Chrome menu ⋮ > Install app / Add to Home screen.
4. 🔔 Alerts > Permission do > Test notification.

B) PEHLI DAFA
- Calendar: start date, final date aur exam dates set karein.
- Syllabus: chapters/topics likhein, phir 📅 se date dein.
- Routine: apne waqt save karein.
- Wall: apni cat pictures upload karein (pehli 3 home par aati hain).

C) REMINDERS — sach baat
- App ke apne reminders tab aate hain jab app khuli ho ya background mein zinda ho. Android isay band kar sakta hai.
- Band app ke liye: Alerts > "Phone calendar file (.ics)" download karein aur phone calendar (Google Calendar par computer se Import) mein daalein.
  Time badalne par nayi file import karein aur purane events hata dein.

D) FIREBASE (optional; iske baghair bhi app chalti hai)
1. console.firebase.google.com > project banayein > Web app add karein > firebaseConfig ko JSON shakal mein copy karein
   (keys double quotes mein: {"apiKey":"...","projectId":"..."}).
2. Authentication > Email/Password ON. Authentication > Settings > Authorized domains mein apni site add karein.
3. Firestore Database banayein, Rules:
rules_version = '2';
service cloud.firestore { match /databases/{db}/documents {
  match /users/{uid}/{document=**} { allow read, write: if request.auth != null && request.auth.uid == uid; } } }
4. Project settings > Cloud Messaging > Web Push certificates > key pair = VAPID key.
5. App: ⚙️ Settings > Config + VAPID save > Sign in > "Cloud par save".
   Auto cloud save app dobara kholne par tab tak band rehta hai jab tak aap "Cloud par save" na dabayein.
- Push: "Push (FCM) on karein" se token milta hai; Console > Messaging se test message bhejein.
  Waqt par khud push bhejne ke liye ek server (Cloud Functions, paid Blaze plan) chahiye; woh is app mein shamil nahi.

E) DATA
- Sab kuch phone mein (IndexedDB) rehta hai. Browser data clear karne se mit jata hai: haftawar Backup lein.
- Cloud mein sirf plan aur progress; pictures/gaane/documents backup file mein.

F) HUDOOD
- PDF/photo syllabus se topics khud nahi nikalte; text paste karein ya .txt upload karein.
- Levels: Subject > Chapter > Topic > Subtopic, aur har ek par date wale tasks.
