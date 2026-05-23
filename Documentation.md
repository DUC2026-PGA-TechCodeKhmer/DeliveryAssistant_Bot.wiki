
# Project : Delivery Assistant Bot
# By: Group 04 (TechCodeKhmer)
នេះគឺជា System Architecture Diagram (លម្អិតជាអត្ថបទ - Text Detail) ដែលបង្ហាញពីការរៀបចំរចនាសម្ព័ន្ធ បច្ចេកវិទ្យាប្រើប្រាស់ និងលំហូរទិន្នន័យ (Data Flow) នៃប្រព័ន្ធ Telegram Bot របស់អ្នកដែលដំណើរការលើ Cloud ទាំងស្រុង ដោយដក Google Sheet ចេញ និងជំនួសដោយ Firebase Firestore៖
**១.** ស្រទាប់បច្ចេកវិទ្យា (Technology Stack Layer)
ប្រព័ន្ធនេះត្រូវបានបែងចែកជា ៤ ផ្នែកធំៗ៖

***
Client / User Interface: កម្មវិធី Telegram (ប្រើប្រាស់ដោយ អ្នកដឹកជញ្ជូន, អតិថិជន និងក្រុមការងារក្នុង Group)។
Infrastructure / Hosting: * GitHub: សម្រាប់គ្រប់គ្រង និងរក្សាទុកកូដ (Private Repository)។
Render: Cloud Platform សម្រាប់រត់កូដ Python (ទម្រង់ Background Worker ដំណើរការ ២៤/៧ គ្មានការដេក/Sleep)។
Application Core (Python Backend):
Framework: python-telegram-bot (ទម្រង់ Polling ចាំស្ដាប់ការបញ្ជា)។
AI/OCR Engine: OpenCV (សម្រាប់សម្អាត/បម្លែងរូបភាព) + EasyOCR (AI សម្រាប់ស្កេនអក្សរ) + Regex (សម្រាប់ចម្រោះយកតែលេខទូរស័ព្ទ)។
Database Layer: Firebase Firestore (Cloud NoSQL Database របស់ Google) សម្រាប់រក្សាទុកទិន្នន័យយូរអង្វែង និងគ្រប់គ្រង Sessions។
**២**. រចនាសម្ព័ន្ធទិន្នន័យក្នុង Firebase (Database Schema Detail)
នៅក្នុង Firebase Firestore យើងបែងចែកជា ២ Collections ធំៗ៖
ក. Collection: customers (សម្រាប់គ្រប់គ្រងព័ត៌មាន និង Session ផ្ទៀងផ្ទាត់)
Document ID: chat_id របស់អតិថិជន (លេខសម្គាល់ Telegram របស់គាត់)
Fields:
current_expected_phone: លេខទូរស័ព្ទដែល Bot ចាប់បានពីរូបភាព (សម្រាប់យកទៅផ្ទៀងផ្ទាត់)
verified_phone: លេខទូរស័ព្ទពិតប្រាកដរបស់ Telegram គាត់ (កត់ត្រាក្រោយពេលផ្ទៀងផ្ទាត់ជោគជ័យ)
first_seen: ម៉ោងដែលគាត់ចុច Start ដំបូងគេបង្អស់ (សម្រាប់ចំណាំភ្ញៀវថ្មី)
last_active: ម៉ោងដែលគាត់អន្តរកម្មចុងក្រោយ
ខ. Collection: deliveries (សម្រាប់កត់ត្រាប្រវត្តិឥវ៉ាន់ និងទីតាំង)
Document ID: (Auto-generated ដោយ Firebase)
Fields:
chat_id: លេខ Telegram របស់អតិថិជន
phone: លេខទូរស័ព្ទរបស់អតិថិជន
maps_url: លីងផែនទី Google Maps (http://maps.google.com/...)
latitude: កូអរដោនេខ្សែស្រប
longitude: កូអរដោនេខ្សែបណ្តោយ
timestamp: ថ្ងៃខែឆ្នាំ និងម៉ោងដែលបានទម្លាក់ទីតាំង
**៣.** លំហូរការងារលម្អិតនៃប្រព័ន្ធ (Step-by-Step Data Flow)
ដំណើរការរបស់ប្រព័ន្ធត្រូវបានបែងចែកជា ៣ វគ្គធំៗ៖
វគ្គទី ១៖ ការស្កេនរូបភាព និងបង្កើត Link (Image Processing Phase)
អ្នកដឹកជញ្ជូន ថតរូបប្រអប់ឥវ៉ាន់ដែលមានលេខទូរស័ព្ទ រួចផ្ញើចូលទៅកាន់ Bot។
Telegram API Server ទទួលទិន្នន័យ រួចបញ្ជូនរូបភាពទៅកាន់ Render Server។
Render Server បញ្ជាទៅកាន់ AI/OCR Engine៖
OpenCV ទទួលរូបភាពជា Bytearray រួចបម្លែងទៅជា Image Matrix។
EasyOCR ស្កេនរកតួអក្សរទាំងអស់ក្នុងរូបភាព។
Regex លុបអក្សរចេញ ងាកមកចាប់យកទម្រង់លេខទូរស័ព្ទ (៩ ទៅ ១០ ខ្ទង់)។
Bot បង្កើត Deep Link ពិសេស៖ https://t.me/autosenderBaggage_phone_bot?start=[លេខទូរស័ព្ទ]។
Bot ផ្ញើរូបភាពឥវ៉ាន់ រួចភ្ជាប់ជាមួយប៊ូតុង inline (Deep Link និង លីងឆាតផ្ទាល់ខ្លួន) ទៅកាន់ Group ក្រុមការងារ។
វគ្គទី ២៖ ការផ្ទៀងផ្ទាត់អតិថិជនចាស់/ថ្មី (User Onboarding & 2FA Verification)
ក្រុមការងារផ្ញើ Link ទៅកាន់ អតិថិជន -> អតិថិជនចុចលើ Link រួចចុចប៊ូតុង Start។
Bot ទទួលបានលេខទូរស័ព្ទដែលភ្ជាប់ជាមួយ Link (context.args) រួចយក chat_id របស់អតិថិជនទៅឆែកក្នុង Firebase (customers)៖
ករណីអតិថិជនថ្មី (មិនទាន់មាន ID ក្នុង Firebase): Bot បង្កើត Document ថ្មី រួចផ្ញើសារ៖ "សូមស្វាគមន៍មកកាន់សេវាកម្មដឹកជញ្ជូនរបស់យើងខ្ញុំ! 🎉..." និងបង្ហាញប៊ូតុងសុំ Contact។
ករណីអតិថិជនចាស់ (មាន ID រួចហើយ): Bot ផ្ញើសារ៖ "លោកអ្នកចាំទទួលឥវ៉ាន់ទៀតហើយមែនទេ? 📦✨..." និងបង្ហាញប៊ូតុងសុំ Contact ដូចគ្នា។
Bot រក្សាទុកលេខទូរស័ព្ទដែលរំពឹងទុកនោះទៅក្នុងប្រព័ន្ធ Firebase ត្រង់ជួរ current_expected_phone។
អតិថិជន ចុចប៊ូតុង "🔐 ផ្ទៀងផ្ទាត់លេខទូរស័ព្ទ" ដើម្បីចែករំលែក Contact របស់គាត់។
Bot យកលេខទូរស័ព្ទពិតប្រាកដពីគណនី Telegram របស់គាត់ មកប្រៀបធៀបជាមួយលេខ current_expected_phone នៅក្នុង Firebase៖
បើមិនត្រូវគ្នា: Bot បដិសេធចោលភ្លាម (ការពារការលួចបន្លំ)។
បើត្រូវគ្នា: Bot បើកសិទ្ធិឱ្យទៅវគ្គបន្ត និងបង្ហាញប៊ូតុង "📍 ផ្ញើទីតាំង (Send Location)"។
វគ្គទី ៣៖ ការបញ្ជូនទីតាំង និងកត់ត្រាប្រវត្តិ (Location Routing & Logging)
អតិថិជន ចុចប៊ូតុង "📍 ផ្ញើទីតាំង"។
  Bot ទទួលបានកូអរដោនេ (Latitude, Longitude) រួចបង្កើតជាលីង Google Maps។
Bot រត់ទៅកត់ត្រាទិន្នន័យទាំងអស់ (លេខទូរស័ព្ទ, លីងផែនទី, ម៉ោង) ចូលទៅក្នុង Firebase ក្នុង Collection deliveries ជាប្រវត្តិទុក។
Bot ផ្ញើសារដែលមាន លេខទូរស័ព្ទអតិថិជន និង លីងផែនទី Google Maps ទៅកាន់ Group ក្រុមការងារ ដើម្បីឱ្យអ្នកដឹកមើលផ្លូវ។
Bot ផ្ញើសារទៅកាន់អតិថិជនវិញថា៖ "🙏 អរគុណច្រើន! ទីតាំងរបស់អ្នកត្រូវបានបញ្ជូនរួចរាល់ហើយ។" រួចបិទប៊ូតុង (Keyboard) ចោលវិញ។
**៤.** គុណសម្បត្តិផ្នែកសុវត្ថិភាព និងស្ថិរភាព (Security & Reliability Detail)
Stateless Server: ដោយសារ Render មិនរក្សាទុកទិន្នន័យពេល Restart ប៉ុន្តែយើងបានរុញទិន្នន័យ Sessions ទាំងអស់ទៅផ្ញើនៅលើ Firebase Firestore Cloud ដូច្នេះទោះបីជាប្រព័ន្ធ Render ធ្វើការរៀបចំកូដថ្មី (Redeploy) ឬ Restart ក៏អតិថិជនដែលកំពុងឆាតជាមួយ Bot មិនគាំង ឬបាត់បង់ដំណាក់កាលផ្ទៀងផ្ទាត់ឡើយ។
Environment Isolation: លេខកូដសម្ងាត់ BOT_TOKEN និង firebase-key.json មិនត្រូវបានផ្ទុកនៅក្នុងកូដលើ GitHub ទេ គឺវាត្រូវបានទាញចេញពី Render Environment Variables ដោយផ្ទាល់ ដែលធានាថាទោះបីជា GitHub របស់អ្នកត្រូវគេលួចមើល ក៏គេមិនអាចចូលទៅកាន់ Database របស់អ្នកបានដែរ។

