# Market Analyzer Android — Starter MVP

## কী আছে
- Android Studio project (Kotlin + WebView)
- Binance public REST API থেকে BTCUSDT, ETHUSDT, SOLUSDT, BNBUSDT-এর candle data
- 1m, 5m, 15m, 1h timeframe
- EMA 9/21, RSI(14), MACD-ভিত্তিক নিয়ম-নির্ভর UP BIAS / DOWN BIAS / WAIT সারাংশ

## কী এখনো নেই
- Forex live OHLC: একটি নির্ভরযোগ্য provider ও API key যোগ করতে হবে।
- Quotex direct feed: কোনো অফিসিয়াল পাবলিক API এখানে সংযুক্ত করা হয়নি। তৃতীয় পক্ষের feed-কে Quotex-এর quote বলা যাবে না।
- APK build/signing: Android Studio দিয়ে build করতে হবে।

## চালানোর নিয়ম
1. Android Studio-তে এই ফোল্ডার Open করুন।
2. Gradle sync সম্পন্ন হতে দিন।
3. Android device বা emulator নির্বাচন করে Run চাপুন।
4. ইন্টারনেট সংযোগ চালু রাখুন।

## গুরুত্বপূর্ণ
এটি শিক্ষামূলক/পেপার-অ্যানালাইসিসের নমুনা। সিগন্যাল নিশ্চিত ভবিষ্যদ্বাণী নয়, লাভের নিশ্চয়তা নয় এবং কোনো trade execute করে না। Binance-এর public endpoint-এর availability বা rate limit বদলাতে পারে।
