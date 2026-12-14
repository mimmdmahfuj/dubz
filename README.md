# দারুল উলুম বাইতুল জান্নাত — আজীবন সদস্য পোর্টাল

> دار العلوم بيت الجنة · PWA Portal

## পোর্টাল সমূহ

| পোর্টাল | ব্যবহারকারী | কাজ | লিংক |
| --- | --- | --- | --- |
| কালেক্টর পোর্টাল | দায়িত্বশীল উস্তাদগণ | অনুদান গ্রহণ, কল দেওয়া, তথ্য অনুসন্ধান | `…/exec` |
| অ্যাডমিন প্যানেল | প্রশাসকগণ | অনুদান এন্ট্রি, এপ্রুভ, এডিট, বাতিল, প্রশাসনিক কার্যক্রম | `…/exec?p=admin` |
| দাতা প্যানেল | দাতাগণ | নিজের অনুদান ও তথ্য দেখা | `…/exec?p=donor` |

> **গুরুত্বপূর্ণ:** অনুদান সরাসরি মাদ্রাসায় জমা দিতে হয়। অনলাইনে নিজে নিজে প্রদান করা যায় না।

## ফাইল কাঠামো

```
.
├── index.html              # পোর্টাল ওয়েবসাইট
├── manifest.json           # PWA manifest
├── sw.js                   # Service worker (offline cache)
├── icon.svg                # PWA icon (vector)
├── icon-maskable.svg       # PWA maskable icon
└── README.md
```

## GitHub Pages চালু করা

১. `mimmdmahfuj/dubz` → **Settings** → **Pages**
২. **Source**: `Deploy from a branch`
৩. **Branch**: `main` / `/ (root)` → **Save**
৪. কয়েক মিনিটে সাইট চালু:
   ```
   https://mimmdmahfuj.github.io/dubz/
   ```

## PWA হিসেবে ইনস্টল

ওয়েবসাইট খুললেই ব্রাউজারে "অ্যাপ ইনস্টল করুন" বোতাম দেখা যাবে (Android Chrome / Edge / Desktop)।
iOS-এ: Share → **Add to Home Screen**।

ইনস্টল হলে অ্যাপ আইকন হোম স্ক্রিনে যাবে, অফলাইনেও খুলবে, এবং স্ট্যান্ডঅ্যালোন মোডে চলবে।

## কাস্টমাইজেশন

- **যোগাযোগ ঠিকানা** — footer-এ মাদ্রাসার ঠিকানা, মোবাইল ও ইমেইল যোগ করুন।
- **রঙ** — `index.html`-এ `:root` সেকশনে CSS ভেরিয়েবল পরিবর্তন করুন।
- **PWA নাম** — `manifest.json`-এ `name` ও `short_name` পরিবর্তন করুন।

## প্রযুক্তি

HTML5, CSS3, Vanilla JS · PWA (manifest + service worker + install prompt)
Google Fonts: Hind Siliguri (বাংলা), Amiri (আরবি)

---

© ২০২৬ দারুল উলুম বাইতুল জান্নাত মাদ্রাসা
