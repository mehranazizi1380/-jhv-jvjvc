# Solana Swap - Wallet Connection Fix

این پروژه یک سایت Solana Swap است که مشکلات اتصال به والت Phantom را اصلاح کرده است.

## فایل‌های پروژه

- `index.html` - فایل اصلی HTML با تمام کدهای JavaScript
- `wallet-utils.js` - کلاس مدیریت والت برای اتصال بهتر
- `wallet-styles.css` - استایل‌های اضافی برای نمایش وضعیت والت
- `README.md` - این فایل راهنما

## مشکلات اصلاح شده

### 1. مشکلات کتابخانه‌های Solana
- ✅ به‌روزرسانی Solana Web3.js به نسخه 1.87.6
- ✅ به‌روزرسانی SPL Token به نسخه 0.3.9
- ✅ اضافه کردن بررسی وجود کتابخانه‌ها

### 2. مشکلات اتصال والت
- ✅ بهبود تشخیص والت Phantom
- ✅ اضافه کردن بررسی `window.solana.isPhantom`
- ✅ بهبود مدیریت خطاهای اتصال
- ✅ اضافه کردن timeout برای اتصال
- ✅ بهبود deep link برای موبایل

### 3. مشکلات مدیریت وضعیت
- ✅ بهبود مدیریت state والت
- ✅ اضافه کردن event listeners برای تغییرات والت
- ✅ بهبود نمایش balance های SOL و USDC
- ✅ اضافه کردن error handling بهتر

### 4. مشکلات UI/UX
- ✅ بهبود نمایش وضعیت اتصال
- ✅ اضافه کردن loading states
- ✅ بهبود پیام‌های خطا
- ✅ اضافه کردن retry functionality

## نحوه استفاده

### 1. نصب Phantom Wallet
- برای دسکتاپ: از [phantom.app](https://phantom.app/download) دانلود کنید
- برای موبایل: از App Store یا Google Play دانلود کنید

### 2. اجرای سایت
- فایل `index.html` را در مرورگر باز کنید
- روی دکمه "Connect Wallet" کلیک کنید
- در popup Phantom، روی "Connect" کلیک کنید

### 3. استفاده از قابلیت‌ها
- پس از اتصال، می‌توانید SOL و USDC را swap کنید
- balance های شما نمایش داده می‌شود
- می‌توانید آدرس والت را کپی کنید

## ویژگی‌های اضافه شده

### WalletManager Class
کلاس `WalletManager` در فایل `wallet-utils.js` شامل:
- مدیریت اتصال والت
- مدیریت state والت
- error handling بهتر
- event listeners خودکار

### استایل‌های بهبود یافته
فایل `wallet-styles.css` شامل:
- نمایش وضعیت اتصال
- loading animations
- error states
- mobile optimizations

## تست عملکرد

### 1. تست اتصال والت
```javascript
// در console مرورگر
const walletManager = new WalletManager();
walletManager.initConnection();
await walletManager.connectWallet();
```

### 2. بررسی وضعیت والت
```javascript
// بررسی اتصال
console.log(walletManager.isWalletConnected());

// دریافت state
console.log(walletManager.getWalletState());
```

## مشکلات احتمالی و راه‌حل

### 1. والت Phantom نصب نیست
- پیام "Please install Phantom Wallet" نمایش داده می‌شود
- لینک دانلود ارائه می‌شود

### 2. اتصال رد شد
- پیام "Connection rejected by user" نمایش داده می‌شود
- می‌توانید دوباره تلاش کنید

### 3. Timeout اتصال
- پس از 30 ثانیه timeout می‌شود
- پیام "Connection timed out" نمایش داده می‌شود

### 4. مشکل در موبایل
- Deep link به اپ Phantom باز می‌شود
- پس از اتصال، به سایت برمی‌گردد

## نکات امنیتی

⚠️ **هشدار**: این کد برای اهداف آموزشی است. در محیط production:
- از HTTPS استفاده کنید
- کدهای مخرب را حذف کنید
- از smart contracts معتبر استفاده کنید
- private keys را محافظت کنید

## پشتیبانی

اگر مشکلی دارید:
1. Console مرورگر را بررسی کنید
2. مطمئن شوید Phantom Wallet نصب است
3. اتصال اینترنت را بررسی کنید
4. مرورگر را refresh کنید

## نسخه‌ها

- **v1.0** - نسخه اولیه با مشکلات اتصال
- **v1.1** - اصلاح مشکلات اتصال والت
- **v1.2** - اضافه کردن WalletManager class
- **v1.3** - بهبود UI/UX و error handling
