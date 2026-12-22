# একসাথে যাই

রাজশাহীতে তিন থেকে সাতজনের ছোট দলে সকালের হাঁটা, লাইব্রেরি, চা, বাজার আর পিৎজা ভাগ।
দুজনে কখনোই নয়। ছবি, বয়স বা পরিচয় আগে দেখা যায় না। নিজের কোডই পরিচয়।

Live: https://kiam-portfolio.github.io/eksathe-jai/

## এখন যা কাজ করে

- পুরো frontend GitHub Pages এ চলছে, ফ্রি, কোনো domain কেনা হয়নি।
- সব flow browser এ কাজ করে: দিন বেছে নেওয়া (আজ, কাল, পরশু), কাজে যোগ দেওয়া,
  নিজের স্থায়ী কোড, দলের কোড, তৈরি বার্তা, চেক-ইন ও চেক-আউট, উপস্থিতি ও রেটিং,
  অভিজ্ঞতা, পরামর্শ, নিয়মাবলী, প্রতিটা জায়গার Google Maps link।
- তথ্য এখন প্রতিটা browser এর localStorage এ থাকে। তাই একই ফোন বা computer এ
  পুরো অভিজ্ঞতা পরীক্ষা করা যায়, কিন্তু আলাদা মানুষের মধ্যে আসল matching এখনো হয় না।

## আসল multi-user matching চালু করতে যা লাগবে

GitHub Pages শুধু static file দেয়, server বা database দেয় না। আসল matching এর জন্য
একটা ফ্রি backend লাগবে। সবচেয়ে সহজ পথ Firebase, নিজের Google account দিয়ে ফ্রি।

ধাপগুলো:

1. https://console.firebase.google.com এ নিজের Google account দিয়ে sign in করো।
2. Add project, নাম দাও eksathe-jai, Google Analytics বন্ধ রাখলেও চলবে।
3. বাম পাশে Build, তারপর Firestore Database, Create database, production mode,
   location হিসেবে কাছের region বেছে নাও।
4. Project settings, Your apps, Web app যোগ করো, নাম eksathe-jai।
   Firebase একটা config দেবে, apiKey সহ। এই config গোপন নয়, website এ রাখা যায়।
5. Firestore rules এ শুধু দরকারি collection এ পড়া ও লেখা অনুমতি দাও,
   ফোন নম্বর ও লিংক আটকানোর নিয়ম রাখো, আর ১৮ বছরের নিশ্চিতকরণ বাধ্যতামূলক করো।
6. index.html এর DB object টা Firestore দিয়ে বদলে দাও। এখন DB.get আর DB.set
   localStorage ব্যবহার করে। একই জায়গায় Firestore এর collection ব্যবহার করলেই
   joins, checkins, experiences, suggestions সব মানুষের মধ্যে ভাগ হয়ে যাবে।
7. দল তৈরির নিয়ম server side এ রাখো: তিনজনের কমে দল নয়, সাতজনের বেশি নয়,
   দুজনে কখনোই নয়। Cloud Functions ফ্রি সীমার মধ্যে চলতে পারে, অথবা
   Firestore rules দিয়ে সীমা বেঁধে দেওয়া যায়।
8. পরিবর্তন GitHub এ push করলেই GitHub Pages নিজে থেকে update হয়ে যাবে।

খরচ: Firebase এর ফ্রি সীমা ছোট পরিসরে যথেষ্ট। ব্যবহার অনেক বেড়ে গেলে তখন
হিসাব করে সিদ্ধান্ত নিতে হবে। Domain কেনার দরকার নেই, GitHub Pages এর
ঠিকানাই স্থায়ী।

## আইনি সতর্কতা

নিয়মাবলীতে শর্ত লেখা আছে, কিন্তু বড় পরিসরে চালু করার আগে একজন আইনজীবী দিয়ে
শর্তগুলো দেখিয়ে নেওয়া উচিত। লিখে রাখলেই আইনি দায় পুরোপুরি এড়ানো যায় না।
