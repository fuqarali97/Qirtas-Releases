# Qirtas Releases

Signed release packages and update manifests for **Qirtas** (قرطاس), an offline school accounting system for Windows.

This repository contains **only published release artifacts**. It holds no source code and no school data.

## Contents

| Item | Purpose |
|---|---|
| `manifest.json` | Signed list of available releases (ECDSA P-256). Read by the application when an administrator presses "Check for updates". |
| Release assets | Installer packages (`QirtasSetup-<version>.exe`). Each package's size and SHA-256 are listed in the signed manifest. |

## Integrity

- The application accepts a manifest only if its signature verifies against a public key built into the program, and it is not expired or older than the last one seen.
- A package is installed only if its size and SHA-256 match the signed manifest. A hash file alone is never trusted.
- Do not install files from this repository by hand unless you were told to by the Qirtas administrator.

---

# قرطاس: إصدارات التحديث

حزم الإصدارات وملفات التحديث الموقّعة لنظام **قرطاس** للمحاسبة المدرسية (يعمل دون إنترنت على Windows).

يحتوي هذا المستودع على **ملفات الإصدارات المنشورة فقط**، بلا كود مصدري وبلا أي بيانات مدارس.

- يقرأ البرنامج الملف `manifest.json` عندما يضغط المشرف «فحص التحديثات» فقط.
- لا يقبل البرنامج أي ملف تحديث إلا بتوقيع صحيح وبصمة مطابقة. لا تثبّت أي ملف من هنا يدوياً إلا بتوجيه من مشرف قرطاس.
