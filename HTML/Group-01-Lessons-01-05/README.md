# HTML --- Notes & Study Guide

## Section 1: Lessons 1--5

> هذا الملف يجمع شرح أول خمسة دروس في HTML، بالإضافة إلى الموضوعات
> المطلوب البحث عنها: بنية مستند HTML، العناصر والوسوم، الفرق بين `head`
> و`body`، وتعليقات HTML.

------------------------------------------------------------------------

## 1. What is HTML?

**HTML** اختصار لـ **HyperText Markup Language**، وهي لغة ترميز تُستخدم
لبناء هيكل ومحتوى صفحات الويب.

HTML ليست Programming Language؛ لأنها لا تنفذ منطقًا برمجيًا مثل الشروط
والحلقات بنفسها. هي تصف للمتصفح معنى المحتوى وتنظيمه.

تقنيات الويب الأساسية:

-   **HTML:** تحدد هيكل ومحتوى الصفحة.
-   **CSS:** تتحكم في شكل الصفحة وتنسيقها وألوانها وتخطيطها.
-   **JavaScript:** تضيف التفاعل والسلوك البرمجي.

مثال بسيط:

``` html
<h1>Welcome</h1>
<p>I am learning web development.</p>
```

هنا HTML تخبر المتصفح أن النص الأول عنوان رئيسي، والثاني فقرة.

------------------------------------------------------------------------

## 2. HTML Document Structure

كل صفحة HTML حديثة لها هيكل أساسي. غالبًا نبدأ بهذا القالب:

``` html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="A short description of the page">
    <title>My First Page</title>
</head>
<body>
    <h1>Hello World</h1>
    <p>This is my first web page.</p>
</body>
</html>
```

### شرح أجزاء المستند

  -----------------------------------------------------------------------
  الجزء                               وظيفته
  ----------------------------------- -----------------------------------
  `<!DOCTYPE html>`                   يعلن أن المستند يستخدم HTML
                                      الحديثة، ويساعد المتصفح على العمل
                                      في Standards Mode.

  `<html>`                            العنصر الجذر الذي يحتوي مستند HTML
                                      كله.

  `lang="en"`                         يحدد اللغة الأساسية لمحتوى الصفحة.
                                      يمكن استخدام `ar` للمحتوى العربي.

  `<head>`                            يحتوي بيانات وإعدادات الصفحة التي
                                      لا تُعرض عادةً كمحتوى داخل الصفحة.

  `<meta>`                            يضيف بيانات وصفية مثل ترميز الأحرف
                                      ووصف الصفحة وإعدادات العرض.

  `<title>`                           يحدد عنوان الصفحة الذي يظهر عادةً في
                                      تبويب المتصفح.

  `<body>`                            يحتوي المحتوى الذي يظهر للمستخدم
                                      داخل صفحة الويب.
  -----------------------------------------------------------------------

### لماذا نكتب DOCTYPE؟

`<!DOCTYPE html>` ليس HTML Element ولا يظهر للمستخدم. هو إعلان للمتصفح
عن نوع المستند، واستخدام الصيغة الحديثة يساعد المتصفح على عرض الصفحة في
**Standards Mode** بدلًا من **Quirks Mode** الذي يحاكي بعض سلوكيات
المتصفحات القديمة.

ضعه في أول الملف قبل `<html>`.

### Standards Mode vs Quirks Mode

-   **Standards Mode:** المتصفح يعرض الصفحة وفق معايير الويب الحديثة.
-   **Quirks Mode:** وضع توافق قديم قد يستخدمه المتصفح مع بعض المستندات
    القديمة أو التي لا تحتوي على DOCTYPE مناسب.
-   في المشاريع الجديدة، اكتب `<!DOCTYPE html>` دائمًا.

------------------------------------------------------------------------

## 3. HTML Elements And Tags

من المهم التمييز بين المصطلحات التالية:

### Tag

الـ **Tag** هو العلامة المكتوبة بين الأقواس الزاوية، مثل:

``` html
<p>
</p>
```

-   `<p>` هو Opening Tag.
-   `</p>` هو Closing Tag.

### Element

الـ **Element** هو العنصر كاملًا: Opening Tag والمحتوى وClosing Tag،
عندما يكون لهما وجود.

``` html
<p>Hello HTML</p>
```

السطر السابق يمثل Paragraph Element.

### Attribute

الـ **Attribute** تضيف معلومات أو إعدادات للعنصر، وتُكتب عادةً داخل
Opening Tag.

``` html
<a href="https://example.com">Visit Example</a>
```

-   `a`: اسم العنصر.
-   `href`: اسم الـ Attribute.
-   `https://example.com`: قيمة الـ Attribute.
-   `Visit Example`: محتوى الرابط.

### Void Elements

بعض عناصر HTML لا تحتوي على محتوى ولا تحتاج إلى Closing Tag. تُسمى **Void
Elements**.

أمثلة:

``` html
<img src="photo.jpg" alt="A sample photo">
<br>
<hr>
<input type="text">
<meta charset="UTF-8">
<link rel="stylesheet" href="style.css">
```

