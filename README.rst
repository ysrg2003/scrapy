.. |logo| image:: https://raw.githubusercontent.com/scrapy/scrapy/master/docs/_static/logo.svg
   :target: https://scrapy.org
   :alt: Scrapy
   :width: 480px

.. _Scrapy: https://scrapy.org/

|version| |python_version| |tests| |coverage| |conda| |deepwiki|

.. |version| image:: https://img.shields.io/pypi/v/Scrapy.svg
   :target: https://pypi.org/pypi/Scrapy
   :alt: PyPI Version

.. |python_version| image:: https://img.shields.io/pypi/pyversions/Scrapy.svg
   :target: https://pypi.org/pypi/Scrapy
   :alt: Supported Python Versions

.. |tests| image:: https://img.shields.io/github/check-runs/scrapy/scrapy/master?label=tests
   :target: https://github.com/scrapy/scrapy/actions?query=branch%3Amaster
   :alt: Tests

.. |coverage| image:: https://img.shields.io/codecov/c/github/scrapy/scrapy/master.svg
   :target: https://codecov.io/github/scrapy/scrapy?branch=master
   :alt: Coverage report

.. |conda| image:: https://anaconda.org/conda-forge/scrapy/badges/version.svg
   :target: https://anaconda.org/conda-forge/scrapy
   :alt: Conda Version

.. |deepwiki| image:: https://deepwiki.com/badge.svg
   :target: https://deepwiki.com/scrapy/scrapy
   :alt: Ask DeepWiki

دليل Scrapy العربي
==================

هذا المستودع هو المصدر البرمجي لإطار **Scrapy**، وهو إطار عمل مرتفع
المستوى مكتوب بلغة Python لبناء الزواحف التي تزور صفحات الويب وتستخرج منها
بيانات منظَّمة. صُمم Scrapy أساسًا للاستخلاص من الويب، لكنه يصلح أيضًا
لاستهلاك بعض واجهات البرمجة وبناء زواحف عامة لجمع البيانات والمراقبة
والأرشفة والاختبارات الآلية [1]_.

لا يُعد Scrapy قاعدة بيانات أو خدمة استضافة بحد ذاته؛ فهو ينفذ دورة الزحف
والاستخراج، بينما تحدد أنت طريقة التخزين أو التصدير أو التكامل مع خدمة
خارجية. يعمل بأسلوب غير حاجب يعتمد على Twisted، ولذلك يستطيع تنفيذ عدة
طلبات وفق إعدادات التزامن والتهذيب [2]_.

ما الذي ستحققه؟
----------------

بعد اتباع هذا الدليل ستتمكن من إنشاء بيئة افتراضية، تثبيت نسخة المستودع
محليًا، إنشاء مشروع Scrapy، كتابة عنكبوت صغير، تشغيله، وحفظ الناتج في ملف
JSON Lines. لا يحتاج هذا المسار الأول إلى مفتاح API أو كلمة مرور أو حساب
خدمة؛ الاعتماديات الخارجية لا تصبح مطلوبة إلا عند اختيار تكامل اختياري مثل
S3 أو Google Cloud Storage أو FTP أو وكيل محمي.

المتطلبات
=========

.. list-table::
   :header-rows: 1
   :widths: 24 16 60

   * - المتطلب
     - الحالة
     - التفاصيل
   * - Python
     - مطلوب
     - الإصدار 3.10 أو أحدث. يدعم المشروع CPython وPyPy وفق دليل التثبيت الرسمي [3]_.
   * - Git
     - مطلوب للمساهمين
     - مطلوب لاستنساخ المستودع والعمل على فروعه.
   * - بيئة افتراضية
     - موصى بها بشدة
     - تمنع تعارض Scrapy واعتمادياته مع حزم Python النظامية [3]_.
   * - اتصال بالإنترنت
     - مطلوب
     - يحتاج pip إلى الوصول إلى فهرس الحزم، ويحتاج العنكبوت إلى الوصول إلى الموقع المستهدف.
   * - أدوات بناء النظام
     - حسب المنصة
     - قد تحتاج Linux إلى حزم تطوير، وقد تحتاج Windows إلى Microsoft C++ Build Tools، وقد تحتاج macOS إلى Xcode Command Line Tools [3]_.
   * - أسرار أو مفاتيح API
     - غير مطلوبة للمسار الأول
     - أضف بيانات الاعتماد فقط عند تفعيل تكامل يحتاجها، ولا تضعها في Git.

خريطة المستودع
==============

هذا المستودع هو مصدر Scrapy نفسه، وليس مشروع زحف جاهزًا لموقع واحد. لذلك
ستجد فيه نواة الإطار، التوثيق، الاختبارات، وقوالب المشاريع التي ينشئها أمر
``startproject``.

.. list-table::
   :header-rows: 1
   :widths: 26 74

   * - المسار
     - الدور
   * - ``scrapy/``
     - الحزمة البرمجية الأساسية، وتشمل المحرك، المجدول، المنزّل، العناكب، الطلبات والاستجابات، المحددات، خطوط المعالجة، الوسطاء، الإضافات، وإدارة الإعدادات.
   * - ``scrapy/cmdline.py``
     - نقطة التنفيذ الفعلية لأداة سطر الأوامر ``scrapy``.
   * - ``scrapy/__main__.py``
     - يتيح تشغيل الأداة بصيغة ``python -m scrapy``.
   * - ``scrapy/VERSION``
     - مصدر رقم الإصدار الذي يقرأه نظام البناء.
   * - ``scrapy/templates/``
     - قوالب المشاريع والعناكب التي تستخدمها أوامر الإنشاء.
   * - ``tests/``
     - اختبارات الوحدة والتكامل والسلوك، ومنها اختبارات أوامر CLI ومحرك الزحف.
   * - ``docs/``
     - التوثيق المحلي بصيغة reStructuredText، ويحتوي دليل التثبيت والبرنامج التعليمي ومرجع الأوامر.
   * - ``pyproject.toml``
     - تعريف الحزمة، إصدار Python المطلوب، الاعتماديات، الإضافات الاختيارية، نقطة الدخول، وإعدادات الأدوات.
   * - ``tox.ini``
     - بيئات الاختبار والتحقق الآلي للمساهمين.
   * - ``.github/workflows/``
     - سير عمل GitHub Actions للاختبارات والنشر والتحقق على المنصات المختلفة.
   * - ``SECURITY.md``
     - الإصدارات المدعومة وطريقة الإبلاغ عن الثغرات.

التثبيت من نسخة المستودع
========================

Linux وmacOS
------------

