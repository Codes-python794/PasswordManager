# 🔐 Password Manager | مدير كلمات المرور

[English](#english) | [العربية](#arabic)

---

<a id="english"></a>

## English

A simple desktop password manager written in Python. It stores website accounts in a local SQLite database. Every field is encrypted with **AES-256-GCM**, keys are derived from your master password with **Argon2id**, and the master password itself is saved only as an **Argon2 hash** so it can be verified. The interface is built with **PySide6 (Qt)**.

### Features

- Master password set on first use and verified on every add
- Add a website account (site name, username, password)
- Show all saved accounts (decrypted with your master password)
- Delete an account by its ID
- Everything is stored locally, with no internet connection or server
- Site name, username, and password are all encrypted, not just the password

### Requirements

- Python **3.12 or newer** (the code uses nested quotes inside f-strings)
- Dependencies (see `requirements.txt`):

| Package | Version |
|---|---|
| `PySide6` | >= 6.6 |
| `argon2-cffi` | >= 23.1.0 |
| `cryptography` | >= 42.0.0 |

### Installation

```bash
pip install -r requirements.txt
```

### Usage

```bash
python main.py
```

The database file `database.db` is created automatically in the folder you run the program from.

**First run: setting the master password**

1. Click **Add new website** and type the master password in the first field.
2. On the first use the app saves a hash of it and shows **"Click again"**. No account is saved yet.
3. Fill in the fields and click **Add** again to save your first account.

**Everyday use**

- **Add new website**: enter the master password, then the website name, username, and password, and click *Add*. If the master password is different from the saved one, you get *"You entered different password"* and nothing is saved.
- **Show all website**: enter the master password and click *Show all*. A wrong password shows *"You enter password wrong"*.
- **Delete website**: enter the numeric ID shown in the list and click *Delete*.

### Project Structure

| File | Description |
|---|---|
| `main.py` | Entry point; wires the modules together |
| `config.py` | Shared objects (database, crypto, manager) |
| `database.py` | SQLite connection and table creation |
| `crypt.py` | Master password hashing/verification, key derivation (Argon2id), AES-GCM encryption/decryption |
| `password_manager.py` | Add, show, and delete logic |
| `ui.py` | PySide6 graphical interface |

### Database Tables

- `password_main`: holds the Argon2 hash of the master password (used only to verify it).
- `websites`: holds the encrypted name, username, and password of each account, plus its salt and three nonces.

### How Encryption Works

1. The master password is stored only as an **Argon2** hash in `password_main`, and checked before adding an account.
2. A random 16-byte **salt** is generated for each entry.
3. A 32-byte key is derived from the master password and salt using **Argon2id** (`time_cost=5`, `memory_cost=40000`, `parallelism=4`).
4. The name, username, and password are each encrypted with **AES-GCM** using a separate random 12-byte **nonce**.
5. The ciphertexts, salt, and nonces are saved in the `websites` table.

### Security Notes

- If you forget the master password, your data **cannot be recovered**.
- Back up `database.db` regularly and keep it somewhere safe.
- Showing accounts does not check the saved hash; a wrong password is detected when decryption fails.
- This is a learning/personal project and has not been security-audited.

---

<a id="arabic"></a>

<div dir="rtl" align="right">

## العربية

مدير كلمات مرور بسيط لسطح المكتب مكتوب بلغة بايثون. يحفظ حسابات المواقع في قاعدة بيانات **SQLite** محلية. كل الحقول مشفّرة بخوارزمية **AES-256-GCM**، ويتم اشتقاق المفاتيح من كلمة المرور الرئيسية باستخدام **Argon2id**، أما كلمة المرور الرئيسية نفسها فتُحفظ فقط على شكل **هاش Argon2** للتحقق منها. الواجهة مبنية بمكتبة **PySide6 (Qt)**.

### المميزات

- تحديد كلمة مرور رئيسية عند أول استخدام والتحقق منها عند كل إضافة
- إضافة حساب موقع (اسم الموقع، اسم المستخدم، كلمة المرور)
- عرض كل الحسابات المحفوظة (يتم فك تشفيرها بكلمة مرورك الرئيسية)
- حذف حساب باستخدام رقمه (ID)
- كل شيء يُخزَّن محليًا بدون إنترنت أو سيرفر
- يتم تشفير اسم الموقع واسم المستخدم وكلمة المرور، وليس كلمة المرور فقط

### المتطلبات

- بايثون **3.12 أو أحدث** (الكود يستخدم علامات اقتباس متداخلة داخل f-strings)
- المكتبات (موجودة في `requirements.txt`):

| المكتبة | الإصدار |
|---|---|
| `PySide6` | >= 6.6 |
| `argon2-cffi` | >= 23.1.0 |
| `cryptography` | >= 42.0.0 |

### التثبيت

```bash
pip install -r requirements.txt
```

### طريقة الاستخدام

```bash
python main.py
```

يتم إنشاء ملف قاعدة البيانات `database.db` تلقائيًا في نفس المجلد الذي تشغّل منه البرنامج.

**أول تشغيل: تحديد كلمة المرور الرئيسية**

1. اضغط **Add new website** واكتب كلمة المرور الرئيسية في الحقل الأول.
2. في أول استخدام يحفظ البرنامج هاش لها ويعرض رسالة **"Click again"**، ولا يتم حفظ أي حساب بعد.
3. املأ الحقول واضغط **Add** مرة ثانية لحفظ أول حساب.

**الاستخدام اليومي**

- **Add new website** (إضافة موقع): أدخل كلمة المرور الرئيسية، ثم اسم الموقع واسم المستخدم وكلمة المرور، واضغط *Add*. إذا كانت كلمة المرور الرئيسية مختلفة عن المحفوظة تظهر رسالة *"You entered different password"* ولا يتم حفظ شيء.
- **Show all website** (عرض الكل): أدخل كلمة المرور الرئيسية واضغط *Show all*. كلمة مرور خاطئة تظهر رسالة *"You enter password wrong"*.
- **Delete website** (حذف موقع): أدخل رقم الـ ID الظاهر في القائمة (أرقام فقط) واضغط *Delete*.

### هيكل المشروع

| الملف | الوصف |
|---|---|
| `main.py` | نقطة البداية وربط الوحدات ببعضها |
| `config.py` | الكائنات المشتركة (قاعدة البيانات، التشفير، المدير) |
| `database.py` | الاتصال بـ SQLite وإنشاء الجداول |
| `crypt.py` | هاش كلمة المرور الرئيسية والتحقق منها، اشتقاق المفتاح (Argon2id)، والتشفير وفك التشفير (AES-GCM) |
| `password_manager.py` | منطق الإضافة والعرض والحذف |
| `ui.py` | الواجهة الرسومية بـ PySide6 |

### جداول قاعدة البيانات

- `password_main`: يحتوي هاش Argon2 لكلمة المرور الرئيسية (يُستخدم للتحقق منها فقط).
- `websites`: يحتوي الاسم واسم المستخدم وكلمة المرور مشفّرة لكل حساب، مع الـ salt وثلاثة nonces.

### كيف يعمل التشفير

1. كلمة المرور الرئيسية تُحفظ فقط كهاش **Argon2** في جدول `password_main`، ويتم التحقق منها قبل إضافة أي حساب.
2. يتم توليد **salt** عشوائي (16 بايت) لكل حساب.
3. يتم اشتقاق مفتاح (32 بايت) من كلمة المرور الرئيسية والـ salt باستخدام **Argon2id** (`time_cost=5`، `memory_cost=40000`، `parallelism=4`).
4. يتم تشفير الاسم واسم المستخدم وكلمة المرور كل واحد على حدة بـ **AES-GCM** مع **nonce** عشوائي (12 بايت) مختلف لكل حقل.
5. تُحفظ النصوص المشفّرة والـ salt والـ nonces في جدول `websites`.

### ملاحظات أمنية

- إذا نسيت كلمة المرور الرئيسية فلا يمكن استرجاع بياناتك.
- خذ نسخة احتياطية من `database.db` بشكل دوري واحفظها في مكان آمن.
- عرض الحسابات لا يتحقق من الهاش المحفوظ؛ يتم اكتشاف كلمة المرور الخاطئة عند فشل فك التشفير.
- هذا مشروع تعليمي/شخصي ولم تتم مراجعته أمنيًا.

</div>
