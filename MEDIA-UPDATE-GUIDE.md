# Berry Life: অডিও ও ছবি আপডেট

**কোথায় আপলোড করবেন:** [এই রিপোর Releases](https://github.com/xjitroy/berry-life-story-audio/releases) → Release Assets। Commit, Issues বা গেমের প্রাইভেট রিপোতে মিডিয়া দেবেন না। এই রিপোর Release Assets পাবলিক: অনুমোদিত অডিও, ছবি ও প্রয়োজনীয় ক্যাপশন ছাড়া সোর্স, APK, signing key, token বা private Drive link দেবেন না।

## আগে একটি বর্তমান উদাহরণ নিন

[প্রথম লাইভ রিলিজ](https://github.com/xjitroy/berry-life-story-audio/releases/tag/berry-audio-v1)-এ ১০০টি গল্পের ৩০০টি রেকর্ডিং (বাংলা, হিন্দি, ইংরেজি) ও ৩২টি গল্পের ছবির প্যাক আছে। পরের আপডেটের ভিত্তি হিসেবে **বর্তমান Latest**-এর অডিও ও ছবির দুটি manifest ডাউনলোড করুন:
- [অডিও manifest](https://github.com/xjitroy/berry-life-story-audio/releases/latest/download/berry-audio-pack-v1.json)
- [ছবির manifest](https://github.com/xjitroy/berry-life-story-audio/releases/latest/download/berry-visual-packs-v1.json)

এগুলোই অ্যাপের আসল ফরম্যাট। Manifest-এর নামের `v1` হচ্ছে schema, edition নয়; নাম দুটি পরের রিলিজেও একই থাকবে।

## কী বদলাবেন

| আপডেট | করণীয় |
|---|---|
| শুধু অডিও | একই `storyId`-এর নির্দিষ্ট `bn`, `hi` বা `en` row আপডেট করুন। নতুন অডিওর SHA-256, byte count, duration ও প্রযোজ্য timing ঠিক করুন। ছবি ও অন্য ভাষা রাখুন। |
| শুধু ছবি | একই `storyId`-এর ছবির ZIP ও visual row বদলান। অডিওর row ও ক্যাপশন অপরিবর্তিত রাখুন। |
| অডিও ও ছবি | একই ID দিয়ে দুই manifest বদলান। তিন ভাষায় ছবি ও অডিওর timing মিলিয়ে দেখুন। |
| নতুন গল্প | আগে ব্যবহার হয়নি এমন স্থায়ী ID দিন। তিনটি ভাষার অডিও এবং অ্যাপে আগে না থাকা গল্পের টেক্সট যোগ করুন। ছবি প্রস্তুত না হলে পরে একই ID-তে দিতে পারবেন। |

ID শুধু গল্পের নম্বর নয়: দুই রাউন্ডের একই নম্বর একই গল্প নাও হতে পারে। বিদ্যমান গল্পের ID বজায় রাখলে অ্যাপের শোনার হিসাব সেই গল্পের সঙ্গেই থাকে।

## ফোন বা কম্পিউটার থেকে ম্যানুয়ালি

1. শুধু অনুমোদিত মিডিয়া নিন। আগের edition-এর দুই manifest ও সেগুলিতে উল্লেখিত অপরিবর্তিত assets রাখুন। পুরোনো বা বাদ না দেওয়া গল্পের entry সরাবেন না।
2. নতুন রেকর্ডিং আসল AAC/M4A হিসেবে export করুন, শুধু MP3-এর নাম বদলাবেন না। বর্তমান schema-তে প্রতি ট্র্যাকে সর্বোচ্চ 90 সেকেন্ড ও 2,000,000 bytes রাখুন। নতুন ফাইলের SHA-256 ও byte count বের করুন (কম্পিউটারে `sha256sum file.m4a` এবং `wc -c < file.m4a`)। পুরো ৬৪-অক্ষরের lowercase SHA দিয়ে ফাইলের নাম `berry-<sha256>.m4a` দিন। পুরোনো manifest থেকে ওই ভাষার একটি row কপি করে তার ID, language, SHA, size ও duration ঠিক করুন।
3. ছবি: 288×432 WebP, প্রায় ২–৩ সেকেন্ডে একটি। চরিত্রের চেহারা স্থির রাখুন; মাঝখানে দৃশ্য ও চরিত্র, শুরু/শেষে ঠাকুমা। আগের একটি visual ZIP খুলে ফরম্যাট অনুসরণ করুন। Root-এ `berry-still-index-v1.tsv`, প্রথম লাইন `BERRY-STILLS-V1`; প্রতি frame row-এ ট্যাব দিয়ে ID, preview duration (ms), frame time (ms), path ও SHA-256। ফাইল `berry-still/<sha256>.webp`। ZIP-এর নিজস্ব SHA/bytes দিয়ে visual `stories[]`-এ `storyId`, `sha256`, `bytes` দিন; asset `berry-visual-<sha256>.zip`। একই প্যাক তিন ভাষায় চলতে পারে; কণ্ঠ বদলালে দৃশ্যের timing আবার পরীক্ষা করুন।
4. অ্যাপে আগে না থাকা গল্পের জন্য অডিও manifest-এ `storyText: {"bytes": …, "sha256": "…"}` এবং Release Asset `berry-text-<sha256>.json` দিন। এই JSON একটি array; প্রতি গল্পের row: `{"id":"YOUR-STABLE-ID","wave":3,"sequence":1,"lines":{"bn":["বাংলা শুরু","বাংলা মাঝ","বাংলা শেষ"],"hi":["हिंदी शुरुआत","हिंदी बीच","हिंदी अंत"],"en":["English opening","English middle","English ending"]}}`। আগের external টেক্সট এন্ট্রিও ধরে রাখুন। `storyId` এবং টেক্সটের `id` হুবহু এক হবে। প্রতি ভাষায় ৩–৪০টি nonempty লাইন দিন (প্রতি লাইনে সর্বোচ্চ ১৫০০ অক্ষর, control character নয়)। টেক্সট JSON সর্বোচ্চ ১,৮০০,০০০ bytes। এই উদাহরণে placeholder আছে; সরাসরি প্রকাশ করবেন না।
5. **Releases → Draft a new release**। বর্তমান edition যদি 1 হয়, ট্যাগ `berry-audio-v2` এবং দুই manifest-এ `edition: 2`, `schema: 1`। নতুন রিলিজে পূর্ণ manifest ও সেগুলো যে **সব** asset নির্দেশ করে তা দিন, পুরোনো অপরিবর্তিত ফাইলসহ। শুধু নতুন ফাইল দিলে নতুন tag-এ আগের গল্পের download 404 হতে পারে। [GitHub-এর রিলিজ নির্দেশিকা](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)।
6. Draft-এ missing/duplicate গল্প-ভাষা, ফাইলের exact নাম, SHA ও bytes, duration এবং visually সঠিক গল্পের ছবি মেলান। তারপর অনুমোদন নিয়ে **Publish release** করে **Latest** করুন, prerelease নয়। প্রকাশের পরে লগ-আউট বা Incognito-তে দুই Latest manifest, একটি পরিবর্তিত অডিও, একটি ছবির ZIP (যদি থাকে), এবং আগের একটি অডিও ডাউনলোড করে পরীক্ষা করুন। শেষে ফোনে অ্যাপ খুলে গল্প চালান। প্রকাশের আগেই আগের ট্যাগ বা working assets মুছবেন না।

## AI এজেন্টকে দেওয়ার জন্য

> শুধু `xjitroy/berry-life-story-audio`-এর বর্তমান Latest-এর ওপর কাজ করো। ইনপুট, storyId, ভাষা ও কী বদলাবে সেটা আমি দেব। আগের তালিকা ধরে নতুন edition প্রস্তুত করো। নতুন ও অপরিবর্তিত সব referenced asset মজুত আছে কি না, আসল AAC/WebP format, SHA-256, bytes, duration, ID/ভাষার uniqueness, ZIP index এবং ক্যাপশন/ছবি matching পরীক্ষা করো। Before/after-এ কত অডিও ও visual pack, কী বদলেছে, কী অনুপস্থিত তা দেখাও। আগে dry-run বা GitHub draft পর্যন্ত যাও; প্রকাশের অনুমতি না থাকলে Publish কোরো না। Plugin-এ Release upload না থাকলে সেই সীমা জানাও এবং upload-ready folder দাও। অন্য রিপো, গেমের সোর্স, APK বা অ্যাকাউন্ট সেটিংস বদলাবে না।

## অ্যাপ কীভাবে পায় এবং ভুল হলে কী করবেন

সামঞ্জস্যপূর্ণ অ্যাপ Latest manifest দেখে নির্বাচিত ভাষার অডিও এবং সেই ID-এর ছবির প্যাক প্রয়োজনমতো আনে। SHA একই থাকলে আগে যাচাই করা cache আবার ব্যবহার করতে পারে। ছবির প্যাক না থাকলে গল্পের অডিও ও ক্যাপশন চলতে পারে। একই schema-তে নতুন মিডিয়ার জন্য APK আবার বানাতে হয় না। ভুল edition প্রকাশ হলে আগের ভালো assets ও mapping দিয়ে **আরও বড় edition** প্রকাশ করুন; শুধু Latest পুরোনো সংখ্যায় নামাবেন না, কিছু ডিভাইস সেটি উপেক্ষা করতে পারে।