نفّذ الأوامر التالية في الطرفية. يبدأ المسار بالانتقال إلى مجلد العمل حتى
لا تُنشأ البيئة الافتراضية في مكان غير مقصود.

.. code-block:: bash

   git clone https://github.com/ysrg2003/scrapy.git
   cd scrapy
   python3 -m venv .venv
   . .venv/bin/activate
   python -m pip install --upgrade pip
   python -m pip install -e .

يُثبت الخيار ``-e .`` نسخة تحريرية من المستودع؛ أي إن تعديلاتك على ملفات
المصدر تنعكس في البيئة دون إعادة تثبيت الحزمة في كل مرة. أما إن أردت
استخدام Scrapy كمستخدم عادي خارج هذا المستودع فاستخدم الأمر التالي داخل
بيئة افتراضية، وهو المسار الذي يوصي به الدليل الرسمي [3]_.

.. code-block:: bash

   python -m pip install Scrapy

تحقق من التثبيت بالأمر:

.. code-block:: bash

   scrapy version -v

يجب أن يظهر سطر يبدأ بـ ``Scrapy`` ويعرض الإصدار ومعلومات الاعتماديات. إذا
ظهر ``command not found`` فتحقق من تفعيل البيئة عبر ``which python`` و
``which scrapy``، ثم نفّذ ``. .venv/bin/activate`` من جذر المستودع.

Ubuntu أو Debian عند فشل بناء الاعتماديات
------------------------------------------

تحتوي النسخ الحديثة من Python غالبًا على عجلات ثنائية جاهزة، لكن بعض
الأنظمة قد تحتاج إلى أدوات التطوير الخاصة بـ lxml وcryptography [3]_. عند
ظهور أخطاء ترجمة أو غياب ملفات مثل ``libxml/xmlversion.h`` أو
``openssl/ssl.h``، نفّذ ما يلي خارج البيئة الافتراضية:

.. code-block:: bash

   sudo apt-get update
   sudo apt-get install -y python3 python3-dev python3-pip libxml2-dev libxslt1-dev zlib1g-dev libffi-dev libssl-dev

ثم من جذر المستودع فعّل البيئة وأعد التثبيت:

.. code-block:: bash

   . .venv/bin/activate
   python -m pip install -e .

إذا استمر الفشل، احتفظ برسالة الخطأ كاملة؛ لا تستبدل هذه الحزم بحزمة
Ubuntu القديمة ``python-scrapy`` لأن التوثيق الرسمي يحذر من أنها قد تكون
أقدم من الإصدار الحالي [3]_.

Windows PowerShell
------------------

يوصي دليل Scrapy باستخدام Anaconda أو Miniconda على Windows لتقليل مشكلات
بناء الاعتماديات [3]_.

.. code-block:: powershell

   conda create -n scrapy-env python=3.12
   conda activate scrapy-env
   conda install -c conda-forge scrapy

إذا كنت تعمل على نسخة المصدر نفسها وتريد تثبيتها تحريريًا، استخدم PowerShell
من جذر المستودع:

.. code-block:: powershell

   py -3.12 -m venv .venv
   .\\.venv\\Scripts\\Activate.ps1
   python -m pip install --upgrade pip
   python -m pip install -e .

قد يتطلب مسار pip على Windows تثبيت **Microsoft C++ Build Tools** مع
مكونات MSVC وWindows SDK [3]_. إذا رفض PowerShell تشغيل ``Activate.ps1``
بسبب سياسة التنفيذ، استخدم جلسة PowerShell مناسبة أو فعّل البيئة من
``cmd.exe`` عبر ``.venv\\Scripts\\activate.bat``.

PyPy وConda
-----------

يمكن تثبيت الحزمة من قناة conda-forge بالأمر التالي:

.. code-block:: bash

   conda install -c conda-forge scrapy

أما PyPy فقد يبني بعض الاعتماديات من المصدر بدل استخدام عجلات CPython،
ولذلك قد يحتاج إلى أدوات بناء إضافية. بعد التثبيت يمكن استخدام
``scrapy bench`` كفحص سريع لسلامة التشغيل [3]_.

أول تشغيل: إنشاء مشروع وعنكبوت
==============================

نفّذ هذا القسم داخل مجلد عمل منفصل عن جذر مستودع Scrapy، حتى لا تخلط بين
مصدر الإطار ومشروع الزحف الذي ستنشئه.

الخطوة الأولى: إنشاء مشروع
---------------------------

.. code-block:: bash

   mkdir -p ~/scrapy-work
   cd ~/scrapy-work
   scrapy startproject quotes_project
   cd quotes_project

ينشئ الأمر مجلد ``quotes_project`` وملف ``scrapy.cfg`` وحزمة Python تحتوي
على ``items.py`` و``middlewares.py`` و``pipelines.py`` و``settings.py``
ومجلد ``spiders/`` [4]_. تحقق من البنية:

.. code-block:: bash

   find . -maxdepth 3 -type f | sort

ينبغي أن ترى على الأقل:

.. code-block:: text

   scrapy.cfg
   quotes_project/__init__.py
   quotes_project/items.py
   quotes_project/middlewares.py
   quotes_project/pipelines.py
   quotes_project/settings.py
   quotes_project/spiders/__init__.py

إذا قال Scrapy إن المجلد موجود أو إن المشروع غير صالح، انتقل إلى
``~/scrapy-work`` وتأكد من اسم مجلد جديد.

الخطوة الثانية: كتابة العنكبوت
-------------------------------

أنشئ الملف ``quotes_project/spiders/quotes.py`` بالمحتوى التالي:

.. code-block:: python

   import scrapy


   class QuotesSpider(scrapy.Spider):
       name = "quotes"
       start_urls = ["https://quotes.toscrape.com/tag/humor/"]

       def parse(self, response):
           for quote in response.css("div.quote"):
               yield {
                   "author": quote.css("small.author::text").get(),
                   "text": quote.css("span.text::text").get(),
               }

           next_page = response.css('li.next a::attr("href")').get()
           if next_page is not None:
               yield response.follow(next_page, callback=self.parse)

يعرّف ``name`` الاسم الذي سيستعمله أمر ``crawl``، وتحدد ``start_urls``
الطلبات الأولى، ويستخرج ``parse`` البيانات بمحددات CSS، ثم يتبع رابط
الصفحة التالية باستخدام ``response.follow``. عند عدم العثور على عنصر،
يعيد ``.get()`` القيمة ``None`` بدل كسر العنكبوت بفهرس غير موجود [1]_ [4]_.

الخطوة الثالثة: فحص العنكبوت
-----------------------------

.. code-block:: bash

   scrapy list
   scrapy check quotes

