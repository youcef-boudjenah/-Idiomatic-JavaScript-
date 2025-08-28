# 🧭 Idiomatic JavaScript — دليل منسّق وسهل القراءة

> هدف الدليل: نوحّد ستايل الكود في أي مشروع JavaScript باش يبان وكأنه مكتوب من طرف شخص واحد: مقروء، ثابت، وسهل الصيانة.

---

## 1) الفلسفة والقواعد الذهبية

- **التناسق قانون**: اختار ستايل واحد وطبّقه في كل الملفات.
- **الوضوح فوق الذكاء**: كود واضح أفضل من كود “ذكي” صعب الفهم.
- **اكتب لغيرك**: الكود لازم يفهموه الناس اللي راح يشتغلو عليك بعدك.
- **أتمتة التناسق**: ESLint + Prettier + EditorConfig في CI قبل الدمج.

---

## 2) التنسيق العام (Formatting)

### 2.1 المسافات والهوامش
- لا تخلطش بين **Spaces** و**Tabs**.
- اعتمد **مسافتين** (2 spaces) كإزاحة افتراضية.
- احذف المسافات في نهاية الأسطر تلقائيًا عبر Prettier.

### 2.2 الأقواس والفواصل
- القوس `{` يُفتح في **نفس السطر**.
- الفاصلة المنقوطة **إلزامية** في نهاية الجملة.
- فراغات:
  - بعد الكلمات المفتاحية: `if (condition) {}`
  - داخل الأقواس والدوال: `function f(a, b) {}`

### 2.3 طول السطر والتفافه
- حدّ السطر: **100–120** حرف.
- كسّر السطر عند السلاسل الطويلة أو المعاملات المركّبة.

---

## 3) قواعد التسمية (Naming)

- **camelCase** للمتغيرات والدوال: `userName`, `getProfile`.
- **PascalCase** للفئات والمكوّنات: `UserService`, `AuthGuard`.
- **UPPER_SNAKE_CASE** للثوابت: `MAX_RETRY`, `API_BASE_URL`.
- أسماء معبّرة: تجنّب الأحرف المفردة إلا في الحلقات: `i`, `j`.
- أسماء المصفوفات بالجمع: `users`, واسم المفرد للعناصر: `user`.

---

## 4) التصريحات والمتغيرات

- استعمل **const** افتراضيًا. استعمل **let** عند التغيير. تجنّب **var**.

```js
const limit = 10
let count = 0
```

- اجمع التصريحات في أعلى النطاق عند الحاجة.

---

## 5) الدوال والأنماط المفضّلة

### 5.1 دوال الأسهم (Arrow Functions)
- استعملها للدوال القصيرة والـ callbacks.

```js
const double = x => x * 2
users.map(u => u.name)
```

### 5.2 التصريح مقابل التعبير
- التصريح المسمّى مناسب للدوال العمومية؛ التعبير مناسب للمتغيرات.

```js
function sum(a, b) { return a + b }
const mul = (a, b) => a * b
```

### 5.3 القيم الافتراضية وتفكيك المعطيات
```js
function createUser({ name, email, role = 'user' }) { return { name, email, role } }
```

### 5.4 ربط this
- فضّل Arrow داخل callbacks أو `Function.prototype.bind` عند اللزوم.

---

## 6) السلاسل النصية (Strings)

- التزم بنوع واحد من الاقتباس: `'` أو `"`.
- استعمل **Template Literals** للتركيب:

```js
const msg = `Hello, ${user.name}!`
```

---

## 7) الكائنات والمصفوفات

- أنشئ عبر **الترميز الحرفي**:
```js
const user = { id: 1, name: 'Ali' }
const list = [1, 2, 3]
```
- ترتيب المفاتيح منطقي: ثابتة، ثم مشتقة، ثم دوال.
- لا تعدّل المعطيات مباشرة (إن أمكن): فضّل نسخًا جديدة.

```js
const next = { ...state, count: state.count + 1 }
const items2 = [...items, newItem]
```

---

## 8) التحكم في التدفق (Control Flow)

- **الحراس والعودة المبكرة (Guard/Early Return)** أفضل من التعشيش العميق.

```js
function save(u) { if (!u) return false; if (!u.id) return false; return repo.save(u) }
```

- **تجنّب switch** إذا أمكن؛ استخدم خريطة مع وظائف:
```js
const handlers = { a: () => 1, b: () => 2, default: () => 0 }
const handle = key => (handlers[key] || handlers.default)()
```

---

## 9) المقارنات والأنواع (Type & Equality)

- استعمل **===** و**!==**.
- فحص النوع:
```js
typeof x === 'string'
Array.isArray(arr)
x == null // فقط لمطابقة null و undefined
```
- تحقق من الطول/الفراغ بالصدق المنطقي:
```js
if (arr.length) {}
if (!str) {}
```

---

## 10) التعامل مع الأخطاء (Errors)

- استعمل try/catch حيث يُتوقَّع الفشل.
- أرْمِ أخطاءً ذات معنى ووفّر سياقًا كافيًا.
- لا تبتلع الأخطاء؛ سجّلها أو أعِد رميها.

