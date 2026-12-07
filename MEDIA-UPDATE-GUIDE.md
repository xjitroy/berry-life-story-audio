# Berry Life media update guide / মিডিয়া আপডেট
এই রিপোটি শুধু মিডিয়া রিলিজের তালিকা ও নির্দেশিকার জন্য। এখানে গেমের সোর্স, APK signing key, GitHub token, Drive-এর private link, বা প্রকাশের অনুমতি না থাকা অডিও/ছবি দেবেন না। Public রিপোতে যোগ করা Release asset যে কেউ ডাউনলোড করতে পারে। প্রকাশের অনুমতি না থাকলে নিচের প্রস্তুতি ও যাচাই পর্যন্ত থামুন।

## আগে ঠিক করুন কোনটা বদলাবে
| কাজ | কী বদলাবেন | কী অপরিবর্তিত থাকবে |
|---|---|---|
| শুধু অডিও | ওই storyId ও ভাষার অডিও, SHA-256, byte count, duration ও আনুষঙ্গিক cue | অন্য ভাষা ও ছবির সেট |
| শুধু ছবি | ওই storyId-এর WebP ও ছবির ক্রম বা সময় | অডিও, তার ফাইলের SHA এবং শোনার হিসাব |
| অডিও ও ছবি একসঙ্গে | নতুন অডিও ও ছবির তালিকা; তিন ভাষার সময় আবার মেলান | একই গল্পের storyId ও পূর্বের শোনার হিসাব |
| নতুন গল্প | নতুন স্থায়ী storyId, releaseWave ও sequence; bn/hi/en অডিও এবং শেয়ার করা ছবি | আগের গল্প, ভাষার পছন্দ ও শোনার ইতিহাস |

এক গল্পের তিন ভাষা: **bn**, **hi**, **en**। অডিও আলাদা; ছবি একই হতে পারে। অডিও বদলালে ছবির cue আবার পরীক্ষা করুন। ছবি-মাত্র আপডেটে নতুন অডিও বানানো বাধ্যতামূলক নয়। একই ফাইলের SHA-256 বদলায়নি মানে অ্যাপের cache থেকে সেটি পুনরায় ব্যবহার করা যাবে।

## ম্যানুয়ালি
1. মালিকের অনুমোদিত অডিও ও ছবি নিয়ে আলাদা কাজের ফোল্ডারে রাখুন। গল্পের নম্বর থেকে সরাসরি ID অনুমান করবেন না; দুই রাউন্ডে একই সংখ্যার গল্প আলাদা।
2. অডিও Release Assets: `berry-audio-pack-v1.json`, `berry-story-catalog-v1.json`, এবং ম্যানিফেস্টে উল্লেখ করা `berry-<sha256>.m4a`। পুরোনো সীমা: সর্বোচ্চ 90 s ও 2,000,000 bytes প্রতি ট্র্যাক; নতুন player ভিন্ন সীমা সমর্থন না করলে তা মেনে চলুন। MP3-কে শুধু নাম বদলে M4A করবেন না।
3. ছবি 2:3 WebP। গল্পের মাঝখানে গল্পের চরিত্র; শুরু, শিক্ষা ও শেষে শেয়ার করা ঠাকুমার ছবি। নতুন রাউন্ডে প্রায় 3 s অন্তর। প্রকৃত অডিওর cue জানা থাকলে ভাষাভেদে সময়তালিকা দিন; না থাকলে preview বলে চিহ্নিত করুন।
4. প্রকাশের অনুমতি থাকলে GitHub **Releases → Draft a new release**। উদাহরণ: `berry-audio-v2` হলে `edition: 2`। ম্যানিফেস্ট ও তার উল্লেখ করা সব অডিও Assets হিসেবে যোগ করুন, Commit বা Issue-তে নয়। Draft অবস্থায় সংখ্যা ও নাম মেলান। অনুমোদনের পর Publish। ছবির প্যাক Public করতে আলাদা অনুমতি দরকার।
5. পুরোনো রিলিজ মুছবেন না। ভুল হলে আগের ভালো assets ও mapping দিয়ে **আরও বড় edition**-এ নতুন রিলিজ করুন; সংখ্যায় পিছিয়ে গেলে অ্যাপ সেটি নাও নিতে পারে।