ينبغي أن يعرض ``scrapy list`` الاسم ``quotes``. إذا لم يظهر العنكبوت،
تحقق من أن الملف داخل ``quotes_project/spiders/`` وأنه يحتوي على فئة ترث
من ``scrapy.Spider`` وتملك قيمة ``name`` فريدة.

الخطوة الرابعة: تشغيل الزحف وحفظ الناتج
----------------------------------------

لإنشاء ملف جديد أو استبدال ملف موجود، استخدم ``-O``:

.. code-block:: bash

   scrapy crawl quotes -O quotes.jsonl

ولإضافة العناصر إلى ملف موجود، استخدم ``-o``:

.. code-block:: bash

   scrapy crawl quotes -o quotes.jsonl

يعني ``-O`` الاستبدال، بينما يعني ``-o`` الإضافة. وعند التشغيل المتكرر
يفضل استخدام JSON Lines بامتداد ``.jsonl``؛ فإضافة سجلات إلى ملف JSON
تقليدي قد تجعله غير صالح نحويًا [4]_. يجب أن ينتهي التشغيل برسالة إغلاق
للعنكبوت وأن ينشأ ملف ``quotes.jsonl``، بحيث يكون كل سطر كائن JSON مستقلًا.

استخدام Scrapy Shell
====================

قبل تعديل العنكبوت، جرّب المحددات في الصدفة التفاعلية:

.. code-block:: bash

   scrapy shell "https://quotes.toscrape.com/page/1/"

داخل الصدفة:

.. code-block:: python

   response.css("title::text").get()
   response.css("div.quote span.text::text").getall()
   response.xpath("//small[@class='author']/text()").getall()

يستخدم Scrapy محددات CSS وXPath، ويُرجع ``.getall()`` قائمة النتائج، بينما
يعيد ``.get()`` أول نتيجة أو ``None`` عند عدم وجودها [4]_. إذا أعاد المحدد
قائمة فارغة، فالمشكلة غالبًا في تغير HTML أو في أن المحتوى يُحمّل بواسطة
JavaScript بعد وصول HTML الأول. افحص الاستجابة الخام، وجرب XPath، ثم راجع
دليل التعامل مع المحتوى الديناميكي.

خريطة دورة التنفيذ
==================

تتحكم **الآلة التنفيذية** في تدفق الزحف. تحصل على الطلبات الابتدائية من
العنكبوت، وتضعها في **المجدول**، ثم تمررها إلى **المنزّل** عبر Downloader
Middleware. يعيد المنزّل استجابة تمر مرة أخرى عبر الوسيط إلى الآلة، التي
تسلمها إلى العنكبوت عبر Spider Middleware. ينتج العنكبوت عناصر وطلبات
جديدة؛ تذهب العناصر إلى Item Pipeline وتعود الطلبات إلى المجدول حتى تنتهي
قائمة العمل [2]_.

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - المكوّن
     - المسؤولية
   * - Engine
     - تنسيق تدفق البيانات وتشغيل المكونات وإطلاق الأحداث.
   * - Scheduler
     - ترتيب الطلبات التي ستنفذ وتغذية الآلة بالطلب التالي.
   * - Downloader
     - جلب الصفحات وإنشاء كائنات ``Response``.
   * - Spider
     - تفسير الاستجابات وإنتاج العناصر والطلبات الجديدة.
   * - Downloader Middleware
     - تعديل الطلب قبل الإرسال أو الاستجابة بعد التنزيل، أو إسقاط الطلب، أو إرجاع استجابة بديلة.
   * - Spider Middleware
     - معالجة مدخلات ومخرجات العنكبوت ومعالجة بعض الاستثناءات.
   * - Item Pipeline
     - تنظيف العناصر والتحقق منها وتخزينها أو تمريرها إلى مكونات لاحقة.
   * - Feed Export
     - تصدير العناصر إلى JSON أو JSON Lines أو CSV أو XML أو مخازن مدعومة.

أوامر CLI المهمة
================

تبحث أداة ``scrapy`` عن ``scrapy.cfg`` في مسارات النظام والمستخدم وجذر
المشروع، وتمنح إعدادات المشروع أولوية أعلى من الإعدادات العامة. وتدعم
متغيرات بيئية لتحديد وحدة الإعدادات أو المشروع أو غلاف Python [5]_.

.. list-table::
   :header-rows: 1
   :widths: 30 15 55

   * - الأمر
     - يحتاج مشروعًا؟
     - الاستخدام
   * - ``scrapy startproject NAME``
     - لا
     - إنشاء هيكل مشروع جديد.
   * - ``scrapy genspider NAME DOMAIN``
     - لا
     - توليد عنكبوت من قالب.
   * - ``scrapy crawl SPIDER``
     - نعم
     - تشغيل عنكبوت مسجل في المشروع.
   * - ``scrapy runspider FILE.py``
     - لا
     - تشغيل ملف عنكبوت مستقل دون مشروع.
   * - ``scrapy list``
     - نعم
     - عرض أسماء العناكب المكتشفة.
   * - ``scrapy check SPIDER``
     - نعم
     - تنفيذ اختبارات العقود.
   * - ``scrapy shell URL``
     - لا
     - تجربة الطلبات والمحددات تفاعليًا.
   * - ``scrapy fetch URL``
     - لا
     - جلب رابط بالطريقة التي يستخدمها Scrapy.
   * - ``scrapy settings --get NAME``
     - حسب الإعداد
     - قراءة قيمة إعداد.
   * - ``scrapy bench``
     - لا
     - قياس أداء سريع محلي.
   * - ``scrapy version -v``
     - لا
     - عرض إصدار Scrapy والاعتماديات والمنصة.

يمكن تشغيل الأداة أيضًا بصيغة:

.. code-block:: bash

   python -m scrapy version -v

إعدادات المشروع والبيئة
------------------------

يحتوي ``scrapy.cfg`` الذي ينشئه ``startproject`` عادةً على اسم وحدة
الإعدادات:

.. code-block:: ini

   [settings]
   default = quotes_project.settings

ولا ينبغي وضع كلمات المرور أو مفاتيح API داخل هذا الملف. هذه المتغيرات
العامة مرتبطة باكتشاف المشروع:

.. list-table::
   :header-rows: 1
   :widths: 30 20 50

   * - المتغير
     - النوع
     - الأثر والمثال
   * - ``SCRAPY_SETTINGS_MODULE``
     - اسم وحدة Python
     - يحدد وحدة الإعدادات، مثل ``quotes_project.settings``.
   * - ``SCRAPY_PROJECT``
     - اسم مستعار
     - يختار مشروعًا غير ``default`` عندما يحتوي ``scrapy.cfg`` على أكثر من وحدة إعدادات.
   * - ``SCRAPY_PYTHON_SHELL``
     - اسم غلاف
     - يحدد الغلاف التفاعلي المفضل عند توفره، مثل ``python``.

