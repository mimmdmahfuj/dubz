# দারুল উলুম বাইতুল জান্নাত — আজীবন সদস্য পোর্টাল

> دار العلوم بيت الجنة · Lifelong Member Portal

গরিব ও অসহায় ছাত্রদের ইসলামী শিক্ষায় শিক্ষিত করে গড়ে তোলার জন্য একটি অনলাইন পোর্টাল।
যারা বাৎসরিক অনুদান প্রদান করেন এবং আজীবন সদস্য হিসেবে দানের হাত বাড়ান, তাদের জন্য এই ওয়েবসাইট।

## পোর্টাল লিংক সমূহ

ওয়েবসাইটে তিনটি প্রবেশদ্বার রয়েছে:

| পোর্টাল | লিংক |
| --- | --- |
| মূল পোর্টাল | https://script.google.com/macros/s/AKfycbxHdoWsgdnuPOSZuEmODxhL8MPs0x1LO24WlRjmUdQXngnmjq0QNaJZpvhxe-Lr_FMu/exec |
| অ্যাডমিন প্যানেল | https://script.google.com/macros/s/AKfycbxHdoWsgdnuPOSZuEmODxhL8MPs0x1LO24WlRjmUdQXngnmjq0QNaJZpvhxe-Lr_FMu/exec?p=admin |
| দাতা প্যানেল | https://script.google.com/macros/s/AKfycbxHdoWsgdnuPOSZuEmODxhL8MPs0x1LO24WlRjmUdQXngnmjq0QNaJZpvhxe-Lr_FMu/exec?p=donor |

## ফাইল কাঠামো

```
.
├── index.html      # মূল পোর্টাল ওয়েবসাইট (HTML + CSS + JS, এক ফাইলে)
└── README.md       # এই ফাইল
```

## GitHub Pages এ ওয়েবসাইট চালু করার নিয়ম

১. GitHub-এ `mimmdmahfuj/dubz` রিপোজিটরিতে প্রবেশ করুন।
২. **Settings** → বাম পাশের মেনু থেকে **Pages** ক্লিক করুন।
৩. **Build and deployment** → **Source** হিসেবে **Deploy from a branch** নির্বাচন করুন।
৪. **Branch** হিসেবে `main` এবং ফোল্ডার হিসেবে `/ (root)` নির্বাচন করুন, তারপর **Save**।
৫. ১–২ মিনিটের মধ্যে আপনার ওয়েবসাইট চালু হয়ে যাবে এই ঠিকানায়:

   ```
   https://mimmdmahfuj.github.io/dubz/
   ```

## কাস্টমাইজেশন

`index.html` ফাইলের নিচের অংশগুলো প্রয়োজনে পরিবর্তন করুন:

- **যোগাযোগ ঠিকানা** — footer-এর "যোগাযোগ" সেকশনে মাদ্রাসার ঠিকানা, মোবাইল ও ইমেইল যোগ করুন।
- **পরিসংখ্যান** — `.stats` সেকশনের সংখ্যাগুলো আপনার বাস্তব তথ্য অনুযায়ী আপডেট করুন।
- **রঙ** — ফাইলের উপরে `:root` সেকশনে CSS ভেরিয়েবল পরিবর্তন করে রঙ পাল্টানো যাবে।

## প্রযুক্তি

- HTML5, CSS3 (Grid + Flexbox), Vanilla JavaScript
- Google Fonts: Hind Siliguri (বাংলা), Amiri (আরবি), Inter (English)
- কোনো বাহ্যিক framework নেই — দ্রুত লোড হয়, GitHub Pages-এ বিনামূল্যে চলে।

---

© ২০২৬ দারুল উলুম বাইতুল জান্নাত মাদ্রাসা