## AI এজেন্ট দিয়ে
এজেন্টকে দিন: অনুমোদিত ইনপুট ফাইল, বদলানোর গল্পের ID/ভাষা, গন্তব্য, বর্তমান edition, এবং প্রকাশের অনুমতি আছে কি না। নির্দেশ:
> আগের তালিকার সঙ্গে মিলিয়ে শুধু প্রয়োজনীয় অংশ বদলাও। আগে লোকালি ম্যানিফেস্ট বানিয়ে missing/duplicate story-language pair, ফাইলের SHA, আকার, আসল format, duration ও cue পরীক্ষা করো। ISO ভাষা, গল্পের ID ও পূর্বের history অক্ষত রাখো। অনুমোদন বা Release write access না থাকলে dry-run রিপোর্ট ও প্রস্তুত প্যাক দাও, কিন্তু Publish কোরো না। অ্যাপে token রেখো না।

## Mapping নমুনা (dummy, সরাসরি আপলোড করবেন না)
```json
{
  "storyId": "round03-001",
  "releaseWave": 3,
  "sequence": 1,
  "audio": {
    "bn": {"asset":"berry-<sha256>.m4a","durationMs":61000,"bytes":485420,"sha256":"<sha256>"},
    "hi": {"asset":"berry-<sha256>.m4a","durationMs":59400,"bytes":472960,"sha256":"<sha256>"},
    "en": {"asset":"berry-<sha256>.m4a","durationMs":63000,"bytes":501280,"sha256":"<sha256>"}
  },
  "visual": {
    "aspect":"2:3",
    "timing":"preview-not-cue-aligned",
    "frames":[
      {"atMs":0,"asset":"shared-grandma/welcome.webp","sha256":"<sha256>"},
      {"atMs":3000,"asset":"round03-001/001.webp","sha256":"<sha256>"}
    ]
  }
}
```

এটি অডিও ও ছবির সম্পর্ক বোঝানোর নমুনা; বিদ্যমান Android অডিও ম্যানিফেস্টে `stories[]`-এ আলাদা `storyId` + `language` row লাগে। ছবি-মাত্র বা যৌথ Release চালু করার আগে Android-এ ছবি schema, download এবং fallback সংযোগ পরীক্ষা করতে হবে। Public-to-private credential access বা উৎস কোডের লিংক দরকার নেই।

## Android release contract

- **প্রথম release:** `berry-audio-v1`; `berry-audio-pack-v1.json` ও `berry-visual-packs-v1.json` দুটির `schema: 1` এবং `edition: 1`। পরের release-এ edition ও tag একই নতুন নম্বরে বাড়াতে হবে। Draft-এ সব ফাইল যাচাই করার পরেই প্রকাশ করে Latest করুন।
- Audio manifest: `stories[]`-এর প্রতিটি row একটি `storyId` ও `language`-এর জন্য। সঙ্গের ফাইল `berry-<sha256>.m4a`; একই ID-এর `bn`, `hi`, `en` আলাদা রেকর্ডিং।
- Visual manifest: `stories[]`-এ প্রতি গল্পে `storyId`, `sha256`, `bytes`; সঙ্গের ফাইল `berry-visual-<sha256>.zip`। ZIP-এর root-এ `berry-still-index-v1.tsv` এবং `berry-still/<sha256>.webp`। TSV শুরু `BERRY-STILLS-V1`, তারপর ট্যাব দিয়ে ID, preview duration (ms), frame time (ms), path, SHA-256। WebP 288×432। তিন ভাষাই একই ছবির প্যাক ব্যবহার করতে পারে। ছবির প্যাক না থাকলে অডিও ও ক্যাপশন রাখা যায়।
- বিদ্যমান অ্যাপের তালিকার বাইরে নতুন গল্প যোগ করলে, audio manifest-এ `storyText: {bytes, sha256}` এবং `berry-text-<sha256>.json` দিন। JSON array-এর row-এ `id`, `wave`, `sequence`, এবং `lines: {bn: [...], hi: [...], en: [...]}`। শুধু সেই লেখা দিন যা পাবলিক করার অনুমতি আছে।
- নতুন edition-এ সম্পূর্ণ বর্তমান দুই তালিকা ও সেই তালিকায় উল্লেখ করা সব ফাইল থাকতে হবে। রিলিজের মধ্যে পুরোনো ফাইলের নাম অপরিবর্তিত রাখুন; একই SHA থাকলে অ্যাপ cache পুনরায় ব্যবহার করতে পারে। পুরোনো tag রেখে দিন।
- Signed-out অবস্থায় `releases/latest/download` থেকে দুই JSON এবং নির্দিষ্ট tag থেকে একটি করে audio ও visual asset খুলে যাচাই করুন। এর আগে কোনো release-কে লাইভ বলবেন না।