هذه ليست أسرارًا بحد ذاتها، لكنها قد تشير إلى ملفات إعدادات تحتوي بيانات
حساسة؛ احتفظ بالأسرار في مدير أسرار أو ملف محلي مستبعد من Git، ولا تطبع
قيمها في السجلات.

الاعتماديات والإضافات الاختيارية
================================

يعرّف ``pyproject.toml`` الاعتماديات الأساسية مثل Twisted وlxml وparsel
و w3lib وcryptography وpyOpenSSL، كما يعرّف إضافات تثبت مكونات اختيارية
عند الحاجة [6]_. لا تثبت كل الإضافات دون سبب؛ اختر فقط ما يطابق ميزة
ستستخدمها.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - الإضافة
     - الميزة
   * - ``bpython``
     - غلاف Bpython.
   * - ``gcs``
     - Google Cloud Storage لتصدير الملفات وخطوط الوسائط.
   * - ``httpx``
     - معالج HTTPX مع HTTP/2 ودعم SOCKS.
   * - ``images``
     - خط معالجة الصور.
   * - ``ipython``
     - غلاف IPython.
   * - ``ptpython``
     - غلاف ptpython.
   * - ``robotparser``
     - محلل robots.txt بديل.
   * - ``s3``
     - تخزين Amazon S3 للتصدير والوسائط والتنزيلات.
   * - ``twisted-http2``
     - دعم HTTP/2 عبر Twisted.
   * - ``uvloop``
     - حلقة أحداث uvloop في الأنظمة المدعومة.
   * - ``zstd``
     - فك ضغط استجابات Zstandard.

مثال تثبيت ميزتين فقط:

.. code-block:: bash

   python -m pip install -e '.[s3,images]'

تثبيت ``s3`` لا يمنحك حساب AWS ولا ينشئ صلاحياته؛ ستظل بحاجة إلى إعداد
اعتماديات AWS وفق بيئتك، ويجب عدم وضع المفاتيح في المستودع. وبالمثل، اختيار
``gcs`` أو ``httpx`` لا يعني أن التكامل سيعمل دون إعداد الخدمة أو الشبكة
المطلوبة.

التطوير والاختبار
=================

للتطوير من المصدر استخدم التثبيت التحريري داخل ``.venv`` كما في قسم
التثبيت. يعرّف المستودع اعتماديات الاختبار وبيئاتها في ``tox.ini``، ويُستخدم
tox لتشغيل مصفوفة التحقق التي تشمل Python وmypy وpylint والتوثيق واختبارات
الوحدات [7]_.

للفحص السريع بعد تثبيت اعتماديات الاختبار الأساسية:

.. code-block:: bash

   python -m pip install pytest pytest-cov pytest-twisted
   python -m pytest -q tests/test_command_version.py tests/test_command_startproject.py

ولتشغيل بيئة Python 3.12 المعرفة في إعدادات ``tox.ini``:

.. code-block:: bash

   python -m pip install tox
   tox -e py312

يتطلب المسار الكامل أن تكون نسخة Python المطلوبة والأدوات التي يثبتها tox
متاحة. إذا أردت اختبار التغيير في أمر واحد، ابدأ بالاختبار المقابل له بدل
تشغيل كامل المصفوفة.

اختيار نوع العنكبوت المناسب
============================

يوفر Scrapy أكثر من طريقة لبناء العنكبوت [25]_. ابدأ بـ ``scrapy.Spider`` عندما
تحتاج إلى تحكم كامل في الطلبات والمحددات، واستخدم النوع المتخصص عندما يطابق
شكل الموقع أو مصدر البيانات.

.. list-table::
   :header-rows: 1
   :widths: 24 76

   * - النوع
     - متى يُستخدم؟
   * - ``scrapy.Spider``
     - المواقع ذات التدفق المخصص، أو عندما تريد التحكم يدويًا في ``start()`` و``parse()`` وطلبات المتابعة.
   * - ``CrawlSpider``
     - المواقع التقليدية التي يمكن وصف روابطها بقواعد ``Rule`` و``LinkExtractor``، مثل المدونات والمتاجر.
   * - ``SitemapSpider``
     - المواقع التي تنشر Sitemap؛ غالبًا يكون أسرع وأوضح من اكتشاف كل الروابط داخل الصفحات.
   * - ``XMLFeedSpider`` و``CSVFeedSpider``
     - مصادر XML أو CSV التي تمثل البيانات نفسها بدل صفحات HTML.
   * - ``scrapy runspider``
     - تجربة ملف عنكبوت مستقل دون إنشاء مشروع كامل.

في ``CrawlSpider`` تحدد ``Rule`` منطقة الروابط ونمطها وcallback الخاص بها.
أما ``LinkExtractor`` فيدعم ``allow`` و``deny`` وتقييد النطاقات ومناطق CSS أو
XPath وتصفية نص الرابط ومنع التكرار [9]_. لا تستخدم ``CrawlSpider`` إذا كانت
عملية الانتقال تعتمد على حالة معقدة أو على API متسلسل؛ في هذه الحالة يكون
العنكبوت الأساسي أوضح وأسهل في الاختبار.

أنماط استخراج البيانات
======================

محددات CSS مناسبة للاختيارات الشائعة مثل ``.price`` و``article.product``،
بينما تكون XPath مفيدة عند الاعتماد على البنية أو النص أو شروط أكثر تعقيدًا.
تُبنى المحددات فوق parsel وlxml، ويمكن اختبارها قبل تشغيل الزحف:

.. code-block:: pycon

   >>> response.css("article.product h1::text").get(default="")
   'Example product'
   >>> response.css("a::attr(href)").getall()
   ['/page/2/', '/product/1/']
   >>> response.xpath("//article[contains(@class, 'product')]//text()").getall()
   ['Example product', '...']

تذكّر أن ``get()`` يعيد قيمة واحدة أو ``None``، وأن ``getall()`` يعيد قائمة.
وعند تداخل محددات XPath استخدم ``.//`` ليكون المسار نسبيًا إلى العنصر
الحالي؛ أما ``//`` فقد يبحث في المستند كله. يمكن استخدام ``::text`` و
``::attr(name)`` مع CSS، و``.attrib`` عندما تريد قراءة خصائص العنصر مباشرة
[10]_.