```js
try { await service.run() } catch (e) { logger.error(e); throw e }
```

---

## 11) البرمجة الدالية على المصفوفات

- فضّل `map`, `filter`, `reduce`, `some`, `every` على الحلقات التقليدية عندما يزيد وضوح الكود.

```js
const names = users.filter(u => u.active).map(u => u.name)
```

- للحلقات الأدائية الشديدة: `for (let i = 0; i < n; i++) {}`.

---

## 12) التعليقات والتوثيق

- اشرح **السبب** لا **الماذا البديهي**.
- استعمل JSDoc للدوال العامة أو المكتبات:

```js
/**
 * @param {string} id
 * @returns {Promise<User>}
 */
function getUser(id) { /* ... */ }
```

---

## 13) وحدات وتعليب (Modules)

- استعمل **ES Modules**: `import` و `export`.

```js
import { getUser } from './api.js'
export function login() {}
export default App
```

- لا تخلط CommonJS و ESM في نفس الملف.

---

## 14) الأمن (Security) — اختصارات عملية

- لا تستعمل `eval` أو دوال جديدة من نصوص (`new Function`).
- عقّم مدخلات المستخدم قبل الاستعمال/العرض.
- لا تضع أسرارًا في العميل؛ استعمل متغيرات بيئة في الخادم.

---

## 15) الأداء (Performance) — إرشادات سريعة

- تجنب الإنشاء داخل الحلقات الحرجة.
- ثبّت المراجع المتكررة، وفضّل الهياكل غير المتغيّرة لتجنّب نسخ كبيرة بدون داعٍ.
- قيّس الأداء بدل التخمين (Performance API, profiling).

---

## 16) أدوات الجودة (Tooling)

- **ESLint**: قواعد موحدة.
- **Prettier**: تنسيق تلقائي.
- **EditorConfig**: توحيد إعدادات المحرر.
- **Husky + lint-staged**: تشغيل الفحوص قبل الكومِت.

### 16.1 إعداد سريع (npm)

```bash
npm i -D eslint prettier eslint-config-prettier eslint-plugin-import husky lint-staged
```

**.eslintrc.json**
```json
{
  "env": { "es2022": true, "browser": true, "node": true },
  "extends": ["eslint:recommended", "plugin:import/recommended", "prettier"],
  "parserOptions": { "ecmaVersion": 2022, "sourceType": "module" },
  "rules": {
    "no-var": "error",
    "prefer-const": "error",
    "eqeqeq": ["error", "always"],
    "no-unused-vars": ["warn", { "argsIgnorePattern": "^_" }],
    "no-console": ["warn", { "allow": ["warn", "error"] }]
  }
}
```

**.prettierrc**
```json
{ "semi": true, "singleQuote": true, "printWidth": 100, "tabWidth": 2, "trailingComma": "es5" }
```

**.editorconfig**
```
root = true

[*]
charset = utf-8
indent_style = space
indent_size = 2
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
```

**package.json (مقتطف)**
```json
{
  "scripts": {
    "lint": "eslint .",
    "format": "prettier -w .",
    "prepare": "husky"
  },
  "lint-staged": {
    "*.{js,ts,jsx,tsx}": ["eslint --fix", "prettier -w"],
    "*.{json,md,css,scss,html}": ["prettier -w"]
  }
}
```

---

## 17) الاختبارات (Testing)

- اختبر السلوك العام لا التفاصيل الداخلية.
- سمِّ الاختبارات بوضوح واستعمل Arrange-Act-Assert.
- أمثلة (Jest):

```js
test('login succeeds with valid creds', async () => { /* ... */ })
```

---

## 18) نمط الكومِت والفروع (Git)

- فروع حسب الميزة/الإصلاح: `feat/login`, `fix/typo`.
- رسائل كومِت وفق **Conventional Commits**:
  - `feat: add password strength meter`
  - `fix: handle null token on refresh`

---

## 19) لائحة تحقق (Checklist) سريعة للمراجعة

- أسماء واضحة وثابتة.
- لا var؛ **const/let** فقط.
- == ممنوع؛ **===** فقط (إلا في `x == null`).
- دوال قصيرة بمسؤولية واحدة.
- Early return بدل تعشيش if.
- استخدام map/filter/reduce عند الوضوح.
- لا تعديل مباشر للمعطيات المشتركة.
- تغطية اختبارات أساسية للواجهات العامة.
- ESLint + Prettier يمران بنجاح قبل الدمج.

---

## 20) أمثلة سريعة — قبل/بعد

**سيئ**
```js
function q(s){return document.querySelectorAll(s)}
let i,a=[],els=q('#foo');
for(i=0;i<els.length;i++){a.push(els[i])}
```

**جيّد**
```js
const query = selector => document.querySelectorAll(selector)
const elements = Array.from(query('#foo'))
```

**حارس وعودة مبكرة**
```js
function submit(form){ if(!form) return; if(!form.isValid) return; return api.send(form.data) }
```

---

### خاتمة
هذا الدليل يركّز على: **التناسق، الوضوح، والأتمتة**. طبّق الأدوات، احترم القواعد، وخلي فريقك يكتب كودًا يشبه بعضه ويدوم.