لا تكتب Closing Tags لهذه العناصر.

### Elements Nesting

يمكن وضع عنصر داخل عنصر آخر عندما تسمح قواعد HTML بذلك:

``` html
<div>
    <h1>My Website</h1>
    <p>Welcome to my website.</p>
</div>
```

-   `div` هو Parent Element.
-   `h1` و`p` هما Child Elements بالنسبة إلى `div`.
-   `h1` و`p` عنصران Siblings لأنهما يشتركان في نفس الـ Parent.

يجب إغلاق العناصر بترتيب صحيح، مثل الأقواس المتداخلة:

``` html
<div>
    <p>Hello <strong>Ahmed</strong></p>
</div>
```

ولا تخلط ترتيب الإغلاق.

------------------------------------------------------------------------

## 4. HTML Head Vs Body

الفرق الأساسي:

### The Head

عنصر `<head>` يحتوي معلومات وإعدادات عن المستند، وليس المحتوى الأساسي
الذي يُعرض داخل الصفحة.

من أمثلته:

``` html
<head>
    <meta charset="UTF-8">
    <meta name="description" content="Learning HTML">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Learning HTML</title>
    <link rel="stylesheet" href="style.css">
</head>
```

أهم العناصر التي قد تجدها داخل `head`:

-   `title`: عنوان المستند في تبويب المتصفح.
-   `meta`: بيانات وصفية عن الصفحة.
-   `link`: ربط ملفات خارجية، مثل ملفات CSS.
-   `style`: كتابة CSS داخلي.
-   `script`: يمكن وضع JavaScript داخلي أو ربط ملف خارجي، مع مراعاة
    خصائص التحميل المناسبة.

### The Body

عنصر `<body>` يحتوي المحتوى الذي يظهر للمستخدم داخل صفحة الويب:

``` html
<body>
    <h1>Welcome</h1>
    <p>This content appears on the page.</p>
    <img src="photo.jpg" alt="A sample photo">
    <a href="https://example.com">Visit Example</a>
</body>
```

### مقارنة سريعة

  -----------------------------------------------------------------------
  Head                                Body
  ----------------------------------- -----------------------------------
  بيانات وإعدادات المستند             محتوى الصفحة

  يحتوي عادةً `title` و`meta` و`link`  يحتوي عناوين وفقرات وصور وروابط
                                      وغيرها

  محتواه لا يظهر عادةً داخل مساحة      محتواه يظهر للمستخدم بحسب طبيعة
  الصفحة                              العنصر
  -----------------------------------------------------------------------

**ملحوظة مهمة:** عنوان `title` يظهر في تبويب المتصفح، وليس كعنوان داخل
محتوى الصفحة. لو تريد عنوانًا ظاهرًا داخل الصفحة استخدم مثلًا `h1`.

------------------------------------------------------------------------

## 5. Meta Elements

عنصر `meta` يقدم بيانات وصفية عن الصفحة، ويُكتب داخل `head`. وهو Void
Element، لذلك لا يحتاج إلى Closing Tag.

أمثلة مهمة:

### Character Encoding

``` html
<meta charset="UTF-8">
```

يحدد ترميز الأحرف. استخدام UTF-8 يساعد على عرض أحرف لغات متعددة، ومنها
العربية، بصورة صحيحة.

### Description

``` html
<meta name="description" content="A website about learning web development.">
```

يقدم وصفًا مختصرًا لمحتوى الصفحة. قد تستخدمه محركات البحث في عرض مقتطف
للصفحة، لكنها ليست ملزمة بعرضه دائمًا.

### Viewport

``` html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

يساعد على ضبط مساحة العرض ومقياس الصفحة على الأجهزة المختلفة، خصوصًا
الهواتف.

### Author

``` html
<meta name="author" content="Ahmed">
```

يحدد مؤلف أو صاحب محتوى الصفحة كمعلومة وصفية.

------------------------------------------------------------------------

## 6. First Project And First Page

لإنشاء أول صفحة:

1.  أنشئ مجلدًا للمشروع.
2.  أنشئ داخله ملفًا باسم `index.html`.
3.  افتح الملف في محرر الأكواد.
4.  اكتب هيكل HTML الأساسي.
5.  افتح الملف في المتصفح لمشاهدة النتيجة.

مثال على تنظيم ملفات بسيط:

``` text
my-first-project/
│
├── index.html
├── style.css
└── images/
    └── profile.jpg
```

ملف `index.html` هو غالبًا الصفحة الرئيسية للمشروع، و`style.css` ملف
التنسيق الخارجي.

------------------------------------------------------------------------

## 7. HTML Comments

التعليقات هي نصوص يكتبها المطور داخل الكود لتوضيح شيء أو ترك ملاحظة.
المتصفح لا يعرض التعليق كمحتوى داخل الصفحة.

صيغة HTML Comment:

``` html
<!-- This is an HTML comment -->
```

### Multiple-Line Comment

يمكن كتابة تعليق على عدة أسطر:

``` html
<!--
This is a multiple-line comment.
It can explain a section of the HTML document.
The browser does not display this text as page content.
-->
```

### استخدامات التعليقات

-   شرح جزء معقد من الكود.
-   تقسيم الملف إلى أقسام واضحة.
-   ترك ملاحظات للمطورين.
-   تعطيل جزء من الكود مؤقتًا أثناء التجربة.

مثال:

``` html
<body>

    <!-- Main page heading -->
    <h1>My Website</h1>

    <!-- About section -->
    <p>I am learning HTML.</p>