للنصوص غير المنتظمة يمكن استعمال ``re()`` و``re_first()``، لكن لا تستخدم
التعبيرات المنتظمة بدل محلل HTML كامل عندما تكون البنية متاحة. وإذا كانت
الاستجابة JSON فاستخدم ``response.json()`` ثم تعامل مع القاموس الناتج، ويمكن
تمرير HTML الموجود داخل JSON إلى ``Selector``.

النماذج والعناصر وخطوط المعالجة
===============================

يمكن للعنكبوت أن ينتج قاموسًا عاديًا، أو ``scrapy.Item``، أو dataclass، أو
attrs object، أو Pydantic model. استخدم ``scrapy.Item`` عندما تريد حقولًا
معلنة تمنع أخطاء الأسماء، واستخدم Pydantic عندما تحتاج إلى تحقق من الأنواع
وقت التشغيل. ويُفضَّل أن تستخدم المكونات المستقبلة لـ ``ItemAdapter`` حتى
تعمل مع كل أنواع العناصر [11]_.

.. code-block:: python

   import scrapy


   class Product(scrapy.Item):
       name = scrapy.Field()
       price = scrapy.Field()
       url = scrapy.Field()


   class ProductsSpider(scrapy.Spider):
       name = "products"
       start_urls = ["https://example.com/products"]

       def parse(self, response):
           for product in response.css("article.product"):
               yield Product(
                   name=product.css("h2::text").get(default="").strip(),
                   price=product.css(".price::text").get(),
                   url=response.url,
               )

بعد إنتاج العنصر، يمكن أن يمر في Item Pipeline لتنظيفه والتحقق منه وإزالة
المكرر أو تخزينه. يجب أن يعيد ``process_item`` العنصر، أو يرفع
``DropItem`` إذا كان يجب إسقاطه. ترتيب أرقام ``ITEM_PIPELINES`` من الأصغر
إلى الأكبر هو ترتيب التنفيذ:

.. code-block:: python

   from itemadapter import ItemAdapter
   from scrapy.exceptions import DropItem


   class ValidateProductPipeline:
       def process_item(self, item):
           adapter = ItemAdapter(item)
           if not adapter.get("name") or not adapter.get("price"):
               raise DropItem("Product is missing name or price")
           return item


   ITEM_PIPELINES = {
       "myproject.pipelines.ValidateProductPipeline": 300,
   }

لا يكفي وضع اسم pipeline في ملف Python؛ يجب تفعيله في ``ITEM_PIPELINES``.
وعند الشك، ابحث في سجل التشغيل عن قائمة ``Enabled item pipelines`` [12]_.

الطلبات والاستجابات وإدارة الأخطاء
==================================

يمثل ``Request`` طلب HTTP، ويمثل ``Response`` النتيجة التي يعيدها المنزّل.
يمكن تحديد method وheaders وbody وcookies وpriority وcallback وerrback و
``cb_kwargs`` حسب الحاجة:

.. code-block:: python

   import scrapy


   class ApiSpider(scrapy.Spider):
       name = "api"

       async def start(self):
           yield scrapy.Request(
               "https://api.example.com/products",
               headers={"Accept": "application/json"},
               callback=self.parse_api,
               errback=self.handle_error,
               cb_kwargs={"source": "catalog"},
           )

       def parse_api(self, response, source):
           data = response.json()
           for product in data.get("items", []):
               yield {"source": source, "name": product.get("name")}

       def handle_error(self, failure):
           self.logger.error("Request failed: %r", failure)

استخدم ``cb_kwargs`` لتمرير بيانات التطبيق إلى callback. لا تنسخ ``meta``
بالكامل إلى طلب لاحق دون سبب، لأن Scrapy قد يضع فيه بيانات داخلية مثل عداد
إعادة المحاولة. استخدم ``errback`` للتعامل مع أخطاء DNS والمهلة والاستجابات
غير الناجحة، ويمكن فحص ``failure`` لمعرفة نوع الخطأ [13]_.

عند إرسال نموذج HTML استخدم ``FormRequest`` أو ``FormRequest.from_response``؛
وعند توفر طلب ناجح في أدوات المطور يمكنك استخدام ``Request.from_curl()``
لإعادة إنتاجه. مرر cookies عبر معامل ``cookies`` بدل كتابة رأس ``Cookie``
يدويًا إذا كنت تريد أن تديرها ``CookiesMiddleware``.

التصدير المتقدم وتخزين النتائج
==============================

بالإضافة إلى خيارات CLI، يمكن تعريف أكثر من feed مع إعدادات مختلفة داخل
``settings.py``. الصيغ المضمنة هي JSON وJSON Lines وCSV وXML وPickle وMarshal؛
أما التخزين فيمكن أن يكون على نظام الملفات أو stdout أو FTP أو S3 أو GCS
بحسب الاعتماديات المتاحة [14]_.

.. code-block:: python

   FEEDS = {
       "exports/products-%(time)s.jsonl": {
           "format": "jsonlines",
           "encoding": "utf-8",
           "overwrite": False,
           "indent": 0,
       },
       "exports/products.csv": {
           "format": "csv",
           "fields": ["name", "price", "url"],
           "overwrite": True,
       },
   }

يدعم URI الخاص بالتصدير placeholders مثل ``%(time)s`` و``%(name)s``، كما
يدعم تقسيم الملف الكبير باستخدام ``FEED_EXPORT_BATCH_ITEM_COUNT`` مع
``%(batch_id)d`` أو ``%(batch_time)s`` في اسم الملف. استخدم JSON Lines
للملفات الكبيرة أو للتشغيل المتكرر؛ فهو يسمح بمعالجة كل سجل كسطر مستقل.
ويمكن إضافة post-processing مثل gzip أو lzma، أو كتابة exporter مخصص عند
الحاجة إلى صيغة غير مدعومة.

الإعدادات العملية وملفات التعريف
================================

تُقرأ إعدادات Scrapy من عدة مستويات. إعدادات سطر الأوامر عبر ``-s`` لها
الأولوية الأعلى، ثم إعدادات العنكبوت أو الإضافة أو المشروع بحسب نوعها، ثم
الإعدادات الافتراضية العامة. استخدم ``scrapy settings --get NAME`` و
``scrapy settings --getall`` لمعرفة القيمة الفعلية بدل التخمين [15]_.

.. list-table::
   :header-rows: 1
   :widths: 28 37 35

   * - الهدف
     - إعدادات شائعة
     - ملاحظات
   * - تهذيب الموقع
     - ``ROBOTSTXT_OBEY``, ``DOWNLOAD_DELAY``, ``CONCURRENT_REQUESTS_PER_DOMAIN``
     - ابدأ بمعدل محافظ واحترم شروط الموقع. Scrapy لا يحوّل ``Crawl-delay`` تلقائيًا إلى إعدادات.
   * - التزامن
     - ``CONCURRENT_REQUESTS``, ``CONCURRENT_REQUESTS_PER_DOMAIN``, ``DOWNLOAD_SLOTS``
     - ارفعها تدريجيًا مع مراقبة 429 و503 والمهلات، لا لمجرد زيادة الرقم.
   * - التهدئة التلقائية
     - ``AUTOTHROTTLE_ENABLED``, ``AUTOTHROTTLE_START_DELAY``, ``AUTOTHROTTLE_MAX_DELAY``, ``AUTOTHROTTLE_TARGET_CONCURRENCY``
     - تجعل التأخير يتكيف مع latency وتحترم حدود التزامن.
   * - هوية الطلب
     - ``USER_AGENT``, ``DEFAULT_REQUEST_HEADERS``, ``COOKIES_ENABLED``
     - غيّرها عند الحاجة وبطريقة صادقة؛ لا تستخدمها لتجاوز ضوابط الموقع.
   * - الإعادة والمهلة
     - ``RETRY_ENABLED``, ``RETRY_TIMES``, ``DOWNLOAD_TIMEOUT``
     - اضبطها حسب طبيعة الشبكة ونوع الأخطاء، ولا تعيد طلبات غير قابلة للإصلاح بلا حدود.
   * - التخزين المؤقت أثناء التطوير
     - ``HTTPCACHE_ENABLED``, ``HTTPCACHE_DIR``, ``HTTPCACHE_EXPIRATION_SECS``
     - يوفر الوقت ويجعل إعادة التجارب أقرب إلى وضع offline.
   * - إيقاف آمن
     - ``CLOSESPIDER_TIMEOUT``, ``CLOSESPIDER_ITEMCOUNT``, ``CLOSESPIDER_PAGECOUNT``, ``CLOSESPIDER_ERRORCOUNT``
     - يضع حدودًا تمنع تشغيلًا غير مقصود أو طويلًا.
   * - سجل التشغيل
     - ``LOG_LEVEL``, ``LOG_FILE``, ``LOG_FORMAT``
     - استخدم ``INFO`` أو ``DEBUG`` أثناء التشخيص، وملفًا منفصلًا في التشغيل الطويل.
   * - استئناف الزحف
     - ``JOBDIR``
     - يحفظ الطلبات والطلبات التي تمت زيارتها وحالة العنكبوت؛ استخدم مجلدًا مستقلًا لكل job.

مثال إعداد محافظ للتطوير، وليس قيمة عامة مناسبة لكل موقع:

.. code-block:: python

   ROBOTSTXT_OBEY = True
   DOWNLOAD_DELAY = 1.0
   CONCURRENT_REQUESTS_PER_DOMAIN = 1
   AUTOTHROTTLE_ENABLED = True
   AUTOTHROTTLE_START_DELAY = 1.0
   AUTOTHROTTLE_MAX_DELAY = 30.0
   HTTPCACHE_ENABLED = True
   LOG_LEVEL = "INFO"

الوسطاء والإضافات والإشارات
===========================

استخدم Downloader Middleware لتعديل الطلب قبل التنزيل، أو الاستجابة بعده،
أو معالجة proxy وheaders وretry وcache وrobots.txt. يفعل ذلك عبر
``DOWNLOADER_MIDDLEWARES``؛ تُستدعى ``process_request`` بترتيب تصاعدي،
وتُستدعى معالجة الاستجابة بترتيب عكسي. لتعطيل middleware مدمج، ضع مساره
بقيمة ``None`` [16]_.

.. code-block:: python

   DOWNLOADER_MIDDLEWARES = {
       "myproject.middlewares.AddRequestIdMiddleware": 543,
       "scrapy.downloadermiddlewares.useragent.UserAgentMiddleware": None,
   }

تستخدم Spider Middleware لمعالجة مخرجات العنكبوت ومدخلاته، بينما تستخدم
Extensions للمراقبة أو الإيقاف أو التكامل، وتستخدم Add-ons لإدارة مكونات
الإطار بطريقة قابلة للتركيب. يمكن ربط المكونات بإشارات مثل
``spider_opened`` و``spider_closed`` و``item_scraped`` و``item_dropped`` و
``spider_error`` و``engine_started`` عبر ``from_crawler()``. لا تعتمد على
ترتيب handlers للإشارات، لأنه غير مضمون [17]_.

راقب الامتدادات المضمنة التالية:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - الامتداد
     - الاستخدام
   * - ``LogStats`` و``CoreStats``
     - تسجيل عدد الصفحات والعناصر والسرعة وسبب الإغلاق.
   * - ``CloseSpider``
     - الإغلاق عند الوصول إلى حد وقت أو عناصر أو صفحات أو أخطاء.
   * - ``SpiderState``
     - حفظ ``spider.state`` مع ``JOBDIR`` بين التشغيلات.
   * - ``MemoryUsage`` و``MemoryDebugger``
     - مراقبة الذاكرة واكتشاف بعض المشكلات.
   * - ``PeriodicLog``
     - إخراج الإحصاءات بصورة دورية، بما فيها JSON عند إعدادها.
   * - ``TelnetConsole``
     - فحص المحرك أثناء التشغيل؛ لا تعرضه على شبكة عامة.

الملفات والصور
==============

استخدم ``FilesPipeline`` عندما يخرج العنصر قائمة في ``file_urls``، واستخدم
``ImagesPipeline`` عندما يخرج قائمة في ``image_urls``. بعد التنزيل تُملأ
حقول ``files`` أو ``images`` بمسارات الملفات وحالتها وchecksum. يدعم
ImagesPipeline تحويل الصور وإنشاء thumbnails والتحقق من الحد الأدنى للأبعاد
[18]_.

.. code-block:: python

   ITEM_PIPELINES = {
       "scrapy.pipelines.files.FilesPipeline": 1,
   }
   FILES_STORE = "downloads"


   class DocumentSpider(scrapy.Spider):
       name = "documents"
       start_urls = ["https://example.com/documents"]

       def parse(self, response):
           yield {
               "title": response.css("h1::text").get(),
               "file_urls": response.css("a.download::attr(href)").getall(),
           }

يمكن تخزين الوسائط محليًا أو عبر FTP أو S3 أو GCS. لا تضع بيانات الاعتماد
داخل URI في ملفات committed، ولا تنس أن pipeline يستخدم Downloader Middleware
أثناء تنزيل الوسائط، لذلك تؤثر إعدادات proxy وretry وheaders فيه أيضًا.

التخزين المؤقت والاستئناف
=========================