</body>
```

### هل التعليقات مكان آمن للأسرار؟

لا. لا تضع كلمات مرور أو مفاتيح API أو معلومات خاصة داخل HTML Comments؛
لأن المستخدم يستطيع مشاهدة مصدر الصفحة في المتصفح.

------------------------------------------------------------------------

## 8. Browser And DOM Basics

المتصفح مثل Chrome أو Firefox يقرأ ملفات HTML ويفسرها حتى يعرض صفحة
الويب.

بصورة مبسطة:

1.  يحصل المتصفح على ملف HTML.
2.  يحلل HTML ويقرأ العناصر.
3.  يبني تمثيلًا شجريًا للمستند يسمى **DOM**.
4.  يستخدم DOM مع CSS وJavaScript لتكوين الصفحة والتعامل معها.

### What is the DOM?

**DOM** اختصار **Document Object Model**.

هو تمثيل للمستند في صورة شجرة من Objects/Nodes، ويمكن لـ JavaScript
الوصول إلى عناصر الصفحة وتعديلها من خلاله.

مثال HTML:

``` html
<body>
    <h1>Hello</h1>
    <p>Welcome</p>
</body>
```

تمثيل مبسط:

``` text
Document
└── html
    ├── head
    └── body
        ├── h1
        │   └── "Hello"
        └── p
            └── "Welcome"
```

الـ DOM ليس مجرد نص HTML؛ بل نموذج يستطيع المتصفح والـ JavaScript
التعامل معه.

------------------------------------------------------------------------

## 9. Quick Review

-   HTML اختصار HyperText Markup Language.
-   HTML مسؤولة عن هيكل ومحتوى الصفحة.
-   CSS مسؤولة عن التنسيق والمظهر.
-   JavaScript مسؤولة عن التفاعل والسلوك البرمجي.
-   `<!DOCTYPE html>` إعلان نوع المستند ويساعد على تفعيل Standards Mode.
-   `<html>` هو العنصر الجذر.
-   `<head>` يحتوي بيانات وإعدادات المستند.
-   `<body>` يحتوي المحتوى الظاهر للمستخدم.
-   `title` يظهر عادةً في تبويب المتصفح.
-   `meta` عنصر Void يقدم بيانات وصفية.
-   Tag هو العلامة، أما Element فهو العنصر كاملًا.
-   Attribute تضيف معلومات للعنصر.
-   Void Elements لا تحتاج إلى Closing Tag.
-   Nesting يعني وضع عنصر داخل عنصر آخر وفق قواعد HTML.
-   Comments لا تظهر كمحتوى في الصفحة، لكنها ليست وسيلة لحماية الأسرار.
-   DOM هو تمثيل المستند في صورة شجرة من Nodes.

------------------------------------------------------------------------

## 10. Search Topics For Further Learning

ابحث عن الموضوعات التالية بالإنجليزية لتوسيع فهمك:

1.  `HTML Document Structure`
2.  `HTML Elements And Tags`
3.  `HTML Head Vs Body`
4.  `HTML Comments`
5.  `HTML DOM Tree Explained`
6.  `HTML Parsing`
7.  `DOCTYPE Standards Mode Quirks Mode`
8.  `HTML Void Elements`
9.  `HTML Attributes`

### مصادر مفيدة

-   [MDN -- HTML: HyperText Markup
    Language](https://developer.mozilla.org/en-US/docs/Web/HTML)
-   [MDN -- HTML Document
    Structure](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
-   [W3C Markup Validation Service](https://validator.w3.org/)

------------------------------------------------------------------------

## 11. Practice Assignment

أنشئ صفحة شخصية بسيطة باسم `My Profile`، وطبّق فيها ما يلي:

1.  استخدم `<!DOCTYPE html>`.
2.  أضف عنصر `html` مع تحديد اللغة.
3.  أضف `head` يحتوي على `title` و`meta charset` و`meta description`
    و`meta viewport`.
4.  أضف `body` يحتوي على عنوان رئيسي باستخدام `h1`.
5.  أضف قسمًا بعنوان `About Me` باستخدام `h2`.
6.  اكتب فقرتين باستخدام `p`.
7.  أضف صورة باستخدام `img` مع `src` و`alt`.
8.  أضف رابطًا باستخدام `a` و`href`.
9.  استخدم تعليق HTML لتوضيح بداية كل قسم.
10. تأكد من صحة ترتيب فتح وإغلاق العناصر.

**التحدي:** افتح الصفحة في المتصفح، ثم استخدم View Page Source
وDeveloper Tools لملاحظة الفرق بين HTML المكتوب وDOM الذي أنشأه المتصفح.