أثناء التطوير فعّل ``HTTPCACHE_ENABLED`` حتى لا تعيد تنزيل الاستجابات نفسها
في كل تجربة. في الزحف الطويل أو المتقطع استخدم ``JOBDIR``:

.. code-block:: bash

   scrapy crawl products -s JOBDIR=crawls/products-1

أوقف العملية إيقافًا نظيفًا، ثم نفذ الأمر نفسه لاستئنافها. يجب ألا تشارك
مجلد job بين عنكبوتين أو تشغيلين مختلفين، ويجب حمايته مثل مصدر المشروع
لأنه يحتوي حالة داخلية وقد يستخدم pickle [19]_.

المحتوى الديناميكي وJavaScript
===============================

عندما تظهر البيانات في المتصفح ولا تظهر في استجابة Scrapy، لا تبدأ مباشرة
بإضافة متصفح آلي. افتح Network panel في أدوات المطور وحدد طلب API الذي يعيد
البيانات، ثم أعد إنتاجه باستخدام ``Request`` أو ``response.json()`` أو
``Request.from_curl()``. ويمكن حفظ الاستجابة كما يراها Scrapy هكذا:

.. code-block:: bash

   scrapy fetch --nolog https://example.com > response.html

إذا كانت البيانات داخل JavaScript ثابتًا، استخرج النص وحلله كـ JSON عند
إمكان ذلك. استخدم headless browser فقط عندما لا يمكن إعادة إنتاج الطلبات؛
وعند الحاجة إلى تكامل فعلي مع Scrapy، راجع ``scrapy-playwright`` بدل تجاوز
معظم مكونات Scrapy باستعمال Playwright الخام [20]_.

تشغيل Scrapy من Python
======================

يمكن تشغيل العناكب من سكربت بدل ``scrapy crawl``. استخدم
``AsyncCrawlerProcess`` في البرامج الحديثة التي تعتمد على coroutines، أو
``CrawlerProcess`` مع Deferreds. وإذا كانت لديك حلقة Twisted أو asyncio
موجودة أصلًا، فاستخدم ``AsyncCrawlerRunner`` أو ``CrawlerRunner`` حتى لا
يحاول Scrapy التحكم بحلقة التطبيق المضيف [21]_.

.. code-block:: python

   import scrapy
   from scrapy.crawler import AsyncCrawlerProcess


   class ProductSpider(scrapy.Spider):
       name = "products"
       start_urls = ["https://example.com/products"]

       def parse(self, response):
           yield {"title": response.css("h1::text").get()}


   process = AsyncCrawlerProcess(
       settings={"FEEDS": {"items.jsonl": {"format": "jsonlines"}}}
   )
   process.crawl(ProductSpider)
   process.start()

المراقبة وتحسين الأداء
======================

لا ترفع ``CONCURRENT_REQUESTS`` قبل معرفة عنق الزجاجة. يعرض ``LogStats``
معدل الصفحات والعناصر، وتعرض إحصاءات ``crawler.stats`` أعداد الاستجابات
والإعادات والأخطاء والـ cache وسبب الإغلاق. ويمكن لـ Telnet Console عرض
حالة scheduler وdownloader أثناء التشغيل، لكن يجب حمايتها وعدم تعريضها
لشبكة عامة [22]_.

استخدم القياس بهذه الطريقة:

.. list-table::
   :header-rows: 1
   :widths: 32 68

   * - المؤشر
     - التفسير المحتمل
   * - downloader ممتلئ
     - عنق الزجاجة في الشبكة أو الموقع المستهدف.
   * - scheduler يحتوي طلبات كثيرة
     - ينتج العنكبوت طلبات أسرع من قدرة التنزيل، وقد ترتفع الذاكرة.
   * - downloader وscheduler شبه فارغين
     - callback لا ينتج طلبات بالسرعة الكافية.
   * - ``needs_backout()`` أو active size مرتفع
     - callbacks أو Item Pipelines أبطأ من وصول الاستجابات.
   * - CPU عند نواة واحدة
     - parsing أو pipelines قد تكون CPU-bound؛ قِس قبل تغيير التزامن.

في broad crawl الذي يستهدف نطاقات كثيرة، راقب DNS والذاكرة وthread pool،
واستخدم sitemap أو API أو bulk export متى توفر. رفع السرعة فوق قدرة الموقع
قد يؤدي إلى 429 أو 503 أو حظر، فيصبح الزحف أبطأ بدل أن يكون أسرع [23]_.

النشر والتشغيل المستمر
======================

التشغيل المحلي مناسب للتطوير. للتشغيل الطويل أو الدوري يمكن استخدام
Scrapyd، وهو خادم مفتوح المصدر بواجهة HTTP لتشغيل العناكب ومراقبتها، أو
Zyte Scrapy Cloud كخدمة مستضافة. يستخدم Scrapyd عادةً أداة
``scrapyd-deploy``، بينما يستخدم Zyte Scrapy Cloud أداة ``shub``. راجع
توثيق كل منصة قبل إعداد credentials أو schedules [24]_.

الأمان والامتثال التشغيلي
==========================

يستطيع Scrapy إرسال رؤوس HTTP وبيانات اعتماد وطلبات عبر بروكسيات أو خدمات
تخزين؛ لذلك يجب اعتبار أي قيمة مثل كلمة مرور HTTP أو بيانات FTP أو مفاتيح
S3 أو رموز الجلسة سرية. ضعها في متغيرات البيئة أو مدير أسرار أو إعدادات
محلية مستبعدة من Git، وتحقق من أن السجل لا يطبع رؤوس ``Authorization`` أو
عناوين تحتوي اسم مستخدم وكلمة مرور. لا تضع مفاتيح حقيقية في الأمثلة أو
الاختبارات أو Issues.

احترم شروط استخدام الموقع وسياسة ``robots.txt`` ومعدلات الطلب المناسبة،
ولا تجمع بيانات شخصية أو محمية إلا إذا كان لديك أساس مشروع وصلاحية واضحة.
استخدم ``DOWNLOAD_DELAY`` أو حدود التزامن وAutoThrottle عند ملاءمة ذلك،
واختبر أولًا على موقع تملكه أو على موقع التدريب المستخدم في الأمثلة. هذا
الدليل يشرح تشغيل الإطار ولا يمنح إذنًا للوصول إلى أي موقع.

وفق ``SECURITY.md``، الإصدار المدعوم في هذا المستودع هو فرع ``2.17.x``،
ويجب إرسال بلاغات الثغرات عبر `نموذج GitHub Security Advisory`_ بدل نشر
تفاصيل الثغرة علنًا [8]_.

.. _نموذج GitHub Security Advisory: https://github.com/scrapy/scrapy/security/advisories/new

استكشاف الأخطاء
===============

.. list-table::
   :header-rows: 1
   :widths: 25 35 40

   * - العرض
     - السبب المرجح
     - الإجراء
   * - ``scrapy: command not found``
     - البيئة الافتراضية غير مفعلة أو لم يثبت المشروع.
     - نفّذ ``. .venv/bin/activate`` ثم ``python -m pip install -e .``، وتحقق من ``which scrapy``.
   * - فشل بناء ``lxml`` أو ``cryptography``
     - غياب حزم التطوير أو المترجم.
     - طبّق حزم Ubuntu المذكورة في قسم التثبيت، أو استخدم Conda، أو ثبّت أدوات البناء المناسبة [3]_.
   * - ``No active project`` عند ``crawl``
     - التنفيذ خارج مجلد يحتوي ``scrapy.cfg``.
     - انتقل إلى جذر مشروع الزحف، أو استخدم ``scrapy runspider path/to/spider.py`` للملف المستقل.
   * - لا يظهر العنكبوت في ``scrapy list``
     - مسار الملف أو اسم الفئة أو الوراثة غير صحيح.
     - ضع الملف تحت ``PROJECT/spiders/``، واجعل الفئة ترث من ``scrapy.Spider`` وتملك ``name`` فريدًا.
   * - الناتج فارغ
     - المحدد لا يطابق HTML، أو المحتوى ديناميكي، أو الاستجابة غير ناجحة.
     - افحص ``scrapy shell`` و``response.status`` و``response.text`` ثم عدّل CSS/XPath.
   * - إضافة ``-o`` إلى JSON أفسدت الملف
     - الإضافة إلى JSON تقليدي قد تنتج أكثر من قيمة JSON متجاورة.
     - استخدم ``-O`` للاستبدال، أو استخدم JSON Lines بامتداد ``.jsonl`` مع ``-o`` [4]_.
   * - خطأ ``OP_NO_TLSv1_1``
     - عدم توافق إصدار Twisted مع pyOpenSSL.
     - أعد تثبيت Twisted مع إضافة TLS: ``python -m pip install 'Twisted[tls]'`` [3]_.
   * - يفشل الطلب رغم نجاح المتصفح
     - الموقع يتطلب JavaScript أو جلسة أو رؤوسًا أو يحظر المعدل.
     - افحص الاستجابة الخام، خفّض معدل الطلب، وأضف المعالجة اللازمة دون تجاوز ضوابط الموقع أو شروطه.

تنظيف البيئة وإعادة الضبط
==========================

لإيقاف البيئة الافتراضية نفّذ:

.. code-block:: bash

   deactivate

لحذف البيئة والملفات الناتجة محليًا من مشروع الزحف، تحقق من المسار أولًا
ثم نفّذ:

.. code-block:: bash

   rm -rf .venv
   rm -f quotes.json quotes.jsonl

لا تنفذ أمر الحذف إذا لم تكن داخل المجلد الصحيح. أما في مستودع Scrapy
نفسه، فاحذف فقط ملفات البناء أو البيئات التي أنشأتها أنت، ولا تحذف
``scrapy/`` أو ``tests/`` أو ``docs/``.

المراجع
-------

.. [1] `Scrapy at a glance <https://docs.scrapy.org/en/latest/intro/overview.html>`_.
.. [2] `Scrapy architecture overview <https://docs.scrapy.org/en/latest/topics/architecture.html>`_.
.. [3] `Scrapy installation guide <https://docs.scrapy.org/en/latest/intro/install.html>`_.
.. [4] `Scrapy tutorial <https://docs.scrapy.org/en/latest/intro/tutorial.html>`_.
.. [5] `Scrapy command line tool <https://docs.scrapy.org/en/latest/topics/commands.html>`_.
.. [6] `Repository pyproject.toml <https://github.com/ysrg2003/scrapy/blob/master/pyproject.toml>`_.
.. [7] `Repository tox.ini <https://github.com/ysrg2003/scrapy/blob/master/tox.ini>`_.
.. [8] `Repository security policy <https://github.com/ysrg2003/scrapy/blob/master/SECURITY.md>`_.
.. [9] `Link Extractors <https://docs.scrapy.org/en/latest/topics/link-extractors.html>`_.
.. [10] `Selectors <https://docs.scrapy.org/en/latest/topics/selectors.html>`_.
.. [11] `Items <https://docs.scrapy.org/en/latest/topics/items.html>`_.
.. [12] `Item Pipeline <https://docs.scrapy.org/en/latest/topics/item-pipeline.html>`_.
.. [13] `Requests and Responses <https://docs.scrapy.org/en/latest/topics/request-response.html>`_.
.. [14] `Feed Exports <https://docs.scrapy.org/en/latest/topics/feed-exports.html>`_.
.. [15] `Settings <https://docs.scrapy.org/en/latest/topics/settings.html>`_.
.. [16] `Downloader Middleware <https://docs.scrapy.org/en/latest/topics/downloader-middleware.html>`_.
.. [17] `Signals <https://docs.scrapy.org/en/latest/topics/signals.html>`_.
.. [18] `Downloading and processing files and images <https://docs.scrapy.org/en/latest/topics/media-pipeline.html>`_.
.. [19] `Jobs: pausing and resuming crawls <https://docs.scrapy.org/en/latest/topics/jobs.html>`_.
.. [20] `Selecting dynamically-loaded content <https://docs.scrapy.org/en/latest/topics/dynamic-content.html>`_.
.. [21] `Common Practices <https://docs.scrapy.org/en/latest/topics/practices.html>`_.
.. [22] `Stats Collection <https://docs.scrapy.org/en/latest/topics/stats.html>`_.
.. [23] `Optimization <https://docs.scrapy.org/en/latest/topics/optimize.html>`_.
.. [24] `Deploying Spiders <https://docs.scrapy.org/en/latest/topics/deploy.html>`_.
.. [25] `Spiders <https://docs.scrapy.org/en/latest/topics/spiders.html>`_.

Scrapy_ هو إطار لاستخلاص البيانات من الويب، وهو متعدد المنصات ويتطلب
Python 3.10 أو أحدث. تتم صيانته بواسطة `Zyte <https://www.zyte.com/>`_
والعديد من `المساهمين <https://github.com/scrapy/scrapy/graphs/contributors>`_.
للتثبيت المباشر خارج نسخة المصدر:

.. code-block:: bash

   pip install scrapy

للمساهمة في المشروع، راجع `دليل المساهمة <https://docs.scrapy.org/en/master/contributing.html>`_.
