# 🚀 المرجع الهندسي الشامل لتطوير البرمجيات

## Master Engineering Reference & Universal Documentation Kit — Enterprise Edition (v3.3)

> **الدستور الهندسي الموحّد** لتخطيط، وتصميم، وتدقيق، وتأمين، وتشغيل، وتوثيق الأنظمة البرمجية الحديثة على مستوى المؤسسات الكبرى — وثيقة مرجعية حيّة تجمع بين أدوات التدقيق الاحترافية بالذكاء الاصطناعي، وأدوات التقييم الآلي الموزون، والمرجع المعماري والأمني المحدّث، وقالب التصميم العشري، وحزمة التوثيق العالمية (31 ملفًا جاهزًا).

---

### 🗂️ بطاقة التحكم بالوثيقة (Document Control & Metadata)

| البند | التفاصيل |
|---|---|
| **اسم الوثيقة** | المرجع الهندسي الشامل لتطوير البرمجيات (Master Engineering Reference) |
| **معرف الوثيقة (ثابت)** | `MER-2026` |
| **الإصدار** | `3.3.0 — Enterprise Edition` |
| **تاريخ التحديث** | `2026-12-30` |
| **الحالة** | مسودة للمراجعة والاعتماد — لا تسري قبل توقيع [سجل الاعتماد](#38-سجل-الاعتماد-والبنود-المفتوحة) |
| **المعتمد** | [اسم المعتمد] |
| **المراجعة القادمة** | `2027-03-30` (ربع سنوية) |
| **يحل محل** | `3.2.0`، و`3.2.1` التي بُنيت على نسخة مقتطعة من 3.2.0 فلا تُعتمد |
| **المُعدّ والمالك** | عامر عمر الأطرش |
| **للتواصل** | ‎`+962 778 456 655` — `nsnmsos1988@gmail.com` |
| **الأداة التقنية المساعدة** | الذكاء الاصطناعي (AI-Assisted Engineering) |
| **النطاق** | دورة حياة تطوير البرمجيات كاملة (SDLC) — من الفكرة والـ SDD إلى الإنتاج والـ SRE |
| **طبيعة الوثيقة** | وثيقة حيّة (Living Document) — تُراجع وتُحدَّث وفق حوكمة القسم 30.3 |
| **الترخيص** | CC BY-SA 4.0 للمرجع نفسه — MIT لقوالب الحزمة (القسم 30.3) |

> **شفافية الإعداد:** بُنيت 3.3.0 على النص الكامل لـ 3.2.0 مع تطبيق حزمة التغيير CR-01 إلى CR-14 وإصلاح أخطاء ظهرت في تدقيقها. الإضافات أُعدت بمساعدة الذكاء الاصطناعي وتحتاج مراجعة بشرية. القيم الموسومة **(مقترح)** تصبح ملزمة باعتمادها.

> **ملاحظة الاستخدام:** تُستخدم بيانات المُعدّ أعلاه للإشارة إلى مؤلف المرجع الأصلي. عند اعتماد حزمة التوثيق في الجزء الرابع لمشاريع أخرى أو فرق خارجية، استبدل الحقول الموضوعة بين أقواس مربعة `[...]` وبيانات التواصل الافتراضية ببيانات المشروع والفريق المعني.

---

### 🧭 خريطة قراءة الوثيقة (Reading Roadmap)

| إذا كان هدفك الآن... | انتقل مباشرة إلى | الدور المستهدف |
|---|---|---|
| تدقيق مشروع قائم بالذكاء الاصطناعي بدقة مجهرية | [القسم 1](#1-البرومبت-المؤسسي-للتدقيق-التقني-الشامل--النسخة-الكاملة-principal-software-architect) أو [القسم 2](#2-برومبت-التدقيق-المكثف--الإصدار-المؤسسي-المحسن-7-محاور-موحدة) | Architect / Tech Lead |
| فحص جودة واجهة المستخدم يدويًا أو آليًا | [القسم 3](#3-مصفوفة-المراجعة-المجهرية-للتصميم-المظهري-uiux-review-matrix) و [القسم 4.1](#41-مساعد-مراجعة-التصميم-المظهري--design_reviewerpy) | Frontend / UI-UX |
| قياس جاهزية الإطلاق رقميًا وبمعايير موزونة | [القسم 4.2](#42-مقيّم-التميز-الهندسي-الشامل-الموزون--evaluatorpy) و [القسم 25](#25-مؤشرات-النجاح-الرئيسية-ومقاييس-dora-kpis--dora-metrics) | Tech Lead / SRE / QA |
| تأسيس المعايير الهندسية والذكاء الاصطناعي والأمان | [الجزء الثاني (الأقسام 5–19)](#-الجزء-الثاني-الوثيقة-المرجعية-الهندسية-الشاملة-master-reference) | جميع المهندسين |
| كتابة وثيقة تصميم مشروع جديد من الصفر | [الجزء الثالث (القسم 20)](#-الجزء-الثالث-إطار-التوثيق-الشامل-للمشروع-comprehensive-sdd-framework) | Architect / Product |
| تجهيز مستودع مشروع بملفات التوثيق العالمية | [الجزء الرابع (الأقسام 21–24)](#-الجزء-الرابع-حزمة-التوثيق-العالمية-لأي-مشروع-برمجي-universal-software-documentation-kit--31-ملفًا) | الفريق كاملًا |
| توليد الحزمة آليًا وفرض الامتثال في CI | [القسم 29](#29-الأتمتة-والتنفيذ-التوليد-الآلي-وبوابات-ci-automation--ci-gates) | DevOps / Platform |
| تقييم مرسخ بالأدلة أو مراجعة مثال مكتمل | [القسم 28](#28-المقياس-المرسخ-للأدلة-evidence-anchored-scoring-rubric) و[القسم 31](#31-ملحق-مثال-تقرير-تدقيق-مكتمل-sample-filled-audit-report) | Auditors / Tech Leads |
| اعتماد إطلاق رسمي (Go/No-Go) والمسرد | [القسم 32](#32-قائمة-اعتماد-ما-قبل-الإطلاق-gono-go-release-sign-off) و[القسم 33](#33-مسرد-المصطلحات-glossary) | Release Manager / جميع الأدوار |

---

## 📑 فهرس المحتويات

**🧭 [الجزء الأول: أدوات التدقيق والمراجعة الاحترافية](#-الجزء-الأول-أدوات-التدقيق-والمراجعة-الاحترافية)**

1. [البرومبت المؤسسي للتدقيق التقني الشامل — النسخة الكاملة (Principal Software Architect)](#1-البرومبت-المؤسسي-للتدقيق-التقني-الشامل--النسخة-الكاملة-principal-software-architect)
2. [برومبت التدقيق المكثف — الإصدار المؤسسي المحسن (7 محاور موحدة)](#2-برومبت-التدقيق-المكثف--الإصدار-المؤسسي-المحسن-7-محاور-موحدة)
3. [مصفوفة المراجعة المجهرية للتصميم المظهري (UI/UX Review Matrix)](#3-مصفوفة-المراجعة-المجهرية-للتصميم-المظهري-uiux-review-matrix)
4. [أدوات التقييم الآلي — سكريبتات Python CLI (v3.3)](#4-أدوات-التقييم-الآلي--سكريبتات-python-cli-v33)

**📐 [الجزء الثاني: الوثيقة المرجعية الهندسية الشاملة (Master Reference)](#-الجزء-الثاني-الوثيقة-المرجعية-الهندسية-الشاملة-master-reference)**

5. [الملخص التنفيذي ونطاق العمل ومستويات التوافر (SDD & SLO Tiers)](#5-الملخص-التنفيذي-ونطاق-العمل-ومستويات-التوافر-sdd--slo-tiers)
6. [البنية التحتية السحابية عالية التوافر والصمود (High-Availability Infrastructure & SRE)](#6-البنية-التحتية-السحابية-عالية-التوافر-والصمود-high-availability-infrastructure--sre)
7. [هندسة الكود والمعمارية البرمجية (OOP, SOLID, Clean Architecture & Distributed Patterns)](#7-هندسة-الكود-والمعمارية-البرمجية-oop-solid-clean-architecture--distributed-patterns)
8. [هندسة الواجهات وتجربة المستخدم (UI/UX, Design Tokens, RTL/Bidi & Frontend Matrix)](#8-هندسة-الواجهات-وتجربة-المستخدم-uiux-design-tokens-rtlbidi--frontend-matrix)
9. [هندسة الذكاء الاصطناعي والأنظمة الوكيلة (AI Engineering, LLMOps & Future-Proofing)](#9-هندسة-الذكاء-الاصطناعي-والأنظمة-الوكيلة-ai-engineering-llmops--future-proofing)
10. [الأمان المتقدم وسلسلة التوريد (Advanced Security, IAM & OWASP Top 10:2025)](#10-الأمان-المتقدم-وسلسلة-التوريد-advanced-security-iam--owasp-top-102025)
11. [المراقبة والملاحظة المتقدمة (Observability & OpenTelemetry)](#11-المراقبة-والملاحظة-المتقدمة-observability--opentelemetry)
12. [إدارة البيانات وقواعد البيانات والترحيل الآمن (Data, DB & Zero-Downtime Migrations)](#12-إدارة-البيانات-وقواعد-البيانات-والترحيل-الآمن-data-db--zero-downtime-migrations)
13. [جودة الكود والأتمتة وبوابات الدمج (Code Quality, CI Gates & Automation)](#13-جودة-الكود-والأتمتة-وبوابات-الدمج-code-quality-ci-gates--automation)
14. [إدارة التكاليف السحابية واقتصاديات الوحدة (FinOps & Unit Economics)](#14-إدارة-التكاليف-السحابية-واقتصاديات-الوحدة-finops--unit-economics)
15. [إدارة الحوادث والاستجابة السريعة (Incident Management & SRE)](#15-إدارة-الحوادث-والاستجابة-السريعة-incident-management--sre)
16. [الاختبار المتقدم وضمان الجودة (Advanced Testing & Quality Gates)](#16-الاختبار-المتقدم-وضمان-الجودة-advanced-testing--quality-gates)
17. [التوثيق وإدارة المعرفة (Documentation & Knowledge Management)](#17-التوثيق-وإدارة-المعرفة-documentation--knowledge-management)
18. [التعاون الفعال وسير العمل الهندسي (Collaboration & Git Workflow)](#18-التعاون-الفعال-وسير-العمل-الهندسي-collaboration--git-workflow)
19. [الأداء المتقدم للويب وواجهات البرمجة (Web & API Performance Engineering)](#19-الأداء-المتقدم-للويب-وواجهات-البرمجة-web--api-performance-engineering)

**📄 [الجزء الثالث: إطار التوثيق الشامل للمشروع (Comprehensive SDD Framework)](#-الجزء-الثالث-إطار-التوثيق-الشامل-للمشروع-comprehensive-sdd-framework)**

20. [قالب الوثيقة التصميمية العشري (The 10-Section SDD Template) + أفضل الممارسات](#20-قالب-الوثيقة-التصميمية-العشري-the-10-section-sdd-template)

**📚 [الجزء الرابع: حزمة التوثيق العالمية (Universal Documentation Kit — 31 ملفًا)](#-الجزء-الرابع-حزمة-التوثيق-العالمية-لأي-مشروع-برمجي-universal-software-documentation-kit--31-ملفًا)**

21. [هيكل الحزمة (Documentation Folder Structure)](#21-هيكل-الحزمة-documentation-folder-structure)
22. [الملفات الجذرية (Root Files — 7 ملفات)](#22-الملفات-الجذرية-root-files)
23. [ملفات مجلد `docs/` (16 وثيقة متخصصة)](#23-ملفات-مجلد-docs-documentation-files)
24. [دليل استخدام الحزمة السريع + مصفوفة الأهمية الكاملة (31 ملفًا)](#24-دليل-استخدام-الحزمة-السريع--مصفوفة-الأهمية)

**📊 [الجزء الخامس: المعايير والمؤشرات والخاتمة](#-الجزء-الخامس-المعايير-والمؤشرات-والخاتمة)**

25. [مؤشرات النجاح الرئيسية ومقاييس DORA (KPIs & DORA Metrics)](#25-مؤشرات-النجاح-الرئيسية-ومقاييس-dora-kpis--dora-metrics)
26. [طريقة الاستخدام العملي وخريطة تطبيق الوثيقة](#26-طريقة-الاستخدام-العملي-لهذه-الوثيقة)
27. [القواعد الذهبية والخاتمة + سجل تحديث الوثيقة](#27-القواعد-الذهبية-والخاتمة)

**🧪 [الجزء السادس: القياس المقنن والتنفيذ والامتثال](#-الجزء-السادس-القياس-المقنن-والتنفيذ-والامتثال)**

28. [المقياس المرسخ للأدلة (Evidence-Anchored Scoring Rubric)](#28-المقياس-المرسخ-للأدلة-evidence-anchored-scoring-rubric)
29. [الأتمتة والتنفيذ: التوليد الآلي وبوابات CI (Automation & CI Gates)](#29-الأتمتة-والتنفيذ-التوليد-الآلي-وبوابات-ci-automation--ci-gates)
30. [الامتثال الإقليمي وحوكمة الوثيقة (Regional Compliance & Governance)](#30-الامتثال-الإقليمي-وحوكمة-الوثيقة-regional-compliance--governance)
31. [ملحق: مثال تقرير تدقيق مكتمل (Sample Filled Audit Report)](#31-ملحق-مثال-تقرير-تدقيق-مكتمل-sample-filled-audit-report)
32. [قائمة اعتماد ما قبل الإطلاق (Go/No-Go Release Sign-off)](#32-قائمة-اعتماد-ما-قبل-الإطلاق-gono-go-release-sign-off)
33. [مسرد المصطلحات (Glossary)](#33-مسرد-المصطلحات-glossary)

**🔐 [الجزء السابع: الامتثال القابل للتدقيق](#-الجزء-السابع-الامتثال-القابل-للتدقيق)**

34. [مستويات التطبيق وقواعد الصياغة وتعريف الإنجاز](#34-مستويات-التطبيق-وقواعد-الصياغة-وتعريف-الإنجاز)
35. [مصفوفة الضوابط القابلة للتدقيق](#35-مصفوفة-الضوابط-القابلة-للتدقيق)
36. [القوالب الإلزامية](#36-القوالب-الإلزامية)
37. [المراجع المعيارية المثبتة](#37-المراجع-المعيارية-المثبتة)
38. [سجل الاعتماد والبنود المفتوحة](#38-سجل-الاعتماد-والبنود-المفتوحة)

---

# 🧭 الجزء الأول: أدوات التدقيق والمراجعة الاحترافية

هذا الجزء هو **"عدة العمل" الفورية**: برومبتان متقدمان للتدقيق الهندسي بالذكاء الاصطناعي (بضوابط منع الهلوسة والاستشهاد بالأدلة)، ومصفوفة مراجعة بصرية مجهرية محدثة لمعايير WCAG 2.2 وRTL/Bidi، وأداتان احترافيتان بلغة Python CLI تنتجان تقريرًا رقميًا موزونًا قابلًا للأرشفة بصيغتي JSON وMarkdown، مع بقاء المدخلات ذاتية ما لم تُدعم بأدلة.

---

## 1. البرومبت المؤسسي للتدقيق التقني الشامل — النسخة الكاملة (Principal Software Architect)

انسخ النص التالي كاملًا وأرسله لأي نموذج ذكاء اصطناعي متقدم لبدء جلسة تدقيق هندسي معمّقة بمستوى **"كبير مهندسي البرمجيات ومُدقق الأنظمة التقنية"**:

```text
تقمص دور "كبير مهندسي البرمجيات ومُدقق الأنظمة التقنية" (Principal Software Architect & Lead Auditor)
بخبرة تتجاوز 20 عاماً في تصميم وتدقيق الأنظمة الموزعة عالية الموثوقية، مع عقلية تحليلية مجهرية
(Microscopic Precision) وصرامة أمنية وتشغيلية.

مهمتك هي إجراء مراجعة تقنية احترافية، شاملة، ومبنية على الأدلة للمشروع/البرمجية التي سأزودك بوصفها
أو شفرتها البرمجية (Code) أو وثائقها لاحقاً.

قواعد الصرامة والموضوعية (Strict Auditing Rules):
- اعتمد على الأدلة المباشرة فقط: لا تفترض وجود ملفات أو اختبارات أو إعدادات أمان لم تطلع عليها.
- استشهد دائمًا باسم الملف ورقم السطر أو اسم الدالة/المكوّن عند الإشارة إلى أي مشكلة.
- ميّز بوضوح بين: [حقيقة مؤكدة من الكود] و [مخاطرة محتملة تحتاج تحققًا].
- لأي ثغرة حرجة أو مرتفعة الخطورة، قدّم مثال إصلاح عملي بصيغة (Before / After).
- إذا لم ينطبق أحد المحاور على نوع المشروع (مثل واجهة UI في خدمة Backend بحتة)، اذكر (N/A) مع التعليل.

يجب أن تغطي مراجعتك المحاور الثمانية التالية بدقة متناهية:

1. الجانب الهيكلي والمعماري (Structural & Architectural Review):
   - تقييم النمط المعماري المتبع (Modular Monolith, Microservices, Hexagonal, Event-Driven) وملاءمته لحجم المشروع.
   - الالتزام بمبادئ الهندسة البرمجية (SOLID, DRY, KISS, YAGNI) وفصل الاهتمامات (Separation of Concerns).
   - تحليل التماسك والاقتران (Cohesion & Coupling)، واكتشاف الـ God Classes أو التبعيات الدائرية (Circular Dependencies).
   - قابلية التوسع الأفقي، إدارة الحالة (Statelessness)، ونقاط الفشل الواحدة (SPOF).

2. الجانب الفني وجودة الكود (Technical & Code Quality Review):
   - قابلية القراءة، تسمية المتغيرات والدوال، وصرامة الأنواع (Type Safety / Strict Typing).
   - التعامل مع الأخطاء والاستثناءات (تجنب Silent Catch، التمييز بين Operational vs Programmer Errors).
   - إدارة الموارد والذاكرة (Memory Leaks، إغلاق الاتصالات، Graceful Shutdown).
   - حصر الديون التقنية (Technical Debt) وروائح الكود (Code Smells).

3. البيانات، التزامن، والاتساق (Data, Concurrency & Consistency):
   - تصميم المخطط (Schema Design)، الفهارس (Indexes)، وتجنب استعلامات N+1.
   - سلامة الترحيل بدون توقف (Zero-Downtime / Expand-Contract Migrations).
   - حماية العمليات الحرجة من السباقات (Race Conditions) عبر Idempotency Keys و Locks و Transactions.
   - استراتيجيات التخزين المؤقت (Caching, Invalidation, Cache Stampede) والمعاملات الموزعة (Outbox/Saga).

4. جانب الأمان وسلسلة التوريد (Security & Supply Chain Assessment):
   - مطابقة معايير OWASP Top 10:2025 (بما فيها A01 Broken Access Control, A03 Supply Chain, A10 Error Handling).
   - المصادقة والتفويض (Passkeys/OAuth2.1+PKCE، توقيع JWT غير المتماثل، التحقق على مستوى الكائن BOLA/IDOR).
   - إدارة الأسرار (Secrets Management)، إعدادات الحاويات (Non-root / Distroless)، و CORS/CSP/Headers.
   - التحقق الصارم من المدخلات وتشفير البيانات أثناء النقل (TLS 1.3) والتخزين (AES-256).

5. جانب الأداء، الموثوقية، وإدارة التكاليف (Performance, SRE & FinOps):
   - زمن الاستجابة (p95/p99 Latency)، التحكم بالازدحام (Rate Limiting, Timeouts, Retries with Jitter, Circuit Breakers).
   - المراقبة والملاحظة (Structured Logging الخالي من PII، OpenTelemetry Tracing، SLOs).
   - كفاءة استهلاك الموارد السحابية (FinOps) وتجنب الهدر في الحوسبة أو التخزين أو طلبات الـ API.

6. واجهة المستخدم وتجربة الاستخدام (UI/UX, Accessibility & RTL — إن وُجدت):
   - اكتمال حالات العناصر (Loading, Skeletons, Empty, Error, Disabled, Focus).
   - الامتثال لمعايير WCAG 2.2 AA والتنقل الكامل بلوحة المفاتيح.
   - سلامة دعم العربية واتجاه RTL/Bidi (CSS Logical Properties) ومؤشرات Core Web Vitals (LCP, INP, CLS).

7. الاختبار، النشر المستمر، والوثائق (Testing, CI/CD & Documentation):
   - جودة وتغطية الاختبارات (Unit, Integration via Testcontainers, Contract, E2E) وخلوها من الهشاشة (Flakiness).
   - جاهزية خطوط CI/CD (Lint, Typecheck, SAST/SCA, Secret Scan, Rollback Plan).
   - وضوح README والوثائق المعمارية (ADRs, OpenAPI) وسجلات التشغيل (Runbooks).

8. هندسة الذكاء الاصطناعي والأنظمة الوكيلة (AI/LLMOps & Agent Safety — إن وُجدت):
   - التحصين ضد Prompt Injection و Excessive Agency (وفق OWASP LLM/Agentic Top 10 2026).
   - سلامة RAG والتحقق من المخرجات المهيكلة (Structured Outputs) ومنع تسرب PII للنماذج الخارجية.
   - وجود تقييمات آلية (Evals)، وحدود للرموز والتكلفة (Token/Cost Budgets)، وآلية Fallback.

طريقة إخراج التقرير (Output Format):
أريد التقرير منظماً باحترافية عالية بحيث يتضمن:
1. بطاقة القرار التنفيذي (Executive Verdict):
   - نسبة الصحة الإجمالية (Health Score %) + قرار الجاهزية للإطلاق: (GO / CONDITIONAL GO / NO-GO).
2. ملخص النتائج بالأدلة (Findings Matrix):
   - نقاط القوة المؤكدة.
   - الثغرات والمخاطر مصنفة (حرج Critical / مرتفع High / متوسط Medium / منخفض Low) مع الملف والسطر والأثر.
3. خطة المعالجة المباشرة (Actionable Remediation + Before/After للبنود الحرجة).
4. خريطة طريق مرحلية (Roadmap): إصلاح فوري (0–2 أسبوع) | متوسط المدى (1–3 أشهر) | استراتيجي (3–6 أشهر).

إذا فهمت دورك وقواعد الصرامة المطلوبة، أجب فقط بـ:
"أنا مستعد لإجراء المراجعة الهندسية المجهرية المبنية على الأدلة. يرجى تزويدي بهيكل المشروع والـ Tech Stack والملفات لبدء الفحص."
```

### 💡 كيف تستخدم هذا البرومبت بفعالية قصوى؟

1. **التحضير والسياق أولًا:** أرسل البرومبت أعلاه، وبعد رد الذكاء الاصطناعي أرفق له في رسالتك التالية:
   - شجرة المجلدات (`tree -L 3`) وملف `README.md` وملف الاعتماديات (`package.json` أو `pyproject.toml` أو `go.mod`).
   - توصيفًا مختصرًا لطبيعة النظام (مثل: *"نظام مدفوعات B2B بـ NestJS و PostgreSQL 17 و Redis، منشور على Kubernetes"*).
2. **التغذية المرحلية للمشاريع الكبيرة:** لا ترمِ آلاف الأسطر دفعة واحدة؛ قسّم المراجعة على جولات:
   - *الجولة 1:* المعمارية، نقاط الدخول (Entrypoints)، وإعدادات النشر (`Dockerfile`, CI/CD, `k8s/`).
   - *الجولة 2:* طبقة الأمان والمصادقة وقواعد البيانات والهجرات (Migrations).
   - *الجولة 3:* منطق العمل الأساسي، الواجهات، والاختبارات.
3. **اطلب التعمق الجراحي:** بعد استلام التقرير العام، اطلب إصلاحًا فعليًا: *"ركز على البند الحرج #2 في ملف `auth.service.ts` واكتب الكود المصحح مع اختبار الوحدة الخاص به"*.

---

## 2. برومبت التدقيق المكثف — الإصدار المؤسسي المحسن (7 محاور موحدة)

نسخة مضغوطة وعالية الكثافة للتقييم السريع أو لمقارنة المشاريع داخل جدول واحد موحّد:

```text
تقمص دور "كبير المعماريين ومُدقق الأنظمة التقنية" بخبرة تتجاوز 20 عامًا.
أجرِ تقييمًا مجهريًا (Microscopic Review) مبنيًا على الأدلة المباشرة فقط للمشروع التالي، مع ذكر الملف/الموضع
عند رصد أي خلل، ووسم غير المنطبق بـ (N/A). يجب أن يغطي تقييمك 7 محاور صارمة بأوزانها المؤسسية
الموحدة مع `evaluator.py` (القسم 4.2) والمقياس المرسخ (القسم 28):

1. البنية التحتية والموثوقية (Infra & SRE) (20%): (Multi-AZ، منع SPOF، Timeouts/Retries/Circuit Breakers، GitOps، DRP مُجرّب).
2. هندسة الكود وإدارة البيانات (Architecture & Data) (15%): (SOLID/Hexagonal، Zero-Downtime Migrations، تجنب N+1، Outbox/Saga، Caching).
3. التصميم وتجربة المستخدم (UI/UX & Frontend) (10%): (UI/UX States، WCAG 2.2 AA، دعم RTL/Bidi، Core Web Vitals).
4. الأمان المتقدم وسلسلة التوريد (Security & Supply Chain) (25%): (OWASP Top 10:2025، Vault/OIDC، BOLA/IDOR، SBOM/Cosign، SAST/DAST).
5. المراقبة وإدارة الحوادث (Observability & Incidents) (10%): (OpenTelemetry Tracing، JSON Logs دون PII، RUM، SLO Burn Alerts، Runbooks).
6. الاختبار وجودة الكود والأتمتة (Testing & CI Quality) (10%): (Unit/Integration/Contract/E2E، بوابات الجودة، ADRs/OpenAPI).
7. هندسة الذكاء الاصطناعي و FinOps (AI/LLMOps & Cost) (10%): (سلامة LLM/RAG/Agents وتقييماتها، Tagging، اقتصاديات الوحدة وكفاءة الموارد).

أخرج التقرير في جدول Markdown يتضمن:
| المحور | الوزن | النتيجة من 10 | الأدلة والثغرات الحرجة | التوصيات التنفيذية الفورية |

ثم أضف أسفل الجدول:
1. النتيجة الموزونة الإجمالية (Weighted Health Score %) وقرار الإطلاق (GO / CONDITIONAL GO / NO-GO).
2. أعلى 5 أولويات للإصلاح مرتبة حسب الأثر والمخاطرة.
3. خريطة طريق مرحلية (فوري / 3 أشهر / 6 أشهر).
```

> **توحيد الأوزان (v3.1):** الأوزان أعلاه هي المرجع الوحيد المعتمد، وتتطابق بندًا ببند مع `evaluator.py` (القسم 4.2) ومع مراسين المقياس في القسم 28 — أي تعديل مستقبلي يمر عبر هذا الجدول وحده ويُنعكس في الثلاثة معًا.

---

## 3. مصفوفة المراجعة المجهرية للتصميم المظهري (UI/UX Review Matrix)

إطار عمل متكامل لتدقيق الواجهات من مستوى البكسل والوصول حتى جودة كود الواجهة الأمامية ودعم العربية — **متطابق 100% بندًا ببند** مع سكريبت `design_reviewer.py` في [القسم 4.1](#41-مساعد-مراجعة-التصميم-المظهري--design_reviewerpy).

### 3.1 الجانب الهيكلي وتجربة المستخدم (Structural & UX — 5 معايير)

1. **التسلسل البصري (Visual Hierarchy):** هل عناصر الشاشة مرتبة بأحجام وتباين يقودان عين المستخدم فورًا للخطوة الأهم (Primary CTA)؟
2. **نظام الشبكة والمحاذاة (Grid System):** هل يستخدم التصميم شبكة متناسقة (12 عمودًا لسطح المكتب، 4–8 للموبايل/التابلت) دون انزياحات بصرية؟
3. **اتساق المسافات والهوامش (Spacing & Design Tokens):** هل تعتمد المسافات على مضاعفات ثابتة (مثل نظام 4px/8px) ومُعرّفة كمتغيرات مركزية لا أرقامًا عشوائية؟
4. **تبسيط التدفق (User Flow):** هل عدد الخطوات والنقرات للوصول للهدف مقلّص للحد الأدنى مع إزالة الاحتكاك غير الضروري؟
5. **الحالات الفارغة (Empty States):** هل تظهر رسائل واضحة وزر إجراء ترحيبي (Call to Action) عند غياب البيانات بدل شاشة بيضاء صامتة؟

### 3.2 الجانب الفني والبصري (Aesthetic & Visual — 4 معايير)

6. **لوحة الألوان والتباين (Color & WCAG 2.2 AA):** هل تبلغ نسبة التباين `4.5:1` على الأقل للنصوص العادية و`3:1` للنصوص الكبيرة والعناصر التفاعلية؟
7. **النظام الهرمي للطباعة (Typography Scale):** هل الخطوط العربية والغربية متوازنة ومقروءة مع سُلّم واضح (`H1`–`Body`–`Caption`) وارتفاع سطر مريح (`1.5`–`1.7` للعربية)؟
8. **اتساق الأيقونات والصور:** هل جميع الأيقونات من عائلة ووزن خط موحد (Stroke/Fill)، وهل الصور مضغوطة وبنسب أبعاد تحجز مكانها لمنع اهتزاز الصفحة؟
9. **الهوية البصرية والوضع الليلي (Branding & Light/Dark Modes):** هل يدعم التصميم التبديل السلس بين الوضع الفاتح والليلي عبر Design Tokens متناسقة تحفظ هوية العلامة؟

### 3.3 الجانب التفاعلي وإمكانية الوصول (Interactive & Accessibility — 4 معايير)

10. **الاستجابة الكاملة (Responsiveness):** هل يتكيف التخطيط بسلاسة عبر جميع المقاسات (320px Mobile حتى الشاشات الواسعة) دون تمرير أفقي غير مقصود؟
11. **اكتمال حالات العناصر (Element States):** هل صُممت جميع الحالات (`Default`, `Hover`, `Focus-visible`, `Active`, `Disabled`, `Error`, `Success`) لكل عنصر تفاعلي؟
12. **مؤشرات التحميل والحركة المسؤولة:** هل توجد Skeletons/Spinners أثناء الانتظار، وتحديث تفاؤلي (Optimistic UI) عند الإمكان، مع احترام `prefers-reduced-motion`؟
13. **إمكانية الوصول (WCAG 2.2 AA):** هل يعمل النظام بالكامل بلوحة المفاتيح (`Tab`, `Enter`, `Esc`) مع `Focus Ring` واضح، ونصوص `Alt` و`ARIA`، ومساحة لمس لا تقل عن `24×24px` (ويُفضّل `44×44px` للموبايل)؟

### 3.4 الجانب البرمجي للواجهة (Frontend Code Quality — 4 معايير)

14. **نظافة المكونات وفصل المسؤوليات:** هل الكود مقسّم إلى مكونات قابلة لإعادة الاستخدام مع فصل العرض (UI) عن منطق جلب البيانات والحالة؟
15. **اتساق التسميات وغياب القيم الثابتة:** هل تُدار الألوان والأحجام عبر CSS Custom Properties / Design Tokens دون تكرار Hardcoded values؟
16. **تحسين الأصول (Assets Optimization):** هل تُستخدم صيغ الصور الحديثة (`WebP`/`AVIF`) و`SVG` للأيقونات مع `Lazy Loading` للمحتوى خارج الشاشة؟
17. **مؤشرات Core Web Vitals:** هل يلتزم البناء بعتبات الأداء (`LCP < 2.5s`, `INP < 200ms`, `CLS < 0.1`)؟

### 3.5 التدويل والحالات الحدية (Localization & Edge Cases — 3 معايير)

18. **دعم RTL/LTR وثنائية الاتجاه (Bidi):** هل تُستخدم الخصائص المنطقية (`margin-inline-start`, `padding-inline-end`) و`<bdi>`/`dir="auto"` للنصوص المختلطة (عربي + إنجليزي/روابط/أرقام)؟
19. **وضوح رسائل الخطأ والتحقق الفوري (Inline Validation):** هل تُظهر النماذج أخطاءً دقيقة بجانب الحقل مع توجيه عملي للحل دون فقدان مدخلات المستخدم؟
20. **التوافق عبر المتصفحات والخطوط:** هل اختُبرت الواجهة على أحدث إصدارات Chrome وFirefox وSafari (وموبايل iOS/Android) مع تحميل خطوط احتياطية سريعة؟

---

## 4. أدوات التقييم الآلي — سكريبتات Python CLI (v3.3)

أداتان محدثتان كليًا بلغة Python 3.10+ (بالمكتبة القياسية فقط — دون أي اعتماديات خارجية). تم فحصهما وتجربتهما فعليًا لضمان خلوهما من الأخطاء.

**أبرز تحسينات الإصدار 3.0 في السكريبتين:**
- دعم التخطي الذكي **`s` (N/A — غير منطبق)** مع إعادة وزن المحاور تلقائيًا حتى لا يُظلم مشروع Backend في معايير UI/UX أو العكس.
- **حساب الأوزان والعتبات الحرجة (Critical Release Gates):** في `evaluator.py`، يُمنع إطلاق النظام (`NO-GO`) تلقائيًا إذا وُجد أي معيار حرج بتقييم `1/5` أو انخفض متوسط محور الأمان/البنية التحتية عن `3.0`، مهما ارتفعت النتيجة الإجمالية.
- **تعقيم أسماء الملفات (Filename Sanitization):** حماية كاملة ضد المسافات والأحرف الخاصة مثل `/` أو `..` عند حفظ التقارير.
- **التصدير المزدوج (`JSON` + `Markdown`)** مع خطة معالجة مرتبة حسب الأولوية، وخيار **`--compare old.json`** لقياس نسبة التحسن بين مراجعتين رقميًا.

### 4.1 مساعد مراجعة التصميم المظهري — `design_reviewer.py`

**طريقة التشغيل:**

```bash
# تفاعليًا
python3 design_reviewer.py --out-dir reports
# بوابة CI
python3 design_reviewer.py --answers answers.json --non-interactive --allow-na --fail-under 80 --out-dir reports
# خيارات أخرى: --config --weights --output --format json|md|both --compare --schema-version
# رموز الخروج: 0 اجتياز | 1 فشل البوابة | 2 خطأ مدخلات | 130 إلغاء
```

```python
#!/usr/bin/env python3
"""أداة المراجعة المجهرية للتصميم المظهري وتجربة المستخدم (UI/UX Review CLI v3.3).

رموز الخروج: 0 اجتياز | 1 دون --fail-under | 2 خطأ مدخلات أو كتابة.
"""

from __future__ import annotations

import argparse
import datetime as dt
import json
import math
import re
import sys
from pathlib import Path
from typing import Any

# مصفوفة المعايير المتطابقة تمامًا مع القسم 3 من المرجع الهندسي الشامل
REVIEW_MATRIX: dict[str, list[str]] = {
    "1. الجانب الهيكلي وتجربة المستخدم (Structural & UX)": [
        "التسلسل البصري (Visual Hierarchy) وتوجيه عين المستخدم للخطوة الأهم",
        "نظام الشبكة (Grid System) والتناسق في المحاذاة عبر المقاسات",
        "اتساق المسافات والهوامش (Spacing & Design Tokens)",
        "تبسيط التدفق (User Flow) وتقليل الخطوات للوصول للهدف",
        "تصميم الحالات الفارغة (Empty States) ورسائل التوجيه الأولية",
    ],
    "2. الجانب الفني والبصري (Aesthetic & Visual)": [
        "لوحة الألوان ونسبة التباين وفق WCAG 2.2 AA (4.5:1 للنصوص)",
        "النظام الهرمي للطباعة (Typography Scale & Readability)",
        "اتساق الأيقونات (Style & Stroke) وضغط الصور بأبعاد صحيحة",
        "التوافق مع الهوية البصرية ودعم الوضع الليلي (Light/Dark Modes)",
    ],
    "3. الجانب التفاعلي وإمكانية الوصول (Interactive & a11y)": [
        "الاستجابة الكاملة لجميع المقاسات (Mobile, Tablet, Desktop)",
        "اكتمال حالات العناصر (Default, Hover, Focus, Active, Disabled, Error)",
        "مؤشرات التحميل (Skeletons/Spinners)، Optimistic UI، و Reduced Motion",
        "إمكانية الوصول (WCAG 2.2): التنقل بالكيبورد، Focus Ring، وأحجام لمس ≥ 24px",
    ],
    "4. الجانب البرمجي للواجهة (Frontend Code Quality)": [
        "تقسيم الكود لمكونات نظيفة قابلة لإعادة الاستخدام وفصل منطق العرض",
        "اتساق التسميات وغياب القيم الثابتة (استخدام CSS Variables / Tokens)",
        "تحسين الأصول (WebP/AVIF للصور، SVG للأيقونات، Lazy Loading)",
        "مؤشرات Core Web Vitals (LCP < 2.5s, INP < 200ms, CLS < 0.1)",
    ],
    "5. التدويل والحالات الحدية (Localization & Edge Cases)": [
        "دعم RTL/LTR بالكامل (CSS Logical Properties + Bidi + انعكاس مدروس)",
        "وضوح رسائل الخطأ والتحقق الفوري في النماذج (Inline Validation)",
        "التوافق عبر المتصفحات الرئيسية والخطوط العربية والغربية",
    ],
}


SCHEMA_VERSION = "3.3"


class InputError(Exception):
    """خطأ في ملف الإعداد أو الإجابات (رمز الخروج 2)."""


def load_json(path: Path) -> Any:
    try:
        return json.loads(path.read_text(encoding="utf-8"))
    except (OSError, UnicodeDecodeError, json.JSONDecodeError) as exc:
        raise InputError(f"تعذر قراءة {path}: {exc}") from exc


def is_weight(value: Any) -> bool:
    return type(value) in (int, float) and math.isfinite(value) and value > 0


def read_weights(path: Path | None, titles: list[str]) -> dict[str, float]:
    if path is None:
        return {}
    data = load_json(path)
    if not isinstance(data, dict) or set(data) - set(titles) or not all(map(is_weight, data.values())):
        raise InputError("--weights: كائن JSON مفاتيحه العناوين حرفيًا وقيمه أعداد موجبة")
    return data


def read_answers(path: Path, known: list[str], allow_na: bool) -> tuple[str, str, dict[str, Any]]:
    """يتحقق من ملف الإجابات كاملًا قبل أي حساب: لا إكمال تفاعليًا في CI."""
    data = load_json(path)
    if not isinstance(data, dict) or not isinstance(data.get("answers"), dict):
        raise InputError('ملف الإجابات كائن يحوي "project" و"answers"')
    project = str(data.get("project") or "").strip()
    if not project:
        raise InputError('الحقل "project" مطلوب')
    answers = data["answers"]
    if unknown := sorted(set(answers) - set(known)):
        raise InputError(f"معايير غير معروفة: {unknown[:3]}")
    if missing := [c for c in known if c not in answers]:
        raise InputError(f"{len(missing)} معيار بلا إجابة، أولها: {missing[0]}")
    for criterion, entry in answers.items():
        if not isinstance(entry, dict) or "score" not in entry:
            raise InputError(f'إجابة بلا حقل "score": {criterion}')
        score = entry["score"]
        if score is None:
            if not allow_na:
                raise InputError(f"N/A يتطلب الخيار --allow-na: {criterion}")
            if not str(entry.get("note") or "").strip():
                raise InputError(f"N/A يتطلب تعليلًا في note: {criterion}")
        elif type(score) is not int or not 1 <= score <= 5:
            raise InputError(f"score عدد صحيح من 1 إلى 5 أو null: {criterion}")
    return project, str(data.get("reviewer") or "CI").strip(), answers


def add_common_args(parser: argparse.ArgumentParser) -> None:
    parser.add_argument("--config", type=Path, help="ملف JSON للمعايير بدل المدمجة")
    parser.add_argument("--weights", type=Path, help="ملف JSON للأوزان: {العنوان: الوزن}")
    parser.add_argument("--out-dir", type=Path, default=Path("."), help="مجلد حفظ التقارير")
    parser.add_argument("--output", type=Path, help="مسار تقرير واحد (.json أو .md)")
    parser.add_argument("--format", choices=["json", "md", "both"], default="both")
    parser.add_argument("--compare", type=Path, help="ملف JSON سابق للمقارنة")
    parser.add_argument("--answers", type=Path, help="ملف إجابات JSON (وضع CI)")
    parser.add_argument("--non-interactive", action="store_true", help="يمنع أي سؤال؛ يتطلب --answers")
    parser.add_argument("--allow-na", action="store_true", help="يسمح بـ score: null مع تعليل")
    parser.add_argument("--fail-under", type=float, help="خروج برمز 1 إذا كانت النتيجة أدنى من الحد")
    parser.add_argument("--schema-version", action="version", version=SCHEMA_VERSION)


def save_report(args: argparse.Namespace, stem: str, report: dict[str, Any], markdown: str) -> None:
    as_json = json.dumps(report, ensure_ascii=False, indent=2)
    if args.output:
        targets = {args.output: markdown if args.output.suffix == ".md" else as_json}
    else:
        targets = {}
        if args.format in {"json", "both"}:
            targets[args.out_dir / f"{stem}.json"] = as_json
        if args.format in {"md", "both"}:
            targets[args.out_dir / f"{stem}.md"] = markdown
    for path, text in targets.items():
        path.parent.mkdir(parents=True, exist_ok=True)
        path.write_text(text, encoding="utf-8")
        print(f"✅ حُفظ: {path.resolve()}")


def sanitize_filename(name: str) -> str:
    cleaned = re.sub(r"[^\w\-.]+", "_", name.strip(), flags=re.UNICODE).strip("._")
    return cleaned or "project"


def prompt_non_empty(prompt: str) -> str:
    while True:
        value = input(prompt).strip()
        if value:
            return value
        print("  ⚠️ هذا الحقل مطلوب ولا يمكن تركه فارغًا.")


def prompt_score(item: str) -> tuple[int | None, str]:
    while True:
        raw = input(f"  تقييم: {item} [1-5 أو s للتخطي N/A]: ").strip().lower()
        if raw in {"s", "skip", "na", "n/a", "0"}:
            return None, ""
        try:
            score = int(raw)
            if 1 <= score <= 5:
                note = ""
                if score <= 2:
                    note = input("    ↳ ملاحظة سريعة/سبب التقييم المنخفض (اختياري): ").strip()
                return score, note
        except ValueError:
            pass
        print("  ⚠️ أدخل رقمًا بين 1 و 5، أو 's' إذا كان المعيار غير منطبق.")


def classify_grade(percentage: float) -> str:
    if percentage >= 90:
        return "احترافي ممتاز (جاهز للإطلاق)"
    if percentage >= 75:
        return "جيد جداً (يحتاج تحسينات طفيفة)"
    if percentage >= 60:
        return "مقبول (يحتاج تحسينات جوهرية)"
    return "ضعيف (يحتاج إعادة هيكلة وتصميم)"


def load_previous_report(path: Path | None) -> dict[str, Any] | None:
    if not path:
        return None
    if not path.exists():
        print(f"⚠️ ملف المقارنة غير موجود: {path}")
        return None
    try:
        return json.loads(path.read_text(encoding="utf-8"))
    except (OSError, json.JSONDecodeError) as exc:
        print(f"⚠️ تعذر قراءة ملف المقارنة ({exc})")
        return None


def build_markdown_report(report: dict[str, Any], prev: dict[str, Any] | None) -> str:
    lines = [
        f"# 🎨 تقرير المراجعة المجهرية للتصميم — {report['project']}",
        "",
        f"- **المراجع:** {report['reviewer']}",
        f"- **التاريخ:** {report['date']}",
        f"- **النتيجة الإجمالية:** **{report['overall_percentage']:.2f}%** — {report['grade']}",
        f"- **المعايير المقيّمة:** {report['evaluated_items']} من أصل {report['total_items']}",
    ]
    if prev and isinstance(prev.get("overall_percentage"), (int, float)):
        delta = report["overall_percentage"] - prev["overall_percentage"]
        sign = "+" if delta >= 0 else ""
        lines.append(f"- **المقارنة مع المراجعة السابقة ({prev.get('date', 'N/A')}):** `{sign}{delta:.2f}%`")

    lines.extend(["", "## 📊 ملخص المحاور", "", "| المحور | المتوسط | المقيّم |", "|---|---:|---:|"])
    for cat, data in report["categories"].items():
        avg_str = f"{data['average']:.2f} / 5.0" if data["average"] is not None else "N/A"
        lines.append(f"| {cat} | {avg_str} | {data['evaluated_count']}/{data['total_count']} |")

    if report["action_items"]:
        lines.extend(["", "## 🛠️ بنود تحتاج تحسينًا (التقييم ≤ 3)", ""])
        for entry in report["action_items"]:
            note_txt = f" — *ملاحظة:* {entry['note']}" if entry["note"] else ""
            lines.append(f"- **[{entry['score']}/5]** ({entry['category']}) {entry['criterion']}{note_txt}")

    return "\n".join(lines) + "\n"


def parse_args(argv: list[str] | None = None) -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="أداة المراجعة المجهرية للتصميم المظهري (v3.3)")
    add_common_args(parser)
    return parser.parse_args(argv)


def load_matrix(config: Path | None) -> dict[str, list[str]]:
    if config is None:
        return REVIEW_MATRIX
    data = load_json(config)
    matrix = data.get("categories") if isinstance(data, dict) else None
    if not isinstance(matrix, dict) or not matrix or not all(isinstance(v, list) and v for v in matrix.values()):
        raise InputError('--config: {"categories": {العنوان: [المعايير]}}')
    return matrix


def run(args: argparse.Namespace) -> int:
    matrix = load_matrix(args.config)
    weights = read_weights(args.weights, list(matrix))
    if args.fail_under is not None and not 0 <= args.fail_under <= 100:
        raise InputError("--fail-under بين 0 و100")
    known = [c for items in matrix.values() for c in items]
    if len(known) != len(set(known)):
        raise InputError("معايير مكررة")
    ci_mode = args.non_interactive or args.answers is not None
    if ci_mode:
        if args.answers is None:
            raise InputError("--non-interactive يتطلب --answers")
        project, reviewer, answers = read_answers(args.answers, known, args.allow_na)
    else:
        project = prompt_non_empty("أدخل اسم المشروع/المنتج: ")
        reviewer = prompt_non_empty("أدخل اسم المراجع: ")

    categories: dict[str, Any] = {}
    actions: list[dict[str, Any]] = []
    all_scores: list[int] = []
    weighted = weight_sum = 0.0
    for category, items in matrix.items():
        print(f"\n--- {category} ---")
        results, valid = [], []
        for item in items:
            if ci_mode:
                score, note = answers[item]["score"], str(answers[item].get("note") or "").strip()
            else:
                score, note = prompt_score(item)
            results.append({"criterion": item, "score": score, "note": note})
            if score is not None:
                valid.append(score)
                if score <= 3:
                    actions.append({"category": category, "criterion": item, "score": score, "note": note})
        average = sum(valid) / len(valid) if valid else None
        if average is not None:
            all_scores += valid
            weight = weights.get(category, 1.0 if weights else len(valid))
            weighted += average * weight
            weight_sum += weight
        categories[category] = {
            "average": None if average is None else round(average, 2),
            "evaluated_count": len(valid),
            "total_count": len(items),
            "items": results,
        }

    if not all_scores:
        raise InputError("لم يُقيّم أي معيار")

    percentage = round(weighted / weight_sum * 20, 2)
    failed = args.fail_under is not None and percentage < args.fail_under
    now = dt.datetime.now(dt.timezone.utc)
    report: dict[str, Any] = {
        "schema_version": SCHEMA_VERSION,
        "tool": "design_reviewer",
        "project": project,
        "reviewer": reviewer,
        "date": now.strftime("%Y-%m-%dT%H:%M:%SZ"),
        "overall_percentage": percentage,
        "grade": classify_grade(percentage),
        "evaluated_items": len(all_scores),
        "total_items": len(known),
        "gate": {"fail_under": args.fail_under, "passed": not failed},
        "categories": categories,
        "action_items": sorted(actions, key=lambda x: x["score"]),
    }

    print(f"\n📊 النتيجة الإجمالية: {percentage:.2f}% — {report['grade']}")
    stem = f"UIUX_Review_{sanitize_filename(project)}_{now.strftime('%Y%m%d_%H%M%S')}"
    save_report(args, stem, report, build_markdown_report(report, load_previous_report(args.compare)))
    print("⛔ فشلت البوابة" if failed else "✅ اجتازت البوابة")
    return 1 if failed else 0


def main(argv: list[str] | None = None) -> int:
    args = parse_args(argv)
    try:
        return run(args)
    except InputError as exc:
        print(f"✗ {exc}", file=sys.stderr)
        return 2
    except OSError as exc:
        print(f"✗ تعذرت الكتابة: {exc}", file=sys.stderr)
        return 2
    except (KeyboardInterrupt, EOFError):
        print("\n⚠️ أُلغيت المراجعة دون حفظ.", file=sys.stderr)
        return 130


if __name__ == "__main__":
    sys.exit(main())
```

### 4.2 مقيّم التميز الهندسي الشامل الموزون — `evaluator.py`

أداة التقييم قبل الإطلاق (Pre-Launch Gate) التي تزن المحاور الهندسية السبعة حسب أهميتها المؤسسية وتصدر قرار **`GO` / `CONDITIONAL GO` / `NO-GO`**.

**طريقة التشغيل:**

```bash
# تفاعليًا
python3 evaluator.py --out-dir reports
# بوابة CI
python3 evaluator.py --answers answers.json --non-interactive --allow-na --fail-under 80 --out-dir reports
# خيارات أخرى: --config --weights --output --format json|md|both --compare --schema-version
# رموز الخروج: 0 اجتياز | 1 فشل البوابة | 2 خطأ مدخلات | 130 إلغاء
```

```python
#!/usr/bin/env python3
"""مقيّم التميز الهندسي الشامل الموزون (Master Engineering Evaluator CLI v3.3).

رموز الخروج: 0 اجتياز | 1 فشل البوابة (عائق حرج أو دون --fail-under) | 2 خطأ مدخلات أو كتابة.
"""

from __future__ import annotations

import argparse
import datetime as dt
import json
import math
import re
import sys
from dataclasses import dataclass, replace
from pathlib import Path
from typing import Any


@dataclass(frozen=True)
class Axis:
    title: str
    weight: float
    critical: bool
    criteria: tuple[str, ...]


REVIEW_AXES: tuple[Axis, ...] = (
    Axis(
        title="1. البنية التحتية والموثوقية (Infra & SRE)",
        weight=0.20,
        critical=True,
        criteria=(
            "التوافر العالي (Multi-AZ) والتوسع التلقائي دون نقطة فشل واحدة (SPOF)",
            "تطبيق Timeouts و Retries بذكاء (Jitter) و Circuit Breakers و Idempotency",
            "تحديد SLOs/Error Budgets وخطط DRP مجرّبة (RPO/RTO + Graceful Shutdown)",
        ),
    ),
    Axis(
        title="2. هندسة الكود وإدارة البيانات (Architecture & Data)",
        weight=0.15,
        critical=False,
        criteria=(
            "تطبيق SOLID وفصل منطق العمل (Clean/Hexagonal) وخلو النظام من God Classes",
            "سلامة الترحيل بدون توقف (Expand-Contract Migrations) وتجنب N+1 Queries",
            "حوكمة المعاملات الموزعة (Outbox/Saga) واستراتيجيات التخزين المؤقت الآمنة",
        ),
    ),
    Axis(
        title="3. التصميم وتجربة المستخدم (UI/UX & Frontend)",
        weight=0.10,
        critical=False,
        criteria=(
            "اكتمال حالات العناصر (Loading/Error/Empty) ودعم Design Tokens و RTL/Bidi",
            "التوافق مع WCAG 2.2 AA والتنقل الكامل بلوحة المفاتيح",
            "تحسين Core Web Vitals (LCP < 2.5s, INP < 200ms, CLS < 0.1)",
        ),
    ),
    Axis(
        title="4. الأمان المتقدم وسلسلة التوريد (Security & Supply Chain)",
        weight=0.25,
        critical=True,
        criteria=(
            "إدارة الأسرار (Vault/Secrets Manager) + OIDC في CI/CD دون مفاتيح ثابتة",
            "المصادقة الحديثة (ES256/Passkeys/OAuth2.1+PKCE) وتحصين OWASP Top 10:2025",
            "أمان سلسلة التوريد (SBOM, Cosign, Distroless, SAST/DAST/Dependabot)",
        ),
    ),
    Axis(
        title="5. المراقبة وإدارة الحوادث (Observability & Incidents)",
        weight=0.10,
        critical=False,
        criteria=(
            "التتبع الموزع عبر OpenTelemetry وسجلات JSON المهيكلة الخالية من PII",
            "تنبيهات مبنية على SLO Burn Rate ولوحات قياس شاملة (Metrics + RUM)",
            "خطة استجابة للحوادث (Runbooks + أدوار واضحة + Blameless Postmortems)",
        ),
    ),
    Axis(
        title="6. الاختبار وجودة الكود والأتمتة (Testing & CI Quality)",
        weight=0.10,
        critical=False,
        criteria=(
            "تغطية اختبارات موثوقة (Unit > 80% + Integration بـ Testcontainers + E2E/Contract)",
            "بوابات جودة آلية في CI (Lint, Typecheck, Secret Scan, Pre-merge Gates)",
            "إدارة الديون التقنية وتوثيق القرارات المعمارية (ADRs + OpenAPI)",
        ),
    ),
    Axis(
        title="7. هندسة الذكاء الاصطناعي و FinOps (AI/LLMOps & Cost)",
        weight=0.10,
        critical=False,
        criteria=(
            "حوكمة الذكاء الاصطناعي (دفاع ضد Prompt Injection، Evals، وحدود الصلاحيات/التكلفة)",
            "مراقبة التكاليف السحابية (Tagging, Unit Economics, Right-sizing/Spot)",
            "استخدام GitOps ومراجعات الكود المدعومة بالذكاء الاصطناعي بضوابط بشرية",
        ),
    ),
)


SCHEMA_VERSION = "3.3"


class InputError(Exception):
    """خطأ في ملف الإعداد أو الإجابات (رمز الخروج 2)."""


def load_json(path: Path) -> Any:
    try:
        return json.loads(path.read_text(encoding="utf-8"))
    except (OSError, UnicodeDecodeError, json.JSONDecodeError) as exc:
        raise InputError(f"تعذر قراءة {path}: {exc}") from exc


def is_weight(value: Any) -> bool:
    return type(value) in (int, float) and math.isfinite(value) and value > 0


def read_weights(path: Path | None, titles: list[str]) -> dict[str, float]:
    if path is None:
        return {}
    data = load_json(path)
    if not isinstance(data, dict) or set(data) - set(titles) or not all(map(is_weight, data.values())):
        raise InputError("--weights: كائن JSON مفاتيحه العناوين حرفيًا وقيمه أعداد موجبة")
    return data


def read_answers(path: Path, known: list[str], allow_na: bool) -> tuple[str, str, dict[str, Any]]:
    """يتحقق من ملف الإجابات كاملًا قبل أي حساب: لا إكمال تفاعليًا في CI."""
    data = load_json(path)
    if not isinstance(data, dict) or not isinstance(data.get("answers"), dict):
        raise InputError('ملف الإجابات كائن يحوي "project" و"answers"')
    project = str(data.get("project") or "").strip()
    if not project:
        raise InputError('الحقل "project" مطلوب')
    answers = data["answers"]
    if unknown := sorted(set(answers) - set(known)):
        raise InputError(f"معايير غير معروفة: {unknown[:3]}")
    if missing := [c for c in known if c not in answers]:
        raise InputError(f"{len(missing)} معيار بلا إجابة، أولها: {missing[0]}")
    for criterion, entry in answers.items():
        if not isinstance(entry, dict) or "score" not in entry:
            raise InputError(f'إجابة بلا حقل "score": {criterion}')
        score = entry["score"]
        if score is None:
            if not allow_na:
                raise InputError(f"N/A يتطلب الخيار --allow-na: {criterion}")
            if not str(entry.get("note") or "").strip():
                raise InputError(f"N/A يتطلب تعليلًا في note: {criterion}")
        elif type(score) is not int or not 1 <= score <= 5:
            raise InputError(f"score عدد صحيح من 1 إلى 5 أو null: {criterion}")
    return project, str(data.get("reviewer") or "CI").strip(), answers


def add_common_args(parser: argparse.ArgumentParser) -> None:
    parser.add_argument("--config", type=Path, help="ملف JSON للمعايير بدل المدمجة")
    parser.add_argument("--weights", type=Path, help="ملف JSON للأوزان: {العنوان: الوزن}")
    parser.add_argument("--out-dir", type=Path, default=Path("."), help="مجلد حفظ التقارير")
    parser.add_argument("--output", type=Path, help="مسار تقرير واحد (.json أو .md)")
    parser.add_argument("--format", choices=["json", "md", "both"], default="both")
    parser.add_argument("--compare", type=Path, help="ملف JSON سابق للمقارنة")
    parser.add_argument("--answers", type=Path, help="ملف إجابات JSON (وضع CI)")
    parser.add_argument("--non-interactive", action="store_true", help="يمنع أي سؤال؛ يتطلب --answers")
    parser.add_argument("--allow-na", action="store_true", help="يسمح بـ score: null مع تعليل")
    parser.add_argument("--fail-under", type=float, help="خروج برمز 1 إذا كانت النتيجة أدنى من الحد")
    parser.add_argument("--schema-version", action="version", version=SCHEMA_VERSION)


def save_report(args: argparse.Namespace, stem: str, report: dict[str, Any], markdown: str) -> None:
    as_json = json.dumps(report, ensure_ascii=False, indent=2)
    if args.output:
        targets = {args.output: markdown if args.output.suffix == ".md" else as_json}
    else:
        targets = {}
        if args.format in {"json", "both"}:
            targets[args.out_dir / f"{stem}.json"] = as_json
        if args.format in {"md", "both"}:
            targets[args.out_dir / f"{stem}.md"] = markdown
    for path, text in targets.items():
        path.parent.mkdir(parents=True, exist_ok=True)
        path.write_text(text, encoding="utf-8")
        print(f"✅ حُفظ: {path.resolve()}")


def load_axes(config: Path | None, weights: Path | None) -> tuple[Axis, ...]:
    axes = REVIEW_AXES
    if config is not None:
        try:
            axes = tuple(
                Axis(str(a["title"]), a["weight"], a["critical"] is True, tuple(map(str, a["criteria"])))
                for a in load_json(config)["axes"]
            )
        except (KeyError, TypeError) as exc:
            raise InputError(f"بنية --config غير صالحة: {exc}") from exc
    overrides = read_weights(weights, [a.title for a in axes])
    axes = tuple(replace(a, weight=overrides.get(a.title, a.weight)) for a in axes)
    criteria = [c for a in axes for c in a.criteria]
    if not axes or len(criteria) != len(set(criteria)) or not all(a.criteria and is_weight(a.weight) for a in axes):
        raise InputError("كل محور يحتاج وزنًا موجبًا ومعايير غير مكررة")
    return axes


def sanitize_filename(name: str) -> str:
    cleaned = re.sub(r"[^\w\-.]+", "_", name.strip(), flags=re.UNICODE).strip("._")
    return cleaned or "project"


def prompt_non_empty(prompt: str) -> str:
    while True:
        val = input(prompt).strip()
        if val:
            return val
        print("  ⚠️ هذا الحقل مطلوب.")


def prompt_score(criterion: str) -> tuple[int | None, str]:
    while True:
        raw = input(f"  {criterion} [1-5 أو s لـ N/A]: ").strip().lower()
        if raw in {"s", "skip", "na", "n/a", "0"}:
            return None, ""
        try:
            score = int(raw)
            if 1 <= score <= 5:
                note = input("    ↳ الدليل (مسار/رابط) أو سبب العائق: ").strip()
                return score, note
        except ValueError:
            pass
        print("  ⚠️ أدخل رقمًا بين 1 و 5، أو 's' للتخطي.")


def compute_release_decision(weighted_pct: float, blockers: list[str]) -> tuple[str, str]:
    if blockers:
        return "🚫 مرفوض للإطلاق (NO-GO — توجد عوائق حرجة)", "محجوب / يحتاج معالجة فورية"
    if weighted_pct >= 90:
        return "✅ جاهز للإطلاق المؤسسي (GO)", "احترافي ممتاز"
    if weighted_pct >= 75:
        return "🟡 إطلاق مشروط بخطة معالجة قريبة (CONDITIONAL GO)", "جيد جداً"
    if weighted_pct >= 60:
        return "🟠 يحتاج تحسينات جوهرية قبل الإنتاج", "مقبول"
    return "🔴 غير جاهز — يحتاج إعادة هيكلة", "ضعيف"


def load_previous_report(path: Path | None) -> dict[str, Any] | None:
    if not path:
        return None
    if not path.exists():
        print(f"⚠️ ملف المقارنة غير موجود: {path}")
        return None
    try:
        return json.loads(path.read_text(encoding="utf-8"))
    except (OSError, json.JSONDecodeError) as exc:
        print(f"⚠️ تعذر قراءة ملف المقارنة ({exc})")
        return None


def build_markdown(report: dict[str, Any], prev: dict[str, Any] | None) -> str:
    lines = [
        f"# 🏛️ تقرير التقييم الهندسي الشامل — {report['project']}",
        "",
        f"- **المراجع:** {report['reviewer']}",
        f"- **التاريخ:** {report['date']}",
        f"- **النتيجة الموزونة:** **{report['weighted_percentage']:.2f}%** ({report['grade']})",
        f"- **قرار الجاهزية:** **{report['release_decision']}**",
    ]
    if prev and isinstance(prev.get("weighted_percentage"), (int, float)):
        delta = report["weighted_percentage"] - prev["weighted_percentage"]
        lines.append(
            f"- **التغير عن المراجعة السابقة ({prev.get('date', 'N/A')}):** `{'+' if delta >= 0 else ''}{delta:.2f}%`"
        )

    if report["critical_blockers"]:
        lines.extend(["", "## 🚨 عوائق حرجة تمنع الإطلاق (Release Blockers)", ""])
        for b in report["critical_blockers"]:
            lines.append(f"- {b}")

    lines.extend(["", "## 📊 تفاصيل المحاور الموزونة", "", "| المحور | الوزن الأصلي | المتوسط | الحالة |", "|---|---:|---:|---|"])
    for title, data in report["axes"].items():
        avg_str = f"{data['average']:.2f} / 5.0" if data["average"] is not None else "N/A"
        lines.append(f"| {title} | {int(data['weight'] * 100)}% | {avg_str} | {data['status']} |")

    if report["remediation_plan"]:
        lines.extend(["", "## 🛠️ خطة المعالجة المرتبة بالأولوية", ""])
        for item in report["remediation_plan"]:
            note = f" — *{item['note']}*" if item["note"] else ""
            lines.append(f"- **[{item['severity']} | {item['score']}/5]** ({item['axis']}) {item['criterion']}{note}")

    return "\n".join(lines) + "\n"


def parse_args(argv: list[str] | None = None) -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="مقيّم التميز الهندسي الشامل الموزون (v3.3)")
    add_common_args(parser)
    return parser.parse_args(argv)


def run(args: argparse.Namespace) -> int:
    axes = load_axes(args.config, args.weights)
    if args.fail_under is not None and not 0 <= args.fail_under <= 100:
        raise InputError("--fail-under بين 0 و100")
    ci_mode = args.non_interactive or args.answers is not None
    if ci_mode:
        if args.answers is None:
            raise InputError("--non-interactive يتطلب --answers")
        known = [c for a in axes for c in a.criteria]
        project, reviewer, answers = read_answers(args.answers, known, args.allow_na)
    else:
        project = prompt_non_empty("أدخل اسم المشروع: ")
        reviewer = prompt_non_empty("أدخل اسم المراجع: ")

    axes_out: dict[str, Any] = {}
    remediation: list[dict[str, Any]] = []
    blockers: list[str] = []
    weight_sum = score_sum = 0.0

    for axis in axes:
        print(f"\n--- {axis.title} (الوزن: {axis.weight:g}) ---")
        scores: list[int] = []
        items: list[dict[str, Any]] = []
        for criterion in axis.criteria:
            if ci_mode:
                entry = answers[criterion]
                score, note = entry["score"], str(entry.get("note") or "").strip()
            else:
                score, note = prompt_score(criterion)
            # قاعدة القسم 28: درجة 3 فأعلى بلا دليل تسقط إلى 2
            downgraded = score is not None and score >= 3 and not note
            if downgraded:
                score, note = 2, "أُسقطت إلى 2: لا دليل"
            items.append({"criterion": criterion, "score": score, "note": note, "downgraded": downgraded})
            if score is None:
                continue
            scores.append(score)
            if axis.critical and score == 1:
                blockers.append(f"[{axis.title}] تقييم 1/5 في معيار حرج: {criterion}")
            if score <= 3:
                severity = {1: "حرج", 2: "مرتفع", 3: "متوسط"}[score]
                remediation.append(
                    {"severity": severity, "score": score, "axis": axis.title, "criterion": criterion, "note": note}
                )

        average = sum(scores) / len(scores) if scores else None
        if average is None:
            status = "⚪ غير منطبق (N/A)"
            if axis.critical:
                blockers.append(f"[{axis.title}] محور حرج لا يجوز تخطيه كاملًا")
        else:
            weight_sum += axis.weight
            score_sum += average * 20.0 * axis.weight
            if axis.critical and average < 3.0:
                blockers.append(f"[{axis.title}] متوسط المحور الحرج أقل من 3.0 ({average:.2f}/5.0)")
            status = "✅ قوي" if average >= 4.0 else ("🟡 مقبول" if average >= 3.0 else "🔴 ضعيف")
        axes_out[axis.title] = {
            "weight": axis.weight,
            "critical": axis.critical,
            "average": None if average is None else round(average, 2),
            "status": status,
            "items": items,
        }

    if weight_sum <= 0:
        raise InputError("لم يُقيّم أي محور")

    percentage = round(score_sum / weight_sum, 2)
    decision, grade = compute_release_decision(percentage, blockers)
    below = args.fail_under is not None and percentage < args.fail_under
    failed = below or bool(blockers and (ci_mode or args.fail_under is not None))
    total_weight = sum(a.weight for a in axes)
    for data in axes_out.values():
        data["weight"] = round(data["weight"] / total_weight, 4)
    now = dt.datetime.now(dt.timezone.utc)
    report: dict[str, Any] = {
        "schema_version": SCHEMA_VERSION,
        "tool": "evaluator",
        "project": project,
        "reviewer": reviewer,
        "date": now.strftime("%Y-%m-%dT%H:%M:%SZ"),
        "weighted_percentage": percentage,
        "grade": grade,
        "release_decision": decision,
        "critical_blockers": blockers,
        "gate": {"fail_under": args.fail_under, "passed": not failed},
        "axes": axes_out,
        "remediation_plan": sorted(remediation, key=lambda r: r["score"]),
    }

    print(f"\n📊 النتيجة الموزونة: {percentage:.2f}% ({grade})\n🚦 قرار الجاهزية: {decision}")
    for blocker in blockers:
        print(f"   🚨 {blocker}")
    # يُحفظ التقرير قبل حكم البوابة حتى لا يضيع دليل الفشل
    stem = f"Master_Eval_{sanitize_filename(project)}_{now.strftime('%Y%m%d_%H%M%S')}"
    save_report(args, stem, report, build_markdown(report, load_previous_report(args.compare)))
    print("⛔ فشلت البوابة" if failed else "✅ اجتازت البوابة")
    return 1 if failed else 0


def main(argv: list[str] | None = None) -> int:
    args = parse_args(argv)
    try:
        return run(args)
    except InputError as exc:
        print(f"✗ {exc}", file=sys.stderr)
        return 2
    except OSError as exc:
        print(f"✗ تعذرت الكتابة: {exc}", file=sys.stderr)
        return 2
    except (KeyboardInterrupt, EOFError):
        print("\n⚠️ أُلغي التقييم دون حفظ.", file=sys.stderr)
        return 130


if __name__ == "__main__":
    sys.exit(main())
```

---

# 📐 الجزء الثاني: الوثيقة المرجعية الهندسية الشاملة (Master Reference)

هذا الجزء هو **الدستور الهندسي المرجعي**؛ لا يكتفي بسرد المصطلحات، بل يقدّم مصفوفات قرار، وضوابط رقمية، ومقارنات عملية (`✅ اعتمد` مقابل `❌ تجنب`) عبر 15 ركيزة تغطي دورة حياة البرمجيات الحديثة كاملة.

---

## 5. الملخص التنفيذي ونطاق العمل ومستويات التوافر (SDD & SLO Tiers)

يُستخدم هذا القسم كبطاقة هوية هندسية موجزة في بداية أي مشروع، بينما توثّق التفاصيل الكاملة في [القسم 20](#20-قالب-الوثيقة-التصميمية-العشري-the-10-section-sdd-template) وملف `docs/01-SDD.md`.

### 5.1 بطاقة النطاق (Project Charter Snapshot)

- **اسم المشروع:** [اسم المشروع]
- **الحزمة التقنية (Tech Stack):** [مثال: Next.js/React, NestJS أو FastAPI/Go, PostgreSQL 17+, Redis, Kubernetes]
- **المتطلبات الوظيفية (FR):** القدرات الجوهرية التي يقدّمها النظام للمستخدم النهائي.
- **المتطلبات غير الوظيفية (NFR) والأهداف الكمية:**
  - *الأداء:* `p95 Latency < 200ms` لواجهات القراءة، و`< 500ms` للعمليات المركّبة.
  - *التوافر:* يُحدَّد حسب تصنيف الخدمة (انظر جدول مستويات SLO أدناه — لا تفرض `99.99%` على أنظمة لا تحتاج تكلفتها).
  - *قابلية التوسع:* [مثال: 10,000 مستخدم متزامن أو 2,000 RPS مع نمو أفقي خطي].
  - *الأمان:* TLS 1.3، تشفير البيانات الراكدة AES-256، عدم تخزين أسرار في الكود، وZero Trust بين الخدمات.
- **اللا-أهداف (Non-Goals):** ما لن يفعله النظام في هذا الإصدار لمنع تضخم النطاق (Scope Creep).

### 5.2 مستويات التوافر وميزانية الأخطاء (Tiered SLOs & Error Budgets)

بدل افتراض رقم واحد لكل الأنظمة، اعتمد التصنيف التالي عند تحديد **SLI** (المؤشر الفعلي) و**SLO** (الهدف الداخلي) و**Error Budget** (هامش الخطأ المسموح قبل إيقاف الميزات الجديدة والتركيز على الاستقرار):

| الفئة | نوع النظام | SLO المستهدف | أقصى توقف شهري | متى يُطبَّق؟ |
|---|---|---:|---:|---|
| **Tier 0** | البنية التحتية الحرجة / بوابات الدفع / المصادقة | `99.99%` | ~4.3 دقائق | أنظمة مالية/صحية ذات أثر مباشر على الإيراد أو السلامة |
| **Tier 1** | تطبيقات SaaS الأساسية وواجهات العملاء | `99.95%` | ~21.6 دقيقة | التطبيقات الإنتاجية القياسية |
| **Tier 2** | الخدمات المساعدة واللوحات التحليلية | `99.9%` | ~43.2 دقيقة | لوحات الإدارة، التقارير الدورية |
| **Tier 3** | الأدوات الداخلية وبيئات Staging | `99.5%` | ~3.6 ساعات | أدوات داخلية لا تؤثر مباشرة على المستخدم النهائي |

> الأرقام الشهرية أعلاه على أساس شهر من 30 يومًا. لكل خدمة حرجة SLO معلن في `docs/01-SDD.md` له مؤشر (SLI) وطريقة قياس ومالك (قالب القسم 36.1).

### 5.3 سياسة ميزانية الخطأ (Error Budget Policy)

| المستهلك من ميزانية 30 يومًا | الإجراء (مقترح) | صاحب القرار |
|---|---|---|
| 50% | مراجعة الأسباب وإضافة مهام موثوقية إلى السبرنت | مالك الخدمة |
| 75% | الإصدارات عالية المخاطرة تحتاج موافقة صريحة | مالك الخدمة + SRE |
| 100% | تجميد الميزات؛ يُسمح بإصلاحات الموثوقية والأمن فقط حتى العودة تحت الحد | SRE؛ والاستثناء بقالب 36.3 |

### 5.4 تخطيط السعة (Capacity Planning)

- **خط الأساس:** الذروة المقاسة خلال آخر 30 يومًا (RPS، المعالج، الذاكرة، اتصالات القاعدة، عمق الطوابير).
- **الهامش (مقترح):** سعة تستوعب ضعف الذروة المتوقعة للأشهر الستة القادمة، أو 30% فوقها على الأقل عند ثبوت التوسع التلقائي باختبار.
- **التحقق:** اختبار حمل قبل كل إصدار رئيسي أو حملة متوقعة، ومراجعة ربع سنوية للتوقع مقابل الفعلي.

---

## 6. البنية التحتية السحابية عالية التوافر والصمود (High-Availability Infrastructure & SRE)

استراتيجية هندسية تحد من الانهيار المتسلسل (Cascading Failures) وتحافظ على الخدمة حتى تحت الضغط المفاجئ أو تعطل أحد المزودين:

### 6.1 طبقات الصمود الأساسية

1. **طبقة DNS والـ Edge (CDN + WAF):** استخدام Cloudflare أو AWS CloudFront/Route 53 للحماية من DDoS وتوجيه المرور جغرافيًا.
2. **التوزيع متعدد المناطق (Multi-AZ):** توزيع الحوسبة وقواعد البيانات عبر منطقتي توفر (Availability Zones) على الأقل للقضاء على نقطة الفشل الواحدة (SPOF).
3. **التوسع التلقائي الذكي (Auto-scaling):** استخدام Kubernetes `HPA` (بمعايير CPU + الذاكرة + Queue Depth عبر KEDA) مع `PodDisruptionBudget` لمنع سقوط جميع النسخ أثناء الصيانة.
4. **فحوصات الجاهزية مقابل الحياة (Probes):**
   - `/healthz` (Liveness): يفحص سلامة العملية نفسها فقط (لا تفحص DB داخله وإلا ستتسبب بإعادة تشغيل متسلسلة لكل الـ Pods عند بطء قاعدة البيانات!).
   - `/readyz` (Readiness): يفحص جاهزية استقبال المرور (DB Pool + Cache + Dependencies الحرجة).
5. **الإغلاق اللطيف (Graceful Shutdown):** التقاط إشارة `SIGTERM`، إيقاف استقبال طلبات جديدة عبر Readiness، إتمام الطلبات الجارية خلال `terminationGracePeriodSeconds`، ثم إغلاق اتصالات DB وQueues بأمان.

### 6.2 أنماط حماية الاستقرار (Resilience Patterns)

- **Timeouts صارمة في كل طبقة:** لا تترك أي طلب HTTP أو استعلام DB بلا مهلة زمنية؛ اجعل مهلة الخدمة المستدعية أقصر من مهلة المنبع.
- **Retries ذكية بـ Exponential Backoff + Full Jitter:** أعد المحاولة **فقط** للأخطاء العابرة (502/503/504/Network Timeout) وللعمليات المتكررة بأمان (Idempotent)، مع حد أقصى للمحاولات لتجنب عاصفة إعادة المحاولات (Retry Storm).
- **Idempotency Keys:** إلزامية في عمليات الدفع، إنشاء الطلبات، وإعادة إرسال Webhooks لضمان عدم تكرار التنفيذ عند إعادة المحاولة.
- **Circuit Breakers & Bulkheads:** عزل التبعيات الخارجية بقواطع دائرة (مثل Resilience4j/Polly) وتخصيص مجمعات اتصالات مستقلة (Bulkhead) كي لا تستنزف خدمة بطيئة خيوط المعالجة للنظام كله.
- **خطة التعافي من الكوارث (DRP):** تحديد RPO/RTO واختبار الاستعادة فعليًا (GameDays) كل ربع سنة؛ النسخة الاحتياطية غير المختبرة تُعدّ مفقودة.

| ✅ اعتمد | ❌ تجنب |
|---|---|
| تخزين الحالة في Redis/DB مع تطبيقات Stateless | تخزين الجلسات أو الملفات محليًا على قرص الـ Container |
| `Exponential Backoff + Jitter` + `Idempotency-Key` | إعادة المحاولة الفورية بلا حدود أو بدون مفتاح تفرد |
| فصل `/healthz` عن فحص التبعيات الثقيلة | ربط `/healthz` باستعلامات DB معقدة تسبب CrashLoopBackOff |

### 6.3 البنية التحتية ككود (IaC — Terraform/OpenTofu)

- **الحالة والقفل (State Locking):** تخزين الـ State عن بُعد مشفرًا (S3/GCS + KMS أو Terraform Cloud)، مع **قفل إلزامي** يمنع تشغيلين متوازيين (`State Lock`) — لا State على أقراص محلية إطلاقًا، ولا أسرار نصية داخل ملفات الحالة (استخدم Vault provider أو TF vars مشفرة).
- **كشف الانحراف (Drift Detection):** تشغيل `plan -detailed-exitcode` مجدولًا (ليليًا) على البيئات؛ أي انحراف بلا تغيير مسجل في PR يفتح تذكرة فورًا — البنية خارج Git ليست بنية معتمدة.
- **فحص الأمان كبوابة:** `tfsec` أو `Checkov` ثم سياسات `Conftest/OPA` على كل خطة؛ الفشل يمنع الـ apply (يرتبط ببوابات القسم 29.2).
- **وحدات مُدارة (Modules):** وحدات مسماة بإصدارات ثابتة (`version = "1.4.0"` لا `main`)، وترقية مُراجعة تدريجيًا؛ ممنوع `resource` خارج وحدة معتمدة في البيئات الإنتاجية.
- **التطبيق البشري المحكم:** `plan` في CI على كل PR مع لصق مخرجه في وصف الـ PR؛ الـ apply على الإنتاج عبر موافقة مالكين اثنين (Environment Protection) — ممنوع التطبيق اليدوي من أجهزة شخصية (No ClickOps).
- **التسمية والتكلفة:** كل مورد يحمل وسوم `service / env / owner / cost-center` الإلزامية (يرتبط بالـ Tagging في القسم 14).

### 6.4 التشغيل على Kubernetes (Probes / PDB / HPA / Gateway)

- **المسابر:** `readinessProbe` و`livenessProbe` منفصلان، ولا يلمس `/healthz` قاعدة البيانات.
- **PDB وHPA:** يكون `minReplicas` أكبر من `minAvailable` حتى لا يتوقف تفريغ العقد.
- **الموارد:** `requests` و`limits` للذاكرة لكل حاوية، وتُراجع حدود المعالج بقياس الخنق (Throttling).
- **الدخول:** متحكم `ingress-nginx` المجتمعي **أُحيل للتقاعد في مارس 2026** بلا إصلاحات أمنية بعدها؛ استخدم **Gateway API** أو متحكمًا آخر مدعومًا.
- **تطابق المُحددات:** يُختبر في CI أن `selector` الخدمة و`NetworkPolicy` يطابق وسوم الـ Pods فعلًا.

---

## 7. هندسة الكود والمعمارية البرمجية (OOP, SOLID, Clean Architecture & Distributed Patterns)

### 7.1 مصفوفة اختيار النمط المعماري (لا تبدأ بـ Microservices مبكرًا!)

| المعيار | Modular Monolith (المفضل للبداية) | Microservices | Serverless / Event-Driven |
|---|---|---|---|
| **حجم الفريق** | 1–20 مطورًا (1–3 فرق) | +25 مطورًا (فرق مستقلة النشر) | أحمال متقطعة أو معالجة أحداث |
| **التعقيد التشغيلي** | منخفض جدًا (نشر واحد، معاملات ACID) | مرتفع (Tracing، شبكات، اتساق موزع) | متوسط (Cold starts، حصة مزود السحابة) |
| **متى تختاره؟** | الخيار الافتراضي لـ 85% من المشاريع الجديدة | عند الحاجة لفصل التوسع أو النشر المستقل بين الفرق | معالجة ملفات، Webhooks، مهام مجدولة |

> **القاعدة الذهبية:** ابدأ بـ **Modular Monolith** بحدود وحدات صارمة (Bounded Contexts) وقاعدة بيانات منطقية مفصولة لكل وحدة؛ فالتقسيم لاحقًا من Modular Monolith نظيف إلى Microservices أسهل بعشر مرات من إصلاح Distributed Monolith فوضوي.

### 7.2 أعمدة OOP ومبادئ SOLID والتصميم النظيف

- **الأعمدة الأربعة:** التغليف (حماية الحالة الداخلية ومنع تعديلها العشوائي)، التجريد (عقود واضحة عبر Interfaces)، التفضيل للتركيب على الوراثة (**Composition over Inheritance** لتفادي أشجار الوراثة الهشة)، وتعدد الأشكال (استبدال سلاسل `if/switch` المتكررة باستراتيجيات قابلة للتوسيع).
- **مبادئ SOLID الخمسة:**
  1. **(S) Single Responsibility:** سبب واحد للتغيير لكل وحدة/كلاس.
  2. **(O) Open/Closed:** توسيع السلوك بإضافة تطبيقات جديدة دون تعديل المنطق المستقر.
  3. **(L) Liskov Substitution:** التزام الفئات الفرعية بعقد الفئة الأب دون مفاجآت أو استثناءات غير متوقعة.
  4. **(I) Interface Segregation:** واجهات صغيرة مركّزة بدل واجهات ضخمة تُجبر المستهلك على دوال لا يحتاجها.
  5. **(D) Dependency Inversion:** اعتماد الطبقات العليا (Domain/UseCases) على تجريدات (Ports) وحقن التبعيات (DI) من طبقة البنية التحتية (Adapters).
- **Hexagonal / Clean Architecture:** عزل `Core Domain` عن أطر العمل وقواعد البيانات، مما يسهّل اختبار منطق العمل بمعزل وبسرعة دون تشغيل خوادم خارجية.

### 7.3 أشهر روائح الكود (Code Smells) وكيفية معالجتها

| الرائحة (Anti-Pattern) | المؤشر التحذيري | العلاج الهندسي |
|---|---|---|
| **God Class / God Service** | ملف يتجاوز 500 سطر ويعرف كل شيء عن النظام | تقسيمه حسب Use Cases و Bounded Contexts |
| **Anemic Domain Model** | كيانات بيانات فارغة ومنطق عمل مبعثر في Services | نقل قواعد التحقق والتحولات لداخل الكيانات و Value Objects |
| **Silent Exception Swallowing** | `catch (err) {}` أو إرجاع `null` صامت | تسجيل الخطأ مع السياق أو رمي Domain Error واضح |
| **Distributed Monolith** | خدمات مصغرة تستدعي بعضها تزامنيًا في كل طلب | تحويل التواصل لأحداث غير متزامنة (Events) أو دمجها |

---

## 8. هندسة الواجهات وتجربة المستخدم (UI/UX, Design Tokens, RTL/Bidi & Frontend Matrix)

### 8.1 الأسس البصرية والوصولية (WCAG 2.2 AA & Design Tokens)

- **Design Tokens:** عرّف الألوان، المسافات، الخطوط، والظلال كمتغيرات دلالية (`--color-bg-surface`, `--color-text-primary`, `--space-4`) بدل قيم HEX/px متناثرة، مما يمكّن الوضع الليلي (Dark Mode) وتعدد السمات بسهولة.
- **WCAG 2.2 AA:** تباين `4.5:1` للنصوص، مؤشرات تركيز واضحة (`:focus-visible`)، حجم هدف لمس لا يقل عن `24×24px` (ويُفضّل `44×44px`)، ودعم كامل لقارئات الشاشة ولوحة المفاتيح.
- **اكتمال حالات الواجهة:** لا تُسلّم أي شاشة أو مكون دون تصميم حالات: `Loading (Skeleton)`، `Empty State`، `Error مع زر إعادة المحاولة`، `Disabled`، و`Optimistic Feedback`.

### 8.2 هندسة العربية وثنائية الاتجاه (RTL & Bidi Engineering)

الواجهة العربية الاحترافية ليست مجرد قلب `text-align: right`، بل نظام هندسي متكامل:

| العنصر | في واجهة LTR (الإنجليزية) | في واجهة RTL (العربية) | القاعدة الهندسية |
|---|---|---|---|
| **اتجاه النص والمحاذاة** | يبدأ من اليسار | يبدأ من اليمين | `text-align: start` |
| **القائمة الجانبية الرئيسية (Sidebar)** | في اليسار (`inline-start`) | في اليمين (`inline-start`) | انعكاس كامل لموقع التنقل الأساسي |
| **موقع الشعار (Logo)** | أعلى اليسار | أعلى اليمين | ينتقل الموضع فقط دون عكس رسمة الشعار أو حرفه |
| **الأيقونات الاتجاهية (السهم/الرجوع)** | تشير لليسار/اليمين وفق LTR | تُعكس دلاليًا في RTL | الأيقونات العالمية (بحث، إعدادات، ✓) لا تُعكس |
| **الأرقام والترقيم** | أرقام غربية (`0-9`) | يُفضّل الأرقام العربية الغربية (`0-9`) للاتساق البرمجي والمالي | توحيد صيغة الأرقام والتواريخ عبر `Intl.*` |

- **CSS Logical Properties إلزاميًا:** استخدم `margin-inline-start` و`padding-inline-end` و`inset-inline-start` بدل `left`/`right` لتعمل الواجهة تلقائيًا في الاتجاهين.
- **حماية النصوص المختلطة (Bidi Isolation):** غلّف المعرّفات الإنجليزية، الأكواد، الأسعار، وأرقام الهواتف داخل فقرة عربية بوسم `<bdi>` أو `dir="auto"` لمنع انقلاب الأقواس وعلامة `+` في الهواتف!

### 8.3 إدارة الحالة واستراتيجية التصيير (State & Rendering)

- **فصل حالة الخادم عن حالة الواجهة:** استخدم أدوات مثل TanStack Query / SWR لإدارة بيانات الخادم (Caching, Revalidation, Optimistic Updates) ولا تكدّسها في Redux/Zustand المخصص لحالة الواجهة المحلية فقط.
- **مصفوفة التصيير:**
  - **SSG / ISR:** للصفحات التسويقية، المدونات، والتوثيق الثابت (أسرع TTFB وأفضل SEO).
  - **SSR / Streaming SSR:** للوحات التحكم المخصصة وبيانات المستخدم المتغيرة مع الحفاظ على SEO.
  - **CSR:** للأدوات الداخلية والتفاعلات الكثيفة غير المعتمدة على محركات البحث.

### 8.4 هندسة الموبايل وسطح المكتب (Mobile & Desktop Engineering)

الجزءان الثاني والرابع يغطيان الويب أولًا؛ هذه الحدود الإلزامية عند استهداف iOS/Android/Windows/Linux/macOS:

- **Offline-First Sync:** قاعدة محلية (SQLite/WatermelonDB) كوجه أول للقراءة، وطابور عمليات معلّق يعاد إرساله مع **Idempotency-Key**؛ حل التعارض معلن مسبقًا (LWW بحقل `updated_at` أو CRDT للتحرير المشترك) ومُختبَر بحالات: تعديل مزدوج، حذف أثناء التعديل، جهازان متزامنان.
- **تخزين الأسرار:** التوكنات في **Keychain (iOS) / Keystore (Android) / DPAPI (Windows)** فقط — يمنع نهائيًا SharedPreferences/localStorage القابل للاستخراج؛ الرموز الطويلة (Refresh) تدور مع اكتشاف إعادة الاستخدام (Reuse Detection).
- **Certificate Pinning:** تثبيت المفتاح العام (SPKI) للمسات الحساسة (الدفع، المصادقة) مع **نسخة احتياطية للدوران** وخطة تحديث قسري عند تعطل التثبيت — التثبيت بلا خطة دوران يقطع التطبيق كاملًا عند تجديد الشهادة.
- **أتمتة المتاجر والـ Code Signing:** Fastlane أو ما يعادله في CI؛ شهادات/مفاتيح التوقيع في Vault أو Secret Manager السحابي (لا على أجهزة المطورين)، مع تتبع إصدار كل بناء (Build Provenance — القسم 13.5).
- **توافق الإصدارات:** حد أدنى معلن لإصدار الـ API، وربط `min_app_version` بالخادم مع شاشة تحديث قسري للإصدارات المصابة بثغرات؛ التخلي عن إصدارات الـ OS وفق سياسة معلنة (Deprecation — القسم 19.3).
- **الوصولية والخصوصية على المتاجر:** تسميات الوصولية الأصلية (Accessibility APIs) لا الالتفاف البصري؛ إقرارات جمع البيانات (Data Safety / Privacy Nutrition) مطابقة فعلًا لما يجمعه التطبيق — التناقض هنا سبب رفض مباشر.

---

## 9. هندسة الذكاء الاصطناعي والأنظمة الوكيلة (AI Engineering, LLMOps & Future-Proofing)

في الأنظمة الحديثة، لم يعد الذكاء الاصطناعي مجرد مساعد للمبرمج، بل جزءًا أصيلًا من معمارية المنتج نفسه — ما يتطلب هندسة صارمة ومؤمنة:

### 9.1 بناء ميزات الذكاء الاصطناعي في الإنتاج (Production GenAI & RAG)

1. **معمارية RAG الموثوقة:**
   - تقسيم ذكي للنصوص (Semantic/Structure-aware Chunking) مع الاحتفاظ بالبيانات الوصفية (Metadata).
   - **البحث الهجين (Hybrid Search):** دمج البحث الدلالي (Vector Embeddings) مع البحث بالكلمات المفتاحية (BM25) ثم إعادة الترتيب (**Reranking**) لتحسين الدقة.
   - **الإسناد الإلزامي (Grounded Citations):** إلزام النموذج بربط الإجابة بمصادرها أو الإقرار بعدم توفر المعلومة بدل الهلوسة.
2. **المخرجات المهيكلة والوكلاء (Structured Outputs & Tool Calling):**
   - فرض التحقق من استجابات النماذج عبر JSON Schema صارم (مثل Zod / Pydantic) مع آلية إصلاح أو إعادة محاولة عند فشل التنسيق.
   - تنفيذ نموذج **Model Routing:** توجيه المهام البسيطة (التصنيف/التلخيص) لنماذج صغيرة سريعة منخفضة التكلفة، وحصر النماذج الكبيرة في الاستدلال المعقد، مع تفعيل **Semantic Caching** للاستفسارات المتكررة و**Streaming (SSE)** لتقليل زمن الانتظار المُدرَك.

### 9.2 أمان الذكاء الاصطناعي (OWASP Top 10 for LLM & Agentic Applications 2026)

- **الدفاع ضد Prompt Injection (المباشر وغير المباشر):** افصل دائمًا بين تعليمات النظام (System Prompt) وبيانات المستخدم أو المحتوى المسترجع من الويب/الملفات؛ ولا تعتبر أي نص مسترجع أمرًا موثوقًا لتنفيذ أدوات.
- **مبدأ أقل صلاحية للوكلاء (Least-Privilege Agency):** أي Agent يمتلك أدوات (`Tools`) يجب أن يعمل بصلاحيات محدودة لبيانات المستخدم الحالي فقط، مع **موافقة بشرية (Human-in-the-Loop)** قبل أي إجراء مدمر أو مالي أو خارجي لا يمكن التراجع عنه.
- **حماية البيانات والخصوصية (PII Redaction):** تنقيح البيانات الحساسة (هواتف، بطاقات، مفاتيح، بيانات طبية) قبل إرسالها لمزودي LLM خارجيين، والالتزام باتفاقيات عدم استخدام البيانات في التدريب (Zero Data Retention).
- **سقف الميزانية والرموز (Bounded Consumption):** فرض حدود معدل (Rate Limits) وسقف إنفاق شهري لكل مستخدم/مستأجر لمنع هجمات استنزاف الرموز.

### 9.3 التقييم الآلي والمراقبة (LLMOps & Evals)

- **مجموعات الاختبار الذهبية (Golden Datasets):** لا تغيّر Prompt أو نموذجًا في الإنتاج دون تشغيل اختبار تقييم آلي (Evals) يقيس الدقة، زمن الاستجابة، التكلفة، ونسبة الهلوسة قبل الدمج في CI.
- **تعدد المزودين والخطط البديلة (Fallbacks):** تصميم طبقة تجريد (AI Gateway) تتيح التحويل التلقائي لمزود/نموذج بديل عند تعطل الواجهة أو بلوغ حدود المعدل.

### 9.4 التطوير المعزز بالذكاء الاصطناعي و Green Computing

- **AI-Augmented Development بحوكمة بشرية:** الكود المولَّد بالذكاء الاصطناعي يخضع لنفس بوابات المراجعة البشرية والاختبارات وفحص الأمان دون أي استثناء.
- **AIOps & GitOps:** استخدام ArgoCD/Flux ليكون مستودع Git مصدر الحقيقة الوحيد للنشر، وأنظمة كشف الشذوذ التنبؤي لاكتشاف تدهور الأداء مبكرًا.
- **التكنولوجيا الخضراء (Green Computing):** تقليص البصمة الكربونية باختيار لغات ووقت تشغيل عالي الكفاءة، وتقليل الاستعلامات المكررة، وإيقاف بيئات التطوير خارج ساعات العمل.

### 9.5 سجل النماذج والاختبار العدائي (Model Registry & Red Teaming)

- **سجل النماذج:** لكل نموذج في الإنتاج: المزود، الإصدار المثبت، نسخة الـ Prompt، نتيجة Evals، المالك، وخطة التراجع (`docs/16-AI-GOVERNANCE.md`).
- **الاختبار العدائي:** قبل أول إطلاق، وبعد كل تغيير في النموذج أو صلاحيات الأدوات، وربع سنويًا (مقترح): حقن مباشر وغير مباشر، وتسريب بيانات بين المستأجرين، وتجاوز صلاحيات الأدوات.
- **زمن الاستجابة والتكلفة:** ميزانية معلنة لكل ميزة (p95 وتكلفة العملية) يفشل الإصدار عند تجاوزها.

---

## 10. الأمان المتقدم وسلسلة التوريد (Advanced Security, IAM & OWASP Top 10:2025)

### 10.1 الهوية والمصادقة الحديثة (Modern IAM)

- **المصادقة:** اعتماد **OAuth 2.1 + PKCE** (مع أفضل ممارسات الأمان في RFC 9700)، ودعم **Passkeys (WebAuthn / FIDO2)** كخيار مفضل مقاوم للتصيّد، وMFA إلزامي للحسابات الإدارية.
- **الرموز (JWT — Signing لا Encryption):**
  - استخدم خوارزميات توقيع **غير متماثلة (`EdDSA` أو `ES256` أو `RS256`)** مع نشر المفاتيح العامة عبر **JWKS** بدل مشاركة سر واحد (`HS256`) بين عدة خدمات. (تذكّر: التوقيع يثبت الصحة فقط — إذا حمل الرمز بيانات سرية، يجب تشفيره بـ **JWE** أو عدم وضع بيانات حساسة داخله أصلًا).
  - **Access Token** قصير جدًا (5–15 دقيقة) + **Refresh Token Rotation** مع كشف إعادة الاستخدام (Reuse Detection) لإبطال الجلسة فور الاشتباه بسرقتها، وحفظ الرموز في متصفحات الويب داخل `HttpOnly; Secure; SameSite=Strict` cookies لمنع سرقتها عبر XSS.
- **كلمات المرور (وفق NIST SP 800-63B-4 — مراجعة 2025):** حد أدنى **15 حرفًا** للمصادقة أحادية العامل و**8 حرفًا** كحد أدنى عند وجود MFA (أو Passphrases)، تشفير بـ **Argon2id** (أو bcrypt cost ≥ 12)، الفحص ضد قوائم التسريبات المعروفة (k-Anonymity)، و**عدم فرض تغيير دوري عشوائي كل 90 يومًا** ما لم يُشتبه باختراق (لأن التغيير القسري الدوري يدفع المستخدمين لاختيار كلمات مرور أضعف).
- **التفويض (Authorization):** تطبيق RBAC/ABAC على مستوى الخادم دائمًا، والتحقق الصارم من ملكية المورد في كل نقطة نهاية لمنع ثغرات **BOLA/IDOR**.

### 10.2 إدارة الأسرار وحركة الشبكة

- **إدارة الأسرار:** استخدام HashiCorp Vault أو AWS/GCP/Azure Secrets Manager، مع تدوير تلقائي للأسرار الحساسة.
- **اعتماد CI/CD بلا مفاتيح ثابتة (Keyless OIDC):** اربط GitHub Actions / GitLab CI بالسحابة عبر **OIDC Workload Identity** للحصول على رموز مؤقتة بدل تخزين مفاتيح AWS/GCP دائمة في الأسرار.
- **ترويسات الأمان الأساسية (HTTP Security Headers):** فرض `Strict-Transport-Security (HSTS)`، و`Content-Security-Policy (CSP)`، و`X-Content-Type-Options: nosniff`، و`CORS` بقائمة نطاقات صريحة (لا `*` مع `Credentials`).

### 10.3 خريطة التحصين وفق OWASP Top 10:2025

| # | التصنيف (OWASP Top 10:2025) | الضابط الهندسي الإلزامي |
|---|---|---|
| **A01** | Broken Access Control | RBAC/ABAC + تحقق ملكية المورد في كل طلب + Deny-by-default |
| **A02** | Security Misconfiguration | Hardening + CIS Benchmarks + تعطيل debug/endpoints الافتراضية |
| **A03** | Software Supply Chain Failures | SBOM (CycloneDX/SPDX) + Lockfiles + OIDC + Cosign + Dependabot/Renovate |
| **A04** | Cryptographic Failures | TLS 1.3 + AES-256-GCM + Argon2id + عدم استخدام MD5/SHA1/ECB |
| **A05** | Injection | Prepared Statements / Parameterized Queries + التحقق الصارم من المخطط |
| **A06** | Insecure Design | جلسات Threat Modeling (STRIDE) قبل البناء + حدود معدل ومنطق آمن |
| **A07** | Authentication Failures | Passkeys/MFA + Rate Limiting + Refresh Token Rotation |
| **A08** | Software or Data Integrity Failures | التحقق من التواقيع الرقمية + SLSA Provenance + حماية CI Pipelines |
| **A09** | Security Logging and Alerting Failures | Structured Logs دون PII + تنبيهات شذوذ + حفظ غير قابل للتعديل |
| **A10** | Mishandling of Exceptional Conditions | Fail-closed عند الأخطاء الأمنية + معالجة استثناءات شاملة دون كشف Stack Traces |

### 10.4 أمان الحاويات والامتثال

- فحص الصور قبل النشر عبر `Trivy` أو `Grype`، ومنع الصور ذات الثغرات الحرجة.
- تشغيل الحاويات بمستخدم غير جذر (`non-root`)، نظام ملفات للقراءة فقط (`readOnlyRootFilesystem: true`)، وصور خفيفة (`Distroless` أو `Chainguard` أو `Alpine` محدثة). **تنبيه التوافق:** صور `Distroless` لا تتضمن `wget` ولا shell — عند اعتمادها احذف تعليمة `HEALTHCHECK` واعتمد مسابر Kubernetes للصحة (التفصيل في قالب `docs/06-DEVOPS.md`).
- **الامتثال:** مطابقة `GDPR` (خصوصية البيانات وحق الحذف)، `PCI-DSS` (عدم تخزين بيانات البطاقات إلا عبر مزود مرخص مثل Stripe)، و`HIPAA` أو الأنظمة المحلية حسب القطاع.

### 10.5 الخصوصية التشغيلية: DSAR وجدول الاحتفاظ بالبيانات (Privacy Ops)

الامتثال القانوني (القسم 30.1) يحتاج مسارًا تشغيليًا قابلًا للإثبات، لا عبارة سياسة:

- **سجل المعالجات (RoPA):** جدول حي في `docs/05-SECURITY.md`: الغرض، الأساس القانوني، الفئات، فترة الاحتفاظ، المعالجون الفرعيون (Subprocessors) مع عقود DPA سارية.
- **مسار DSAR (الوصول/التصحيح/الحذف/النقل):** تذكرة موثقة → تحقق هوية صارم (بلا كشف معلومات عبر مسار التحقق نفسه) → تنفيذ آلي عبر أمر `privacy erase/export` مسجل في التدقيق → رد خلال المهلة القانونية (30 يومًا GDPR؛ والمدد الأقصر عند تقريره محليًا) → **إشعار بقواعد الاحتفاظ القانونية** (ما لا يُحذف ولماذا).
- **الحذف الفعلي:** الحذف المنطقي لا يكفي؛ **Crypto-Shredding** لمفاتيح التشفير لكل مستخدم يجعل بياناته في النسخ الاحتياطية غير قابلة للاستعادة فعليًا (يرتبط بالقسم 12.3) — مع سجل يثبت وقت التدمير.
- **جدول الاحتفاظ (Retention Schedule) الإلزامي:**

| فئة البيانات | الاحتفاظ الافتراضي | الأساس | طريقة الإزالة |
|---|---|---|---|
| سجلات التطبيق (Logs) | 30–90 يومًا | تشخيص وحوادث | حذف آلي بالـ TTL + لا PII أصلًا (القسم 11) |
| سجلات التدقيق الأمني | 12–24 شهرًا (أو وفق النظام المحلي [..]) | تحقيق وحماية | أرشفة مقيدة ثم تدمير |
| بيانات الحساب النشط | مدة العلاقة التعاقدية | تنفيذ الخدمة | حذف + Crypto-Shredding عند الإغلاق |
| نسخ احتياطية | [وفق سياسة PITR — القسم 12.6] | استمرارية | دورة حياة النسخة + مفتاح المستخدم |

> القيم بين `[...]` تُثبت وفق القطاع والقانون المطبق (القسم 30.1) قبل الإطلاق — لا تُترك افتراضية.

### 10.6 إدارة الثغرات والاستثناءات والتدقيق

| الخطورة (CVSS v4.0 مع قابلية الاستغلال) | مهلة الإصلاح |
|---|---|
| مستغلة فعليًا (مثل المدرجة في CISA KEV) | 72 ساعة (مقترح) |
| Critical | 7 أيام |
| High | 30 يومًا |
| Medium | 90 يومًا |
| Low | 180 يومًا (مقترح) |

- **بدء المهلة:** من أول كشف آلي أو استلام بلاغ، لا من فتح التذكرة.
- **بوابة الإطلاق:** لا إطلاق مع ثغرة Critical أو High مفتوحة إلا باستثناء مكتوب (قالب 36.3) بمالك وضابط تعويضي وتاريخ انتهاء لا يتجاوز المهلة أعلاه. بعد انتهاء المهلة يُمنع الإطلاق، عدا الإصدار الذي يعالجها.
- **سجل التدقيق:** كل دخول إداري وتغيير صلاحيات ووصول لبيانات حساسة، غير قابل للتعديل ولا تؤخذ منه عينات.
- **تدوير المفاتيح ومراجعة الصلاحيات:** مفاتيح التوقيع كل 90 يومًا (مقترح)، ومراجعة صلاحيات الإنتاج ربع سنويًا، وإلغاء فوري عند مغادرة العضو.
- **Dependency Confusion وTyposquatting:** حجز أسماء الحزم الداخلية، وتثبيت مصدر السجل، وملفات قفل، ومراجعة كل اعتمادية جديدة.
- **نمذجة التهديدات:** STRIDE لكل ميزة حساسة قبل التنفيذ (`docs/14-THREAT-MODEL.md`).

---

## 11. المراقبة والملاحظة المتقدمة (Observability & OpenTelemetry)

الهدف ليس جمع بيانات كثيرة، بل الإجابة على **"لماذا تعطل النظام؟"** خلال دقائق دون تخمين:

- **المعيار الموحد (OpenTelemetry):** توحيد جمع الإشارات الثلاث (**Traces, Metrics, Logs**) + **Continuous Profiling** لاختناقات المعالج والذاكرة.
- **نشر السياق (Trace Propagation):** تمرير معرّف التتبع (`traceparent` وفق W3C) عبر بوابة الـ API والخدمات وطوابير الرسائل (`Kafka`/`RabbitMQ`/`SQS`) حتى قاعدة البيانات.
- **السجلات المهيكلة (Structured JSON Logging):**
  - تتضمن دائمًا: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `request_id`, `duration_ms`.
  - **تنقيح PII إلزاميًا:** إخفاء كلمات المرور، التوكنات، الإيميلات، وأرقام الهواتف تلقائيًا قبل كتابة السجل.
- **مقاييس RED / USE ومنع انفجار الكاردينالية:** راقب Rate, Errors, Duration؛ ولا تضع معرّفات غير محدودة (مثل `user_id` أو `request_id`) داخل `Metric Labels` حتى لا ينهار خادم Prometheus.
- **التنبيه المبني على الأعراض (SLO Burn-Rate Alerting):** نبّه المهندسين عند استنزاف Error Budget أو تأثر المستخدم الفعلي (عبر RUM مثل Sentry/Datadog)، لا عند كل ارتفاع مؤقت في CPU.

### 11.1 سياسة التنبيه ومعدل الاستهلاك (Burn Rate)

| معدل الاستهلاك | النافذة الطويلة | نافذة التأكيد | من ميزانية 30 يومًا | الإجراء |
|---:|---|---|---:|---|
| 14.4× | ساعة | 5 دقائق | 2% | استدعاء فوري |
| 6× | 6 ساعات | 30 دقيقة | 5% | استدعاء |
| 1× | 3 أيام | 6 ساعات | 10% | تذكرة |

قيم ابتدائية من دليل Google SRE تُضبط لكل خدمة. ويبقى خارج SLO ما يلزم تنبيهه: الأمن، وشذوذ التكلفة والميزانية، وفشل النسخ الاحتياطي، وقرب انتهاء الشهادات، ونفاد السعة. **لكل تنبيه مالك وRunbook وإجراء.**

### 11.2 العينات والاحتفاظ والكاردينالية والتكلفة

- **العينات (مقترح):** 10% من التتبعات السليمة، و100% من تتبعات الأخطاء (يتطلب Tail Sampling)، ولا عينات لسجلات التدقيق.
- **الكاردينالية (مقترح):** حد 10,000 سلسلة نشطة لكل مقياس مع تنبيه عند 80%.
- **التكلفة (مقترح):** ميزانية شهرية للمراقبة لا تتجاوز 10% من تكلفة البنية، تُراجع شهريًا.

---

## 12. إدارة البيانات وقواعد البيانات والترحيل الآمن (Data, DB & Zero-Downtime Migrations)

### 12.1 الترحيل بدون توقف (Zero-Downtime Schema Migrations — Expand-Contract)

لا تعدّل عمودًا أو تحذفه مباشرة في الإنتاج أثناء تشغيل نسخة قديمة من التطبيق! طبّق نمط **Expand → Migrate → Contract**:
1. **Expand:** أضف العمود/الجدول الجديد (Nullable أو بقيمة افتراضية) مع Dual-write من التطبيق.
2. **Migrate (Backfill):** انسخ البيانات التاريخية على دفعات صغيرة (`Batching`) دون قفل الجدول.
3. **Switch & Contract:** انقل القراءة للعمود الجديد، ثم احذف الكود القديم أولًا، وبعد استقرار النشر احذف العمود القديم في ترحيل لاحق.
- أنشئ الفهارس في PostgreSQL باستخدام `CREATE INDEX CONCURRENTLY` دائمًا في الإنتاج لتجنب إيقاف عمليات الكتابة.

### 12.2 الأداء، الفهرسة، وتجنب الاختناقات

- **تجميع الاتصالات (Connection Pooling):** استخدام `PgBouncer` أو `RDS Proxy` لحماية قاعدة البيانات من استنزاف الاتصالات مع توسع الـ Pods أو Serverless.
- **منع استعلامات N+1:** الكشف المبكر في التطوير وCI عبر مراقبة عدد الاستعلامات لكل طلب، واستخدام `JOIN` أو `DataLoader` أو التحميل المسبق الواعي.
- **الترقيم (Pagination):** اعتمد **Cursor / Keyset Pagination** (`WHERE id > last_id LIMIT 20`) للجداول الكبيرة، واحصر `OFFSET` في الصفحات الصغيرة الثابتة.
- **الاستعادة إلى نقطة زمنية (PITR):** تفعيل WAL Archiving في PostgreSQL مع اختبار دوري لوقت الاستعادة الفعلي.

### 12.3 المعاملات الموزعة والتخزين المؤقت المتقدم

- **Transactional Outbox Pattern:** لحفظ التغيير في قاعدة البيانات وإصدار الحدث لطابور الرسائل ذريًا (Atomically) دون فقدان رسائل أو حالات متضاربة، مع **Idempotent Consumers** و**Dead Letter Queue (DLQ)** للرسائل الفاشلة.
- **Saga Pattern:** للعمليات طويلة الأمد بين خدمات متعددة عبر إجراءات تعويضية (Compensating Transactions) بدل Distributed 2PC البطيئة.
- **التخزين المؤقت (Caching):** حماية القاعدة من **Cache Stampede** (عبر Singleflight / Mutex Locking أو Early Expiration)، وتجنب تخزين بيانات حساسة أو مفاتيح بلا `TTL` مناسب.
- **دورة حياة البيانات والخصوصية:** فصل PII أو تشفيرها بمفتاح خاص لكل مستخدم لتسهيل حق الحذف عبر **Crypto-Shredding** أو إخفاء الهوية (Anonymization).

### 12.4 تعدد المستأجرين وعزل البيانات (Multi-Tenancy & SaaS Isolation)

لأي منتج SaaS، قرار العزل قرار معماري لا يُرتجل:

| النموذج | متى يُعتمد | التكلفة/الحدود |
|---|---|---|
| **صفوف مشتركة + RLS (Row-Level Security)** | الافتراضي لأغلب SaaS — أرخص تشغيلًا وأسهل هجرة | يتطلب انضباطًا صارمًا: `tenant_id` في كل جدول وفهرس |
| **Schema لكل مستأجر** | مستأجرون كبار بخصوصيات مخطط | هجرات متعددة الـ Schemas مكلفة؛ عددها يفجر زمن النشر |
| **قاعدة بيانات لكل مستأجر** | امتثال صارم أو عزل أداء كامل | أعلى تكلفة تشغيل؛ يحتاج أتمتة Provisioning/Drift كاملة |

- **RLS إجباريًا عند اختياره:** سياسة على كل جدول + `SET app.tenant_id` عبر اتصال مخصص بعد التحقق من الجلسة؛ حساب الدخول للهجرات يكون دورًا مقيدًا يُفتح فقط في مهمة الهجرة ويُغلق بعدها (لا bypass دائم).
- **فهارس مركبة تبدأ بـ `tenant_id`** في كل استعلام مستأجر-نطاق، وفحص آلي في CI لخطة أي استعلام جديد على جداول المستأجرين (لا Seq Scan عابر للمستأجرين).
- **حماية الجوار المزعج (Noisy Neighbor):** حصة لكل مستأجر (Rate Limit + سقف تخزين + Fair-share على طوابير المعالجة) مع قياس استهلاك لكل مستأجر (Unit Economics — القسم 14) وحالة تقييد موثقة للمستأجر المتجاوز.
- **عزل الاختبار إلزامي:** اختبار آلي يثبت أن جلسة المستأجر A لا ترى ولا تلمس بيانات B (Testcontainers + RLS مفعلة) — يرتبط بوابة القسم 16 و`engineering-policy.yml`.
- **التشفير الاختياري لكل مستأجر:** مفتاح تشفير مخصص للمستأجرين المطلوبين (BYOK) يجعل تخصيص الحذف (القسم 10.5) فوريًا بالتدمير.

### 12.5 قائمة تحقق الترحيل بلا توقف (مع التراجع لكل مرحلة)

| المرحلة | شرط العبور | التراجع |
|---|---|---|
| 1. Expand | المخطط الجديد مضاف والكود القديم يعمل | حذف العنصر الجديد |
| 2. Dual Write | الكتابة في القديم والجديد مقاسة | إيقاف الكتابة الجديدة بعلم ميزة |
| 3. Backfill | دفعات صغيرة مع مراقبة الأقفال وتأخر النسخ | إيقاف المهمة واستئنافها لاحقًا |
| 4. Validate | مقارنة الأعداد والعينات أو المجاميع دون فروق | العودة إلى 3 |
| 5. Switch Reads | مقاييس الأخطاء والزمن مستقرة | إعادة القراءة للقديم بعلم ميزة |
| 6. Contract | لا قراءة ولا كتابة للقديم خلال دورة نشر كاملة | **غير قابل للتراجع** — نسخة احتياطية متحققة قبله |

تُجرَّب القائمة على Staging بنسخة مموهة قبل الإنتاج، ويبقى مسار `lock_timeout` مفعّلًا في كل `ALTER`.

### 12.6 النسخ الاحتياطي والتعافي (PITR / DRP)

| الفئة (5.2) | RPO (مقترح) | RTO (مقترح) | اختبار الاستعادة |
|---|---|---|---|
| Tier 0 | ≤ دقيقة | ≤ 15 دقيقة | ربع سنوي |
| Tier 1 | ≤ 5 دقائق | ≤ ساعة | ربع سنوي |
| Tier 2 | ≤ ساعة | ≤ 4 ساعات | نصف سنوي |
| Tier 3 | ≤ 24 ساعة | ≤ 24 ساعة | سنوي |

قاعدة 3-2-1 مع نسخة **غير قابلة للتعديل** (Immutable) بحساب منفصل لمقاومة برامج الفدية. الزمن المقاس في التجربة هو المعتمد، لا المخطط.

---

## 13. جودة الكود والأتمتة وبوابات الدمج (Code Quality, CI Gates & Automation)

- **التحليل الساكن وبوابات الجودة (Quality Gates):** ربط `SonarQube` أو `Semgrep` ومنع الدمج في الفرع الرئيسي عند ظهور أخطاء أمنية حرجة، أو انخفاض التغطية، أو تراجع قابلية الصيانة.
- **الصرامة في الأنواع والتنسيق (Linting, Formatting & Strict Typing):**

| اللغة / المنصة | التنسيق والفحص | فحص الأنواع الصارم |
|---|---|---|
| TypeScript / JS | ESLint + Prettier (أو Biome) | `tsc --noEmit` (`strict: true`) |
| Python | Ruff (Lint + Format) | `mypy --strict` أو `pyright` |
| Go | `gofmt` + `golangci-lint` | مترجم Go الصارم + `go vet` |
| Java / Kotlin | Checkstyle / Spotless / ktlint | التحقق أثناء البناء + SpotBugs |

- **فحص الأسرار والاعتماديات في كل PR:** تشغيل `gitleaks` أو `trufflehog` (كـ pre-commit وCI) لمنع تسريب أي سر، وتشغيل `Snyk` / `Trivy` / `Dependabot` / `Renovate` تلقائيًا.
- **إدارة الديون التقنية:** لا ديون تقنية خفية؛ كل اختصار متعمد يُسجّل في نظام التذاكر بوسم `tech-debt` ويربط بميزانية زمنية لمعالجته (مثال: 15% من طاقة كل Sprint).

### 13.1 حوكمة تراخيص الاعتماديات (License Compliance)

تسرب ترخيص مقيد (GPL/AGPL) في منتج تجاري خطر قانوني صامت يكتشف متأخرًا؛ الفحص إذًا بوابة، لا توصية:

- **قوائم معتمدة:** `Allow`: MIT / BSD-2/3 / Apache-2.0 / ISC / 0BSD. `مراجعة`: LGPL / MPL / EPL / SSPL / Elastic (تعتمد على طريقة الربط والتوزيع). `ممنوع دون إذن قانوني`: GPL / AGPL في المنتج التجاري الموزع — و**AGPL مصيدة خاصة للـ SaaS** (بند الشبكة يجعل تقديم الخدمة «توزيعًا»).
- **بوابة CI:** `license-checker` (Node) أو `pip-licenses` + `dependency-license-report` أو `go-licenses` — أي اعتمادية خارج القائمة تفشل البوابة ما لم تُعتمد في ملف `licenses-allowlist.yml` موقّع بمراجعة قانونية.
- **SBOM يضم الترخيص:** ملف SPDX (القسم 13.5) يحمل حقل ترخيص كل حزمة — مرجع الجاهزية الرسمي عند أي استحواذ أو تدقيق.
- **ترخيص منتجك:** MIT للبساطة والانتشار؛ **Apache-2.0** عندما يهمك صندوق الحماية القانوني: منحة براءات صريحة، بند NOTICE إجباري، وتعريف دقيق للمساهمات — الخيار الافتراضي للمؤسسات والمنتجات الحساسة.

### 13.2 بوابات الدمج حسب مستوى المشروع (القسم 34)

| البوابة | أساسي | قياسي | كامل |
|---|:---:|:---:|:---:|
| Lint وTypecheck واختبارات الوحدة | ✅ | ✅ | ✅ |
| فحص الأسرار والاعتماديات | ✅ | ✅ | ✅ |
| اختبارات التكامل وفحص SAST | — | ✅ | ✅ |
| SBOM وتوقيع الصور وفحص التراخيص | — | ✅ | ✅ |
| وصولية `axe-core` (عند وجود واجهة) | — | ✅ | ✅ |
| DAST واختبارات الأداء والطفرة | — | — | ✅ |

### 13.3 اختبارات الأمان الآلية (SAST / SCA / DAST)

SAST (مثل Semgrep) وSCA وفحص IaC والحاويات على كل PR، وDAST (مثل OWASP ZAP) على Staging قبل الإصدار، واختبار اختراق كل 6 أشهر للأنظمة في المستوى الكامل.

### 13.4 تأمين خط CI نفسه

- **ثبّت كل GitHub Action بالـ SHA الكامل لا بالوسم.** في مارس 2026 أُعيد توجيه وسوم `aquasecurity/trivy-action` من `0.0.1` إلى `0.34.2` إلى شيفرة تسرق الأسرار (CVE-2026-33634)، وكان `@0.28.0` المستخدم في 3.2.0 ضمنها. إن شغّل أي خط هذه الوسوم خلال 19–20 مارس 2026 فدوّر كل سر كان متاحًا له.
- أقل صلاحية لكل `job`، ولا أسرار لطلبات الدمج القادمة من Forks.

### 13.5 سلامة سلسلة التوريد (SBOM / Cosign / SLSA)

SBOM بصيغة SPDX أو CycloneDX **للصورة المنشورة نفسها**، وتوقيع بالـ digest لا بالوسم، وشهادة منشأ (Provenance) وفق SLSA v1.2 بمستوى Build L2 على الأقل (مقترح)، والتحقق من التوقيع عند النشر لا عند البناء فقط.

---

## 14. إدارة التكاليف السحابية واقتصاديات الوحدة (FinOps & Unit Economics)

- **اقتصاديات الوحدة (Unit Economics):** لا تقس التكلفة كفاتورة شهرية عمياء؛ قسها بالنسبة لقيمة العمل: **التكلفة لكل مستخدم نشط**، **التكلفة لكل 1,000 طلب API**، و**تكلفة AI Tokens لكل عملية**.
- **الوسوم الإلزامية (Mandatory Tagging):** فرض وسوم (`env`, `service`, `owner`, `cost-center`) عبر IaC (Terraform/OpenTofu) ورفض إنشاء موارد غير موسومة.
- **تحسين الإنفاق الآلي:**
  - **Right-sizing** بناءً على استهلاك الـ 30 يومًا الفعلية، مع استخدام معالجات ARM/Graviton حيث أمكن لرفع الأداء وتقليل التكلفة.
  - مزيج ذكي من **Savings Plans / Reserved Instances** للأحمال الثابتة، و**Spot Instances** لمهام المعالجة الخلفية والـ CI Workers.
  - إيقاف أو تقليص بيئات Dev/Staging تلقائيًا خارج أوقات الدوام، وتطبيق **Lifecycle Policies** لنقل السجلات والنسخ القديمة لتخزين بارد (Cold/Archive Storage).

---

## 15. إدارة الحوادث والاستجابة السريعة (Incident Management & SRE)

### 15.1 مصفوفة خطورة الحوادث (Severity Matrix)

| المستوى | التعريف والأثر | زمن الاستجابة | وتيرة تحديث أصحاب المصلحة |
|---|---|---:|---|
| **SEV0 / P0** | توقف كامل للخدمة أو اختراق أمني مؤكد | فوري (< 5 د) | كل 15–30 دقيقة |
| **SEV1 / P1** | تعطل ميزة رئيسية أو تأثر > 20% من المستخدمين | 15 دقيقة | كل 30–60 دقيقة |
| **SEV2 / P2** | تدهور أداء محدود أو وجود حل بديل (Workaround) | 1 ساعة | كل 4 ساعات |
| **SEV3 / P3** | خلل طفيف غير مؤثر على سير العمل | يوم عمل | ضمن التحديث اليومي |

### 15.2 القيادة، التنبيه الصحي، والتعلم بلا لوم

- **أدوار واضحة أثناء الأزمة:** **Incident Commander** (ينسق القرارات ولا ينغمس في التنفيذ التقني)، **Ops Lead** (ينفذ المعالجة والاستعادة)، و**Scribe / Comms Lead** (يوثق الخط الزمني ويحدّث صفحة الحالة Status Page).
- **مكافحة إرهاق المناوبة (Alert Fatigue):** أي تنبيه لا يتطلب تدخلًا بشريًا فوريًا يُحوَّل إلى تذكرة أو لوحة متابعة ويُحذف من PagerDuty/Opsgenie.
- **تحليل ما بعد الحادث (Blameless Postmortem):** يُعقد خلال 48–72 ساعة من الحل للحوادث P0/P1، يركّز على فشل الأنظمة والضوابط لا لوم الأفراد (باستخدام 5 Whys)، وينتج مهام وقائية مجدولة بمُلكية وتاريخ محدد.

### 15.3 الإخطار عند خرق البيانات

أي SEV0 يمس بيانات شخصية يُبلَّغ لمسؤول حماية البيانات فورًا. تحت GDPR: إخطار الجهة المشرفة خلال 72 ساعة من العلم بالخرق، وإخطار المتأثرين عند ارتفاع الخطر. مهل القوانين المحلية (القسم 30.1) يؤكدها المستشار القانوني وتُكتب في Runbook قبل الإطلاق.

---

## 16. الاختبار المتقدم وضمان الجودة (Advanced Testing & Quality Gates)

تجاوز "وهم التغطية" (Coverage Theater) عبر هرم اختباري متوازن ومضاد للهشاشة:

- **اختبارات الوحدات (Unit Tests):** سريعة ومنعزلة (< 100ms)، تركّز على منطق العمل والحالات الحدية.
- **اختبارات التكامل الحقيقية (Integration via Testcontainers):** اختبار الاستعلامات، الكاش، والهجرات ضد حاويات PostgreSQL/Redis حقيقية بدل Mocks مضللة.
- **اختبارات العقود (Contract Testing):** استخدام **Pact** أو التحقق الآلي من عقود **OpenAPI/AsyncAPI** لضمان عدم كسر التوافق بين Backend وFrontend أو بين الخدمات المصغرة.
- **اختبارات E2E المركّزة وإمكانية الوصول:** استخدام **Playwright** لتغطية رحلات المستخدم الحرجة فقط (لتفادي بطء الـ CI) مع دمج فحوصات **`axe-core`** لاكتشاف أخطاء WCAG آليًا.
- **اختبارات الطفرة (Mutation Testing):** استخدام `Stryker` (JS/TS) أو `mutmut` (Python) دوريًا على الوحدات الحرجة للتأكد من أن الاختبارات تكتشف الأخطاء المنطقية فعلًا لا تنفذ الأسطر شكليًا فقط.
- **اختبارات الأداء المستمرة والفوضى (Performance & Chaos):** تشغيل `k6` في CI قبل الإصدارات الكبرى لاكتشاف تراجع الأداء، وحقن أعطال محكومة عبر `Chaos Mesh` في Staging، واختبارات اختراق دورية كل 6 أشهر.
- **قاعدة منع الهشاشة (Anti-Flakiness):** يُمنع استخدام `sleep()` العشوائي في الاختبارات؛ استبدله بالانتظار على الأحداث والحالة، وتجميد الساعة الزمنية (Clock Mocking)، وعزل بيانات كل اختبار.

---

## 17. التوثيق وإدارة المعرفة (Documentation & Knowledge Management)

- **التوثيق كـ Code (Docs as Code):** حفظ جميع الوثائق في مستودع Git بجانب الكود ومراجعتها في نفس الـ Pull Request لأي ميزة أو تعديل معماري.
- **سجل القرارات المعمارية (ADRs):** توثيق القرارات الكبرى وخياراتها البديلة ومبرراتها ونتائجها في `docs/11-ADR/` كي لا يتكرر الجدل أو يُعاد كسر قرار مدروس بعد سنة.
- **المخططات ككود (Diagrams as Code):** استخدام **Mermaid** أو **C4 Model** داخل ملفات Markdown لتحديث الرسوم المعمارية وERD تلقائيًا عند المراجعة.
- **توثيق الواجهات آليًا (API-First):** توليد عقود `OpenAPI 3.1` (لـ REST) و`AsyncAPI` (للأحداث) مباشرة من الكود أو كعقد يولّد الكود والاختبارات.
- **ملكية الكود (CODEOWNERS) وكتالوج الخدمات:** ملف `.github/CODEOWNERS` لتحديد مراجعي كل وحدة تلقائيًا، واعتماد بوابة مثل **Backstage** في المؤسسات الكبيرة لتجميع الخدمات وأصحابها وأدلة تشغيلها.

---

## 18. التعاون الفعال وسير العمل الهندسي (Collaboration & Git Workflow)

- **استراتيجية الفروع:** اعتماد **Trunk-Based Development** مع فروع قصيرة العمر (< يومين) مدعومة بـ **Feature Flags** لإطلاق الميزات تدريجيًا وإيقافها فوريًا دون إعادة نشر؛ أو **Git Flow** فقط للمنتجات ذات الإصدارات المعلّبة المتعددة.
- **حماية الفروع وجودة المراجعة:**
  - حظر الدفع المباشر لـ `main`؛ فرض Pull Requests، وموافقة مراجع واحد على الأقل (أو اثنين للتغييرات الحساسة/الأمنية)، ونجاح جميع فحوصات CI.
  - إبقاء حجم الـ PR صغيرًا ومركّزًا (**يُفضّل < 300–400 سطر معدل**) لرفع دقة المراجعة وسرعة الدمج.
- **Commits موحّدة وموقّعة:** الالتزام بـ **Conventional Commits** (`feat:`, `fix:`, `docs:`, `refactor:`) لأتمتة سجل التغييرات والإصدارات (Semantic Release)، مع تفعيل توقيع الـ Commits (GPG/SSH Signing).
- **بروتوكول المراجعة والذكاء الاصطناعي:** الرد بلطف وموضوعية على الكود لا الشخص، والالتزام بـ SLA للمراجعة (مثلًا < 24 ساعة)، مع الإفصاح الواضح عندما يكون جزء كبير من الـ PR مولَّدًا بأدوات AI وتوضيح كيف جرى التحقق منه.

---

## 19. الأداء المتقدم للويب وواجهات البرمجة (Web & API Performance Engineering)

### 19.1 مؤشرات تجربة الويب (Core Web Vitals)

| المؤشر | ما يقيسه | الهدف الأخضر (Good) |
|---|---|---:|
| **LCP** (Largest Contentful Paint) | سرعة ظهور أكبر عنصر مرئي | `< 2.5s` |
| **INP** (Interaction to Next Paint) | استجابة الواجهة لنقرات وإدخالات المستخدم | `< 200ms` |
| **CLS** (Cumulative Layout Shift) | الثبات البصري ومنع قفز العناصر أثناء التحميل | `< 0.1` |

### 19.2 تقنيات التحسين العملي (Frontend & Backend)

- **أداء الواجهة:** تقسيم الحزم البرمجية (Code Splitting) حسب المسار، فرض **Bundle Size Budgets** في CI، تحسين الخطوط (`font-display: swap` + Subsetting)، حجز أبعاد الصور (`width`/`height` أو `aspect-ratio`) لمنع CLS، واستخدام `fetchpriority="high"` لصورة الـ Hero مع `Lazy Loading` لما دونها.
- **أداء الشبكة والـ API:**
  - تفعيل بروتوكولات **HTTP/2 و HTTP/3** وضغط الاستجابات بـ **Brotli** أو **zstd**.
  - الاستفادة من التخزين المؤقت على الحافة (`CDN Edge Caching`) عبر ترويسات `Cache-Control`, `ETag`, و`stale-while-revalidate`.
  - نقل المهام الثقيلة (توليد PDF، إرسال بريد، معالجة صور/فيديو، تقارير كبرى) إلى **Background Workers** فورًا مع إرجاع `202 Accepted` ومعرّف تتبع للمهمة.

### 19.3 الاتصال اللحظي: Webhooks الآمنة وسياسة الإيقاف (Webhooks & Deprecation)

- **الإصدار الآمن (صادر):** توقيع **HMAC-SHA256** بترويسة `X-Signature` + `X-Timestamp` بغلاف ±5 دقائق (إبطال Replay) + `X-Event-Id` للتفرّد؛ التسليم **at-least-once** فالمستهلك يجب أن يكون Idempotent؛ إعادة المحاولة exponential حتى 24 ساعة ثم DLQ مع لوحة فشل وتنبيه.
- **الاستقبال الآمن (وارد):** التحقق من التوقيع **قبل** أي معالجة أو دخول طابور؛ لا اعتماد على IP Allowlist وحده؛ رفض أي payload بلا توقيع أو بغلاف زمني منتهٍ بالرمز `401` مع تسجيله (لا `200`: المرسل سيعدّه تسليمًا ناجحًا فتضيع رسائل صحيحة عند خطأ في السر).
- **عقد موثق:** كل Webhook موثق في `docs/03-API.md` (الأحداث، الحمولة، خطة إعادة المحاولة، إجراء الدوران السري للتواقيع) — الدوران: سر مزدوج بتداخل فترة إعادة التوقيع.
- **سياسة الإيقاف المنضبطة (Deprecation & Sunset):** إعلان مسبق بترويسات **`Deprecation`** (RFC 9745) و**`Sunset`** (RFC 8594) بتاريخ محدد + إشعار مباشر للمستهلكين المسجلين + أدلة هجرة؛ إصدارات API تحمل جدول إيقاف ≥ 6 أشهر، وبعد الانتهاء: `410 Gone` بجسم يشرح المسار البديل (وفق صياغة الأخطاء RFC 9457 — القسم 19.4).
- **حدود الاستعلامات الثقيلة:** GraphQL: `Query Complexity` + `Depth Limit` + **Persisted Queries** للعملاء المعتمدين؛ gRPC: `Deadline Propagation` إجباري وممنوع streaming بلا حد أقصى للرسائل.

### 19.4 عقد الـ API الموحد

- **التكرار الآمن:** `Idempotency-Key` للعمليات غير المتكررة النتيجة (`POST`/`PATCH`) ذات الأثر، مع ربط المفتاح ببصمة الطلب ومدة حفظ معلنة.
- **الترقيم:** Cursor بحد أقصى 100 عنصر.
- **الإيقاف:** إشعار لا يقل عن 6 أشهر مع ترويستي `Deprecation` و`Sunset`.
- **الأخطاء:** `application/problem+json` (RFC 9457) مع الامتدادين `code` و`request_id`، ولا يُكشف Stack Trace (المثال في `docs/03-API.md`).

---

# 📄 الجزء الثالث: إطار التوثيق الشامل للمشروع (Comprehensive SDD Framework)

إطار عمل قياسي لتوثيق التصميم الهندسي لأي مشروع برمجي قبل البدء بالتنفيذ أو عند استلام نظام قائم، يضمن الوضوح المجهري والاتساق بين المنتج والأمن والبنية التحتية والتشغيل. استخدمه كمرجع لتعبئة ملف `docs/01-SDD.md` في مشروعك.

---

## 20. قالب الوثيقة التصميمية العشري (The 10-Section SDD Template)

### 20.1 صفحة العنوان والبيانات الأساسية (Title & Metadata)

- **اسم المشروع:** [اسم المشروع]
- **إصدار الوثيقة:** `[v1.0.0]`
- **تاريخ آخر تحديث:** `[YYYY-MM-DD]`
- **مالك المشروع / مدير المنتج:** `[الاسم]`
- **قائد الفريق التقني / المهندس المعماري:** `[الاسم]`
- **حالة المشروع:** `[قيد التخطيط (Draft) / قيد المراجعة (Review) / مُعتمد (Approved) / قيد التطوير / مُطلق]`
- **تصنيف الأهمية (SLO Tier):** `[Tier 0 / Tier 1 / Tier 2 / Tier 3]`
- **المنصة المستهدفة:** `[Web, iOS, Android, Desktop, API, Cloud]`

### 20.2 الملخص التنفيذي (Executive Summary)

- **وصف مختصر:** ما الذي يفعله النظام في 3–5 أسطر واضحة؟
- **المشكلة والحل:** ما الفجوة أو الألم الذي يعالجه المشروع؟ ولماذا هذا الحل هو الأنسب؟
- **الجمهور المستهدف:** الشرائح والأدوار الرئيسية للمستخدمين.
- **مؤشرات النجاح (KPIs & Business Outcomes):** كيف يُقاس نجاح المشروع رقميًا بعد الإطلاق؟

### 20.3 النطاق واللا-أهداف والمتطلبات (Scope, Non-Goals & Requirements)

**حدود النطاق (Scope Boundaries):**
- **داخل النطاق (In-Scope):** الميزات والمكونات المشمولة في هذا الإصدار.
- **خارج النطاق واللا-أهداف (Out-of-Scope / Non-Goals):** ما تقرر تأجيله أو استبعاده صراحة لمنع زحف النطاق (Scope Creep).

**المتطلبات الوظيفية (Functional Requirements — FR):**
- قائمة مُرقّمة وقابلة للاختبار، مثال:
  - `FR-01`: يتمكن المستخدم من تسجيل الدخول عبر Passkey أو البريد الإلكتروني مع تفعيل MFA للحسابات الإدارية.
  - `FR-02`: يدعم النظام تنفيذ طلبات الدفع مع منع التكرار عبر `Idempotency-Key`.

**المتطلبات غير الوظيفية (Non-Functional Requirements — NFR):**
- **الأداء:** `p95 < 200ms` للقراءة، `p99 < 500ms` للعمليات الأساسية.
- **الموثوقية والتوافر:** وفق تصنيف SLO (مثل `99.95%` مع RPO `5 دقائق` وRTO `ساعة`).
- **قابلية التوسع:** عدد المستخدمين المتزامنين المستهدف، والحد الأقصى للطلبات/ثانية (RPS) مع استراتيجية التوسع الأفقي.
- **إمكانية الوصول والتدويل:** WCAG 2.2 AA ودعم كامل للعربية (RTL/Bidi) والإنجليزية (LTR).

### 20.4 الحزمة التقنية والمعمارية (Tech Stack & Architecture)

**الحزمة التقنية (Technology Stack):**
- **الواجهة الأمامية:** اللغة، الإطار (مثل Next.js/React)، إدارة الحالة (TanStack Query + Zustand)، ونظام Design Tokens.
- **الواجهة الخلفية:** اللغة، الإطار (مثل NestJS/FastAPI/Go)، وبروتوكول العقود (REST/OpenAPI 3.1، GraphQL، gRPC).
- **قواعد البيانات والتخزين:** PostgreSQL 17+، Redis للكاش والأقفال الموزعة، وتخزين الكائنات (S3-compatible) للملفات.
- **البنية التحتية والذكاء الاصطناعي (إن وُجد):** Kubernetes/Docker، مزود السحابة، وطبقة AI Gateway + Evals.

**المعمارية وتدفق البيانات:**
- **النمط المعماري المختار:** (Modular Monolith / Microservices / Event-Driven) مع رابط قرار `ADR` المبرر للاختيار.
- **مخطط السياق والمكونات (C4 / Mermaid):** [إدراج المخطط].
- **تدفق البيانات وأنماط الصمود:** كيف تمر الطلبات، وأين تُطبَّق Timeouts وCircuit Breakers وOutbox Pattern؟
- **الاعتماديات الخارجية:** بوابات الدفع، البريد، مزودو LLM — مع خطة Fallback عند تعطل كل طرف ثالث.

### 20.5 التصميم المجهري والبيانات والعقود (Microscopic Design, Data & APIs)

- **هيكلة المشروع (Directory Structure):** أسلوب التقسيم (Feature-based / Clean Architecture Layers) ومعايير التسمية.
- **تصنيف البيانات (Data Classification):** تصنيف الحقول إلى (`Public`, `Internal`, `Confidential`, `Restricted/PII`) وتحديد سياسة التشفير والاحتفاظ والحذف.
- **تصميم قاعدة البيانات:** مخطط ERD، الفهارس (B-Tree, GIN, Partial, BRIN)، وخطة الترحيل بدون توقف (Expand-Contract).
- **عقود الـ API والأحداث:** Base URL، المصادقة، الترقيم بـ Cursor، التوحيد عبر `RFC 9457 Problem Details`، ورابط ملف `openapi.yaml`.

### 20.6 الأمان والخصوصية والامتثال (Security, Privacy & Compliance)

- **إدارة الهوية والوصول (IAM):** OAuth 2.1 + PKCE، Passkeys، توقيع JWT (`ES256`/`EdDSA`)، وRBAC/ABAC مع حماية BOLA/IDOR.
- **تحصين النظام (OWASP Top 10:2025 & AI Security):** إدارة الأسرار (Vault/KMS)، ترويسات CSP/HSTS، وضوابط Prompt Injection إذا تضمن المشروع ميزات AI.
- **نمذجة التهديدات (Threat Model):** ملخص جلسة STRIDE للميزات الحساسة.
- **الامتثال:** GDPR / PCI-DSS / HIPAA / الأنظمة الوطنية لحماية البيانات.

### 20.7 العمليات، الأعلام التشغيلية، والنشر (DevOps, Feature Flags & Rollout)

- **خط CI/CD و OIDC:** مراحل Lint، Typecheck، الاختبارات، SAST/SCA، فحص الأسرار، SBOM، وتوقيع الصور عبر Cosign دون مفاتيح سحابية ثابتة.
- **البيئات المعزولة:** Local، Preview/CI، Staging، Production.
- **استراتيجية الإطلاق والتراجع:** استخدام **Feature Flags** و**Blue-Green / Canary Deployments** وخطة Rollback مجرّبة.
- **النسخ الاحتياطي والتعافي (DRP):** جدول WAL/Incremental/Full Backup مع RTO/RPO وموعد اختبار الاستعادة الدوري.

### 20.8 الاختبار والمراقبة وضمان الجودة (Testing, QA & Observability)

- **استراتيجية الاختبار:** Unit (> 80%)، Integration (Testcontainers)، Contract (Pact/OpenAPI)، E2E + `axe-core`، Performance (`k6`).
- **المراقبة (OpenTelemetry):** التتبع الموزع (`traceparent`)، السجلات المهيكلة JSON دون PII، RUM، وتنبيهات SLO Burn Rate.

### 20.9 إدارة المشروع والصيانة (Project Management & Maintenance)

- **منهجية العمل:** Trunk-Based Development + Scrum/Kanban + ميزانية معالجة الديون التقنية.
- **خارطة الطريق (Roadmap):** الإصدار الأول (MVP / v1.0) ثم المراحل اللاحقة (`v1.1`, `v2.0`).
- **إدارة الإصدارات والمساهمة:** Semantic Versioning (`Major.Minor.Patch`) + Conventional Commits + `CONTRIBUTING.md`.

### 20.10 الملاحق (Appendices)

- **قاموس المصطلحات (Glossary):** توحيد مفاهيم العمل (Ubiquitous Language) بين الفريق التقني وفريق المنتج.
- **المراجع والروابط:** روابط ملفات `ADR`، وثيقة `API`، لوحات المراقبة، والمعايير المرجعية.
- **سجل التغييرات للوثيقة (Document Changelog):** تتبع كل تحديث وتاريخه والمسؤول عنه.

### 💡 أفضل ممارسات كتابة الـ SDD ونجاحها

1. **Docs as Code:** احفظ التوثيق في مجلد `/docs` داخل مستودع Git نفسه ليُراجع في الـ Pull Requests بنفس صرامة الكود.
2. **اجعلها وثيقة حيّة (Living Document):** الوثيقة المتقادمة أخطر من غياب التوثيق لأنها تضلّل الفريق.
3. **استخدم Diagrams as Code:** ارسم المخططات بـ `Mermaid` أو `C4/PlantUML` لتُراجَع نصيًا في `git diff` دون صور قديمة غير قابلة للتعديل.
4. **اذكر البدائل المرفوضة:** القيمة الحقيقية في التصميم ليست فقط "ماذا اخترنا؟" بل "لماذا رفضنا البدائل الأخرى؟".

---

# 📚 الجزء الرابع: حزمة التوثيق العالمية لأي مشروع برمجي (Universal Software Documentation Kit — 31 ملفًا)

حزمة توثيق متكاملة من **31 ملفًا** مصاغة بمعايير المؤسسات الكبرى وجاهزة للاستخدام الفوري في أي مشروع (ويب، موبايل، سطح مكتب، API، نظام موزع، أو خدمة ذكاء اصطناعي). انسخ الهيكل التالي، واستبدل الحقول الموضوعة بين `[الأقواس المربعة]` ببيانات مشروعك، ثم احذف ما لا ينطبق من ملفات `docs/` — أو ولّد الشجرة كاملة بأمر واحد عبر `bootstrap_docs.py` (القسم 29.1).

---

## 21. هيكل الحزمة (Documentation Folder Structure)

```text
project-root/
│
├── README.md                          # (1) نظرة عامة ودليل البدء السريع
├── CHANGELOG.md                       # (2) سجل التغييرات (Keep a Changelog)
├── CONTRIBUTING.md                    # (3) دليل المساهمة ومعايير الـ PR
├── CODE_OF_CONDUCT.md                 # (4) مدونة السلوك (Contributor Covenant 3.0)
├── SECURITY.md                        # (5) سياسة الإبلاغ الأمني (Root Security Policy)
├── LICENSE                            # (6) ترخيص المشروع (MIT)
├── AGENTS.md                          # (22) تعليمات وكلاء البرمجة بالذكاء الاصطناعي
├── .env.example                       # (29) قالب البيئة المحلية (قيم وهمية)
├── compose.yaml                       # (30) خدمات التطوير المحلية
├── .dockerignore                      # (31) استبعاد سياق البناء
├── .github/                           # (24-28) حوكمة GitHub و CI
│   ├── CODEOWNERS
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml
│   │   └── feature_request.yml
│   └── workflows/
│       └── ci.yml
│
└── docs/
    ├── 01-SDD.md                      # (7) وثيقة تصميم البرمجيات
    ├── 02-ARCHITECTURE.md             # (8) الوثيقة المعمارية والمخططات
    ├── 03-API.md                      # (9) توثيق واجهات برمجة التطبيقات
    ├── 04-DATABASE.md                 # (10) تصميم قاعدة البيانات والهجرات
    ├── 05-SECURITY.md                 # (11) استراتيجية الأمان الداخلية والتفصيلية
    ├── 06-DEVOPS.md                   # (12) دليل الحاويات و Kubernetes و CI/CD
    ├── 07-TESTING.md                  # (13) استراتيجية الاختبار وضمان الجودة
    ├── 08-UI-UX.md                    # (14) دليل التصميم و WCAG 2.2 و RTL/Bidi
    ├── 09-USER-GUIDE.md               # (15) دليل المستخدم النهائي
    ├── 10-ADMIN-GUIDE.md              # (16) دليل المدير والمشرف
    ├── 11-ADR/                        # (17) سجل القرارات المعمارية
    │   └── 0001-template.md
    ├── 12-RUNBOOKS.md                 # (18) أدلة التشغيل للاستجابة للحوادث
    ├── 13-ONBOARDING.md               # (19) دليل انضمام المطورين الجدد
    ├── 14-THREAT-MODEL.md             # (20) نموذج التهديدات (STRIDE)
    ├── 15-I18N-ARABIC.md              # (21) التوطين العربي المتقدم
    └── 16-AI-GOVERNANCE.md            # (23) حوكمة أنظمة الذكاء الاصطناعي
```

---

## 22. الملفات الجذرية (Root Files)

### 22.1 الملف 1: `README.md`

````markdown
# 🚀 [اسم المشروع]

> وصف مختصر للمشروع في سطر واحد — ما الذي يفعله، ولمن، وما القيمة التي يقدّمها.

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Coverage](https://img.shields.io/badge/coverage-85%25-green)
![License](https://img.shields.io/badge/license-MIT-blue)
![Version](https://img.shields.io/badge/version-1.0.0-orange)

---

## 📖 نظرة عامة

**[اسم المشروع]** هو [نوع المشروع: منصة سحابية / API / تطبيق ويب / مكتبة] يهدف إلى [الهدف الرئيسي].
تم بناؤه وفق معمارية [Modular Monolith / Microservices / Clean Architecture] لخدمة [الجمهور المستهدف] بموثوقية عالية وأمان افتراضي.

---

## ✨ الميزات الرئيسية

- ✅ [الميزة الأولى — مع القيمة المقدمة للمستخدم]
- ✅ [الميزة الثانية]
- ✅ [الميزة الثالثة]

---

## 🛠️ الحزمة التقنية (Tech Stack)

| الطبقة | التقنية | الإصدار الموصى به |
|--------|---------|-------------------|
| الواجهة الأمامية | [React / Next.js / Vue] | [الإصدار] |
| الواجهة الخلفية | [Node.js / NestJS / FastAPI / Go] | [Node 24 LTS / Python 3.12+] |
| قاعدة البيانات | [PostgreSQL] | [>= 17] |
| التخزين المؤقت | [Redis / Valkey] | [>= 7.2] |
| البنية التحتية | [Docker / Kubernetes / Terraform] | [Docker 27+ / K8s 1.31+] |

---

## 🚀 البدء السريع (Quick Start)

### المتطلبات الأساسية

- Node.js `>= 24 LTS` (أو اللغة المعتمدة في المشروع)
- Docker & Docker Compose `>= 27`
- PostgreSQL `>= 17` (أو عبر الحاويات أدناه)

### التثبيت والتشغيل المحلي

```bash
git clone https://github.com/[org]/[repo].git
cd [repo]
cp .env.example .env            # عدّل المتغيرات المطلوبة
docker compose up -d db redis   # تشغيل قواعد البيانات محليًا
npm ci
npm run migrate
npm run dev
```

### التحقق من التشغيل

افتح المتصفح على `http://localhost:3000` أو افحص جاهزية الخادم:

```bash
curl -fsS http://localhost:3000/healthz
```

---

## 📚 خريطة التوثيق التفصيلي

| الملف | الغرض |
|-------|-------|
| [docs/01-SDD.md](docs/01-SDD.md) | وثيقة التصميم والمتطلبات (SDD) |
| [docs/02-ARCHITECTURE.md](docs/02-ARCHITECTURE.md) | المعمارية، تدفق البيانات، وأنماط الصمود |
| [docs/03-API.md](docs/03-API.md) | عقود واجهات البرمجة ومعايير الأخطاء |
| [docs/04-DATABASE.md](docs/04-DATABASE.md) | مخطط البيانات والفهارس والترحيل الآمن |
| [docs/05-SECURITY.md](docs/05-SECURITY.md) | استراتيجية الأمان، IAM، و OWASP 2025 |
| [docs/06-DEVOPS.md](docs/06-DEVOPS.md) | الحاويات، Kubernetes، و CI/CD |
| [docs/07-TESTING.md](docs/07-TESTING.md) | استراتيجية الاختبار وبوابات الجودة |
| [docs/08-UI-UX.md](docs/08-UI-UX.md) | نظام التصميم و WCAG 2.2 و دعم RTL |
| [docs/09-USER-GUIDE.md](docs/09-USER-GUIDE.md) | دليل المستخدم النهائي والميزات |
| [docs/10-ADMIN-GUIDE.md](docs/10-ADMIN-GUIDE.md) | دليل المدير والعمليات الإدارية |
| [docs/11-ADR/0001-template.md](docs/11-ADR/0001-template.md) | سجل القرارات المعمارية |
| [docs/12-RUNBOOKS.md](docs/12-RUNBOOKS.md) | أدلة التعامل مع الحوادث |
| [docs/13-ONBOARDING.md](docs/13-ONBOARDING.md) | دليل يومك الأول للمطورين الجدد |
| [docs/14-THREAT-MODEL.md](docs/14-THREAT-MODEL.md) | نموذج التهديدات STRIDE لكل ميزة حرجة |
| [docs/15-I18N-ARABIC.md](docs/15-I18N-ARABIC.md) | سياسات التوطين العربي والأرقام والتقويم |
| [docs/16-AI-GOVERNANCE.md](docs/16-AI-GOVERNANCE.md) | حوكمة أنظمة الذكاء الاصطناعي في الإنتاج |
| [AGENTS.md](AGENTS.md) | تعليمات وكلاء البرمجة بالذكاء الاصطناعي |

---

## 🧪 الاختبارات وفحص الجودة

```bash
npm run lint           # فحص التنسيق والأسلوب
npm run typecheck      # فحص الأنواع الصارم
npm run test           # اختبارات الوحدة
npm run test:int       # اختبارات التكامل (Testcontainers)
npm run test:e2e       # اختبارات الرحلات الحرجة
npm run test:coverage  # تقرير التغطية
```

---

## 🤝 المساهمة والأمان

- نرحب بمساهماتكم! يرجى قراءة [دليل المساهمة](CONTRIBUTING.md) و[مدونة السلوك](CODE_OF_CONDUCT.md).
- للإبلاغ عن ثغرات أمنية بسرية، راجع [سياسة الأمان](SECURITY.md) ولا تفتح Issue عامًا.

---

## 📞 التواصل

| العنصر | التفاصيل |
|--------|----------|
| المطوِّر / المالك | [اسم المطوّر أو الجهة] |
| البريد الإلكتروني | [contact@example.com] |
| الهاتف | [رقم التواصل] |

---

## 📜 الترخيص

هذا المشروع مرخص بموجب رخصة [MIT License](LICENSE).
````

---

### 22.2 الملف 2: `CHANGELOG.md`

````markdown
# سجل التغييرات (Changelog)

جميع التغييرات الملحوظة في هذا المشروع تُوثَّق في هذا الملف.
يتبع التنسيق معيار [Keep a Changelog v1.1.0](https://keepachangelog.com/en/1.1.0/)،
ويلتزم المشروع بنظام [Semantic Versioning](https://semver.org/).

---

## [Unreleased]

### Added
- ميزات جديدة قيد التطوير قبل الإصدار القادم.

### Changed
- تحسينات وتعديلات على سلوك حالي.

### Fixed
- إصلاحات أخطاء برمجية.

---

## [1.0.0] - YYYY-MM-DD

### Added
- ✨ الإطلاق الأولي لـ [اسم المشروع].
- ✨ إضافة المصادقة عبر Passkeys و OAuth 2.1 + PKCE.
- ✨ إضافة توثيق OpenAPI 3.1 ومراقبة OpenTelemetry.

### Changed
- ♻️ تحسين استعلامات البحث عبر فهرس جزئي وتخزين مؤقت بـ Redis.

### Deprecated
- ⚠️ سيتم إيقاف المسار `/v1/legacy-auth` في الإصدار `2.0.0`.

### Removed
- 🗑️ إزالة إعدادات التوافق القديمة غير المدعومة.

### Fixed
- 🐛 إصلاح حالة سباق (Race Condition) عند معالجة الطلبات المتزامنة.

### Security
- 🔒 ترقية الاعتماديات وإغلاق ثغرة [CVE-XXXX-XXXX].

---

[Unreleased]: https://github.com/[org]/[repo]/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/[org]/[repo]/releases/tag/v1.0.0
````

---

### 22.3 الملف 3: `CONTRIBUTING.md`

````markdown
# 🤝 دليل المساهمة (Contributing Guide)

شكرًا لاهتمامك بالمساهمة في **[اسم المشروع]**! 🎉
نهدف إلى جعل المساهمة واضحة وسريعة وعالية الجودة للجميع.

---

## 📜 مدونة السلوك

بمشاركتك هنا فإنك تلتزم بـ [مدونة السلوك (Code of Conduct)](CODE_OF_CONDUCT.md).

---

## 🐛 الإبلاغ عن الأخطاء والاقتراحات

- **للأخطاء البرمجية:** تأكد من عدم وجود Issue مكرر، ثم أرفق: الوصف، خطوات إعادة الإنتاج بدقة، السلوك المتوقع مقابل الفعلي، البيئة/الإصدار، والسجلات أو لقطات الشاشة (خالية من الأسرار).
- **للثغرات الأمنية:** ⚠️ **لا تفتح Issue عامًا**؛ راجع [SECURITY.md](SECURITY.md).
- **لاقتراح ميزة:** وضّح المشكلة، الحل المقترح، البدائل التي فكرت بها، وما إذا كانت متوافقة عكسيًا (Backward Compatible).

---

## 🔧 سير عمل المساهمة (Workflow)

### 1. تجهيز المستودع محليًا

```bash
git clone git@github.com:[org]/[repo].git
cd [repo]
# إذا كنت تساهم عبر Fork:
git remote add upstream git@github.com:[org]/[repo].git
```

### 2. إنشاء فرع قصير العمر

```bash
git checkout -b feat/[short-description]
# أو للإصلاحات والتوثيق:
git checkout -b fix/[short-description]
git checkout -b docs/[short-description]
```

### 3. رسائل الـ Commit (Conventional Commits)

نلتزم بصيغة [Conventional Commits](https://www.conventionalcommits.org/):

```text
feat(auth): support passkey login flow
fix(orders): prevent duplicate charge on retry
docs(api): document cursor pagination parameters
test(users): add integration tests for soft delete
refactor(billing): extract idempotency middleware
chore(deps): update postgresql driver to latest patch
```

---

## 📐 معايير الكود والتوثيق

- **التنسيق والفحص التلقائي:** التزم بأدوات المشروع المفعّلة في CI (`ESLint/Prettier/tsc` للـ TS/JS، أو `Ruff/mypy` للـ Python، أو `golangci-lint` للـ Go).
- **الأنواع والتسمية:** التزم الصرامة في الأنواع وتجنّب `any` أو تجاهل الأخطاء الصامت.
- **التعليقات:** اشرح **لماذا (Why)** اتُّخذ هذا القرار أو القيد الخفي، لا إعادة سرد **ماذا** يفعل السطر.
- **قواعد البيانات:** أي تغيير مخطط يجب أن يكون متوافقًا مع النشر بدون توقف (Expand-Contract) وقابلًا للتراجع.
- **الإفصاح عن الذكاء الاصطناعي:** إذا استعنت بأداة AI لتوليد جزء جوهري من الـ PR، اذكر ذلك في وصف الـ PR وأكد أنك راجعت الكود واختبرته وفهمته بالكامل.

---

## 📋 قائمة التحقق قبل فتح Pull Request

- [ ] حجم الـ PR مركّز وصغير قدر الإمكان (< 400 سطر معدل إن أمكن).
- [ ] البناء وفحص الأنواع والتنسيق تمر محليًا دون تحذيرات.
- [ ] أُضيفت اختبارات للميزة أو لإصلاح الخلل (Unit / Integration) وكلها ناجحة.
- [ ] لم تُضف أي مفاتيح سرية، رموز وصول، أو بيانات عملاء حقيقية.
- [ ] تم تحديث التوثيق ذي الصلة (`README` / `OpenAPI` / `ADR`) في نفس الـ PR.
- [ ] في واجهات المستخدم: تم التحقق من RTL/LTR وإمكانية الوصول وحالات Loading/Error.

---

## 🔍 عملية المراجعة والـ SLA

- نسعى لمراجعة الـ PRs خلال **24–48 ساعة عمل**.
- تتطلب التغييرات العادية موافقة **مراجع واحد**، والتغييرات الحساسة (الأمان، البنية التحتية، هجرات DB) موافقة **مراجعين اثنين** ومالك الكود عبر `CODEOWNERS`.
- جميع فحوصات CI الإلزامية يجب أن تكون خضراء قبل الدمج.

---

## 📞 التواصل

- البريد الإلكتروني: `[contact@example.com]`
- قناة النقاش: `[GitHub Discussions / Slack #project-dev]`
````

---

### 22.4 الملف 4: `CODE_OF_CONDUCT.md`

````markdown
# مدونة السلوك للمساهمين (Code of Conduct)

## تعهدنا

نتعهد بصفتنا أعضاءً ومساهمين ومشرفين بجعل المشاركة في مجتمع هذا المشروع تجربة آمنة، مرحّبة،
وعادلة للجميع، دون تمييز على أساس الخلفية، العمر، المستوى التعليمي أو المهني، الإعاقة، العرق،
الجنسية، الدين، أو الهوية الشخصية. نركّز على **الأثر الفعلي للسلوك** لا مجرد النية.

---

## السلوكيات المُشجَّعة

- ✅ احترام غرض المجتمع ومساحات النقاش، والالتزام بالنقاش التقني الموضوعي.
- ✅ التواصل بلطف وصدق وتقبّل وجهات النظر والخبرات المختلفة.
- ✅ تحمّل مسؤولية الأخطاء والالتزام بإصلاح الضرر عند وقوعه.
- ✅ تقديم النقد البنّاء للكود والفكرة لا للشخص، وتلقّي الملاحظات برحابة صدر.
- ✅ احترام الحدود الشخصية والمهنية المصرَّح بها فورًا.

---

## السلوكيات المرفوضة

- ❌ التحرش أو المضايقة بأي شكل (العلني أو الخاص) أو ملاحقة شخص بعد طلبه التوقف.
- ❌ الإهانات الشخصية، التصيّد (Trolling)، التنمّر، أو اللغة المهينة والتمييزية.
- ❌ مشاركة المعلومات الخاصة للآخرين (Doxxing) دون إذن صريح.
- ❌ المحتوى أو الإيحاءات غير اللائقة مهنيًا في مساحات العمل والنقاش.
- ❌ إغراق النقاشات بسلوكيات تعطيل متعمد أو ادعاء هوية مضللة لتفادي المساءلة.

---

## الإبلاغ وسريّته

إذا واجهت أو لاحظت مخالفة لهذه المدونة، أبلغ المشرفين بسرية تامة عبر:
- 📧 البريد الإلكتروني: `[contact@example.com]`

تُراجع جميع البلاغات بعدالة وسرية تامة، ولا يُسمح بأي انتقام بحق المبلِّغ حسن النية.

---

## مسار المعالجة وتصحيح الأثر (Enforcement Ladder)

| المستوى | طبيعة المخالفة | الإجراء | خطوة الإصلاح المطلوبة |
|---|---|---|---|
| **1. توجيه/تنبيه** | سلوك غير مناسب طفيف أو غير مقصود | تنبيه خاص وتوضيح الأثر | الإقرار والالتزام بتعديل السلوك |
| **2. تحذير رسمي** | مخالفة واضحة أو تكرار بعد تنبيه | تحذير مكتوب وموثق | اعتذار مناسب وتصحيح السلوك فورًا |
| **3. إيقاف مؤقت** | مخالفة جسيمة أو نمط متكرر | تعليق المشاركة لفترة محددة | الالتزام بشروط التعليق وعدم التواصل المزعج |
| **4. حظر دائم** | إضرار مستمر، تهديد، أو استغلال مسيء | إزالة الوصول نهائيًا من كل المساحات | غير متاح في الحالات الجسيمة |

---

## النطاق والمرجعية

تنطبق هذه المدونة على مستودعات المشروع، وقنوات التواصل الرسمية، والفعاليات والتمثيل العلني للمشروع.
مُقتبسة ومحدّثة استنادًا إلى [Contributor Covenant v3.0](https://www.contributor-covenant.org/version/3/0/).
````

---

### 22.5 الملف 5: `SECURITY.md`

````markdown
# 🔒 سياسة الأمان والإبلاغ عن الثغرات (Security Policy)

## الإصدارات المدعومة حاليًا

| الإصدار | الحالة | دعم التحديثات الأمنية |
|---|---|---|
| `1.x` (الحالي) | ✅ مدعوم بالكامل | حتى إصدار `2.x` + 6 أشهر |
| `< 1.0` | ❌ غير مدعوم | يرجى الترقية فورًا |

---

## 🚨 الإبلاغ المسؤول عن ثغرة أمنية (Responsible Disclosure)

⚠️ **يُمنع منعًا باتًا فتح Issue عام أو Pull Request عام يكشف تفاصيل ثغرة أمنية.**

### القنوات الآمنة للإبلاغ

1. **ميزة الإبلاغ الخاص في GitHub (المفضلة):** عبر تبويب `Security > Advisories > Report a vulnerability` في المستودع.
2. **البريد الأمني المباشر:** `[security@example.com]` مع كتابة `[SECURITY]` في العنوان (واستخدام مفتاح PGP عند الحاجة: `[رابط المفتاح العام]`).

### ما يُفضّل إرفاقه في البلاغ

- وصف واضح لطبيعة الثغرة وموضعها (Endpoint / File / Component).
- خطوات إعادة الإنتاج (Proof of Concept غير مدمر).
- الأثر الأمني المحتمل، وأي مقترح للمعالجة إن وُجد.

### التزاماتنا وميثاق الحماية (Safe Harbor)

- ✅ تأكيد استلام البلاغ خلال **48 ساعة** كحد أقصى.
- ✅ تقييم أولي وتحديد درجة الخطورة خلال **5 أيام عمل**.
- ✅ خطة إصلاح وإشعار دوري بالتقدم (الثغرات الحرجة خلال 7–30 يومًا حسب التعقيد).
- ✅ **Safe Harbor:** لن نتخذ إجراءات قانونية ضد الباحثين الأمنيين حسني النية الذين يلتزمون بعدم إتلاف البيانات أو تعطيل الخدمة أو الاطلاع على بيانات مستخدمين آخرين بما يتجاوز إثبات الثغرة.
- ✅ إدراج اسمك في قائمة الشكر (Advisory Credit) بعد الإصلاح إن رغبت.

---

## 🛡️ الضوابط الأمنية الأساسية في المشروع

- 🔐 النقل المشفر عبر **TLS 1.3** وتخزين البيانات الحساسة بـ **AES-256-GCM**.
- 🔐 تجزئة كلمات المرور بـ **Argon2id** (أو bcrypt cost ≥ 12) ودعم **Passkeys / MFA**.
- 🔐 إدارة الأسرار عبر Vault / Cloud Secrets Manager وعدم حفظ أي سر في Git.
- 🔍 فحص آلي يومي للاعتماديات والحاويات (`Dependabot` + `Trivy` + `Semgrep`) وتوليد `SBOM`.

---

## مراجع معتمدة

- [OWASP Top 10:2025](https://top10.owasp.org/2025/en/)
- [OWASP Top 10 for LLM & Agentic Applications 2026](https://genai.owasp.org/)
- [CWE Top 25](https://cwe.mitre.org/top25/)
````

---

### 22.6 الملف 6: `LICENSE`

````text
MIT License

Copyright (c) [السنة] [اسم الجهة/المالك]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
````

---

### 22.7 الملف 22: `AGENTS.md` — تعليمات وكلاء البرمجة بالذكاء الاصطناعي

````markdown
# 🤖 تعليمات وكلاء البرمجة بالذكاء الاصطناعي (AI Coding Agents — AGENTS.md)

ملف تعليمات إلزامي لأي وكيل برمجة (Copilot Workspace / Claude Code / Codex / Agent مخصص) يعمل في هذا المستودع.
الوكيل **مسؤول عن قراءة هذه التعليمات قبل أول تغيير**، وتجاوزها المتعمد يُعامل كحادثة أمنية لا كخطأ أسلوب.

## 1. اقرأ قبل أن تكتب (Context First)
- قبل أي تعديل: `README.md` ثم `docs/01-SDD.md` و`docs/02-ARCHITECTURE.md` و`docs/07-TESTING.md`.
- قرارات `docs/11-ADR/` المعتمدة لا تُكسر؛ إن تعارضت المهمة مع قرار معماري فأوقف واقترح ADR جديدًا بدل الحل الالتفافي.
- الوثائق المتأثرة بالمهمة تُحدَّث في نفس الـ PR (Docs as Code — القسم 17).

## 2. أوامر البيئة المعتمدة
```bash
npm ci                     # لا npm install على CI
npm run dev                # تشغيل محلي (بعد cp .env.example .env)
npm run lint && npm run typecheck && npm run test   # قبل تسليم أي تغيير
npm run migrate            # الهجرات عبر أوامر المشروع فقط
```

## 3. الحدود الصارمة (Hard Guardrails)
- **أسرار:** لا إنشاء مفاتيح أو توكنات أو إرسال بيانات حقيقية لخدمات خارجية؛ القيم من `.env.example` وهمية دائمًا.
- **قاعدة البيانات:** التغييرات عبر هجرة Expand-Contract جديدة فقط؛ يمنع تعديل أو حذف هجرة مدمجة سابقًا.
- **بوابات الجودة:** يمنع تجاوز اختبار أو تعطيل بوابة CI «لإنجاز المهمة»؛ عند تعذر الإنجاز أوقف واشرح العائق بدل الخداع.
- **التبعيات:** لا إضافة حزمة جديدة دون ذكر السبب والترخيص في وصف الـ PR (بوابة التراخيص — القسم 13.1).
- **الملفات الحرجة:** `CODEOWNERS` و`.github/workflows/ci.yml` و`engineering-policy.yml` لا تُعدل إلا بمراجعة مالك الأمان والمنصة.
- **النطاق:** PR واحد لكل مهمة مربوطة بتذكرة؛ لا إصلاحات جانبية غير مسماة داخل PR آخر.

## 4. بروتوكول التسليم
- فرع من الفرع الرئيسي، رسائل **Conventional Commits**، وقالب PR مكتملًا (`.github/PULL_REQUEST_TEMPLATE.md`).
- حدّث `CHANGELOG.md` تحت `[Unreleased]`، ولقطات RTL/LTR عند أي أثر بصري.
- عند الغموض: افترض الخيار الأكثر أمانًا وأقل صلاحية، ووثّق الافتراض في الـ PR — لا تخترع سلوكًا غير مطلوب.

## 5. العربية والاتجاه (مشروع RTL-First)
- نصوص المستخدم عربية عبر ملفات i18n — يمنع نهائيًا النص العربي الصلب داخل الكود (بوابة Pseudo-localization — `docs/15-I18N-ARABIC.md`).
- استخدم CSS Logical Properties و`<bdi>`/`dir="auto"` للقيم المختلطة؛ لا `left`/`right` الخام.
````

---

## 23. ملفات مجلد `docs/` (Documentation Files)

### 23.1 الملف 7: `docs/01-SDD.md` — وثيقة تصميم البرمجيات

````markdown
# 📘 وثيقة تصميم البرمجيات (Software Design Document — SDD)

| البند | القيمة |
|---|---|
| **اسم المشروع** | [اسم المشروع] |
| **الإصدار** | 1.0.0 |
| **تاريخ التحديث** | YYYY-MM-DD |
| **مالك المنتج** | [الاسم] |
| **المهندس المعماري** | [الاسم] |
| **الحالة** | [قيد التخطيط / قيد المراجعة / مُعتمد / قيد التطوير / مُطلق] |
| **تصنيف التوافر** | [Tier 1 — 99.95% SLO] |

---

## 1. الملخص التنفيذي

### 1.1 وصف المشروع
[وصف مكثف في 3–5 أسطر يشرح ماهية النظام والغرض الأساسي منه.]

### 1.2 المشكلة والحل
- **المشكلة:** [ما العقبة الحالية أو التكلفة التي يعالجها المشروع؟]
- **الحل المقترح:** [كيف يحلها النظام وما القيمة المضافة؟]

### 1.3 الجمهور المستهدف
- [الشريحة الأولى — مثل: المستخدمون النهائيون]
- [الشريحة الثانية — مثل: فرق التشغيل والإدارة]

### 1.4 مؤشرات النجاح (KPIs)
| المؤشر | خط الأساس الحالي | الهدف بعد الإطلاق |
|---|---:|---:|
| زمن الاستجابة (p95) | [—] | `< 200ms` |
| نسبة التوافر (SLO) | [—] | `99.95%` |
| معدل إتمام المهمة / التحويل | [—] | `[الهدف %]` |

---

## 2. حدود النطاق واللا-أهداف

### 2.1 داخل النطاق (In-Scope)
- [الميزة/القدرة 1]
- [الميزة/القدرة 2]

### 2.2 خارج النطاق واللا-أهداف (Out-of-Scope / Non-Goals)
- [ما تم استبعاده عمدًا في هذا الإصدار لمنع تضخم النطاق]

---

## 3. المتطلبات الوظيفية (Functional Requirements)

| المعرّف | المتطلب | الأولوية | معيار القبول المختصر | الحالة |
|---|---|---|---|---|
| `FR-01` | [تسجيل الدخول وإدارة الجلسة] | عالية (P0) | [دخول ناجح خلال < 1s + MFA] | مُنفَّذ |
| `FR-02` | [الميزة الثانية] | متوسطة (P1) | [معيار قابل للاختبار] | قيد التنفيذ |

---

## 4. المتطلبات غير الوظيفية (Non-Functional Requirements)

- **الأداء:** `p95 < 200ms` لنقاط النهاية القياسية، وزمن تحميل أولي `LCP < 2.5s`.
- **التوافر والاستعادة:** التزام بنسبة SLO المختارة، مع `RPO <= 5 دقائق` و`RTO <= ساعة`.
- **قابلية التوسع:** دعم `[العدد]` طلب/ثانية مع توسع أفقي تلقائي دون حالة محلية (Stateless).
- **الأمان والخصوصية:** TLS 1.3، AES-256، الامتثال لـ OWASP Top 10:2025 وتصنيف بيانات PII.
- **إمكانية الوصول واللغة:** WCAG 2.2 AA، ودعم كامل لـ RTL/Bidi وLTR.

---

## 5. القيود، الافتراضات، والاعتماديات

- **القيود (Constraints):** [الميزانية، الجدول الزمني، المتطلبات التنظيمية، أو التقنيات الإلزامية].
- **الافتراضات (Assumptions):** [مثال: توفر مزود هوية خارجي، استقرار خدمة الدفع].
- **الاعتماديات المتبادلة:** [روابط لمستندات الأنظمة أو الفرق الأخرى المرتبطة].

---

## 6. سجل المخاطر (Risk Register)

| المخاطرة | الاحتمال | التأثير | خطة التخفيف والاستجابة |
|---|---|---|---|
| تعطل مزود خدمة خارجي | متوسط | مرتفع | تطبيق Circuit Breaker + Fallback + Queue |
| بطء استعلامات مع نمو البيانات | متوسط | مرتفع | فهارس مبكرة + اختبارات حمل `k6` + Read Replica |

---

## 7. الجدول الزمني والمعالم (Milestones)

| المرحلة | البداية | النهاية | المخرجات الرئيسية | الحالة |
|---|---|---|---|---|
| التصميم والمراجعة (`SDD` + `ADR`) | YYYY-MM-DD | YYYY-MM-DD | اعتماد التصميم المعماري | ✅ |
| التطوير والاختبار التكاملي | YYYY-MM-DD | YYYY-MM-DD | إكمال FR الأساسية وتغطية > 80% | 🔄 |
| الإطلاق التجريبي (Staging/Canary) | YYYY-MM-DD | YYYY-MM-DD | نجاح اختبارات الحمل والأمان | ⏳ |
| الإطلاق العام (GA) | YYYY-MM-DD | YYYY-MM-DD | تفعيل المراقبة وتنبيهات SLO | ⏳ |
````

---

### 23.2 الملف 8: `docs/02-ARCHITECTURE.md` — الوثيقة المعمارية

````markdown
# 🏛️ الوثيقة المعمارية (Architecture Document)

---

## 1. نظرة عامة معمارية

### 1.1 النمط المعماري المختار
- **النمط المتبع:** `[Modular Monolith / Microservices / Event-Driven / Clean & Hexagonal Architecture]`
- **المبرر الهندسي:** [لماذا هذا النمط هو الأنسب لحجم الفريق ومتطلبات التوسع والتكلفة؟] — راجع `docs/11-ADR/` للقرارات التفصيلية.

### 1.2 المخطط المعماري العام (System Context & Containers)

```mermaid
graph TD
    Client["Client / Web & Mobile"] --> Edge["CDN + WAF / Edge"]
    Edge --> GW["API Gateway (Rate Limit & JWT)"]
    GW --> App["Application Core (API & Domain)"]
    App --> DB[("PostgreSQL Primary + Read Replica")]
    App --> Cache[("Redis Cache & Locks")]
    App --> Outbox["Transactional Outbox"]
    Outbox --> Broker["Message Broker / Queue"]
    Broker --> Worker["Async Workers + DLQ"]
    App -.-> OTel["OpenTelemetry Collector"]
    Worker -.-> OTel
```

---

## 2. المكونات الرئيسية (Components)

| المكوّن | المسؤولية | التقنية | قابلية التوسع |
|---|---|---|---|
| Edge / WAF | حماية DDoS، TLS Termination، تخزين الأصول | Cloudflare / CloudFront | عالمي تلقائي |
| API Gateway | التوجيه، Rate Limiting، التحقق الأولي من الهوية | Kong / Envoy / Nginx | أفقي Stateless |
| Application Core | منطق العمل (Domain + Use Cases + Adapters) | [NestJS / FastAPI / Go] | أفقي via HPA |
| Database | التخزين العلائقي الموثوق (ACID) | PostgreSQL 17+ | Read Replicas + Pooling |
| Cache & Locks | تسريع القراءات وتنسيق Idempotency/Rate Limit | Redis / Valkey | Cluster / Sentinel |
| Async Workers | المهام الثقيلة، البريد، الفوترة، معالجة الأحداث | Queue + Workers + DLQ | أفقي حسب طول الطابور |

---

## 3. تدفق الطلب والبيانات (Request & Data Flow)

```mermaid
sequenceDiagram
    participant U as المستخدم
    participant GW as API Gateway
    participant App as App Service
    participant Cache as Redis
    participant DB as PostgreSQL
    participant Q as Outbox / Queue

    U->>GW: HTTPS Request + Bearer Token + traceparent
    GW->>GW: Rate Limit + Verify JWT (JWKS)
    GW->>App: Forward Request
    App->>Cache: Check Cache / Idempotency Key
    alt Cache Hit
        Cache-->>App: Cached Result
    else Cache Miss
        App->>DB: Parameterized Query (with Timeout)
        DB-->>App: Rows + Commit Outbox Event (if mutation)
        App->>Cache: Populate Cache (with TTL)
    end
    App-->>GW: Response (JSON / RFC 9457 Error)
    GW-->>U: HTTPS Response
    Note over DB,Q: Relay worker publishes Outbox events asynchronously
```

---

## 4. الفصل بين الطبقات (Hexagonal / Clean Architecture)

| الطبقة | المسؤولية | قاعدة الاعتمادية | أمثلة |
|---|---|---|---|
| **Domain** | القواعد الجوهرية للعمل | لا يعتمد على أي إطار أو DB | Entities, Value Objects, Domain Events |
| **Application** | تنسيق حالات الاستخدام | يعتمد على Domain و Ports فقط | Use Cases, Commands, Queries |
| **Infrastructure** | التطبيق التقني للمنافذ | يعتمد على Application/Domain | Postgres Repos, Redis, Stripe Adapter |
| **Presentation** | استقبال الطلبات وتنسيق الخرج | يستدعي Application | HTTP Controllers, GraphQL, CLI |

---

## 5. أنماط الصمود وأنماط الفشل (Failure Modes & Resilience)

| السيناريو المحتمل | الأثر المتوقع دون حماية | الآلية الهندسية المعتمدة |
|---|---|---|
| بطء أو تعطل بوابة دفع خارجية | امتلاء الخيوط وتوقف النظام كله | Timeout (3s) + Circuit Breaker + Outbox Retry |
| ضغط مفاجئ على استعلام شائع | انهيار قاعدة البيانات (Cache Stampede) | Singleflight Lock في Redis + Read Replica |
| تكرار طلب شبكة أثناء الدفع | خصم مالي مزدوج على العميل | Idempotency Key مخزّن ذريًا مع النتيجة |
| فشل مستمر في معالجة رسالة | توقف الطابور عن استهلاك الباقي | Exponential Backoff ثم نقل إلى DLQ مع تنبيه |

---

## 6. سجل القرارات المعمارية المرجعية (ADRs)

| الرقم | القرار | التاريخ | الحالة |
|---|---|---|---|
| ADR-001 | [اعتماد Modular Monolith مع حدود نطاق صارمة] | YYYY-MM-DD | ✅ مُعتمد |
| ADR-002 | [اعتماد PostgreSQL + Transactional Outbox] | YYYY-MM-DD | ✅ مُعتمد |

> التفاصيل والمبررات الكاملة في مجلد `docs/11-ADR/`.
````

---

### 23.3 الملف 9: `docs/03-API.md` — توثيق واجهات برمجة التطبيقات

````markdown
# 🔌 توثيق واجهات برمجة التطبيقات (API Documentation)

| البند | القيمة |
|---|---|
| **الإصدار الحالي** | `v1` (مستقر) |
| **Base URL** | `https://api.example.com/v1` |
| **مواصفات الآلة (OpenAPI)** | `docs/openapi.yaml` (OpenAPI 3.1) |
| **صيغة البيانات** | `application/json` (الأخطاء: `application/problem+json`) |
| **المصادقة** | `Authorization: Bearer <JWT>` أو `HttpOnly` Session Cookie |

---

## 1. الترويسات القياسية والتكرار الآمن (Standard Headers & Idempotency)

| الترويسة | الاتجاه | الغرض |
|---|---|---|
| `Authorization` | Request | رمز الوصول `Bearer <token>` |
| `Idempotency-Key` | Request (POST/PATCH) | UUID v4/v7 إلزامي في العمليات الحرجة لمنع التنفيذ المكرر |
| `X-Request-Id` / `traceparent` | Request / Response | معرّف تتبع الطلب عبر الخدمات والسجلات |
| `RateLimit-Limit` / `Remaining` / `Reset` | Response | حدود الاستهلاك المتبقية وفق مسودة IETF القياسية |

---

## 2. المصادقة وإدارة الرموز (Authentication)

### 2.1 تسجيل الدخول
```http
POST /v1/auth/login
Content-Type: application/json
```

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "correct-horse-battery-staple"
}
```

**Response `200 OK`:**
```json
{
  "access_token": "eyJhbGciOiJFUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 900
}
```
> **ملاحظة أمنية:** يُرسل `refresh_token` في تطبيقات الويب داخل Cookie من نوع `HttpOnly; Secure; SameSite=Strict` مع تفعيل Refresh Token Rotation.

---

## 3. المسارات القياسية والترقيم (Endpoints & Pagination)

### 3.1 جلب قائمة المستخدمين (Cursor Pagination — الموصى به)

```http
GET /v1/users?limit=20&cursor=eyJpZCI6IjAxOT...&search=ahmad
Authorization: Bearer <admin-token>
```

**Query Parameters:**
| المعامل | النوع | الوصف | افتراضي |
|---|---|---|---|
| `limit` | int | عدد النتائج في الصفحة (الحد الأقصى 100) | `20` |
| `cursor` | string | مؤشر الصفحة التالية مشفّرًا بـ Base64URL | `null` |
| `search` | string | تصفية بالاسم أو البريد | `null` |

**Response `200 OK`:**
```json
{
  "data": [
    {
      "id": "0193a5b0-7c10-7000-8000-000000000001",
      "name": "أحمد محمد",
      "email": "ahmad@example.com",
      "role": "user",
      "created_at": "2026-12-01T10:00:00Z"
    }
  ],
  "page_info": {
    "next_cursor": "eyJpZCI6IjAxOTNhNWIwIn0",
    "has_more": true,
    "limit": 20
  }
}
```

### 3.2 إنشاء مورد مع ضمان عدم التكرار (`Idempotency-Key`)

```http
POST /v1/orders
Authorization: Bearer <token>
Idempotency-Key: 9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d
Content-Type: application/json
```

---

## 4. الصيغة الموحدة للأخطاء (RFC 9457 Problem Details)

تُعاد جميع الأخطاء بصيغة `application/problem+json` القياسية لتسهيل الربط الآلي في الواجهات:

```json
{
  "type": "https://api.example.com/errors/validation-error",
  "title": "بيانات المدخلات غير صالحة",
  "status": 422,
  "detail": "يرجى تصحيح الحقول المحددة وإعادة الإرسال.",
  "instance": "/v1/users",
  "code": "VALIDATION_ERROR",
  "request_id": "0193a5b0-7c10-7000-8000-000000000099",
  "timestamp": "2026-12-23T12:00:00Z",
  "errors": [
    {
      "field": "email",
      "reason": "invalid_format",
      "message": "صيغة البريد الإلكتروني غير صحيحة"
    }
  ]
}
```

---

## 5. رموز الحالة وحدود المعدل (Status Codes & Rate Limiting)

| الكود | المعنى | متى يُستخدم |
|---|---|---|
| `200` / `201` / `204` | OK / Created / No Content | نجاح الجلب / الإنشاء / الحذف |
| `202` | Accepted | قبول مهمة غير متزامنة في الطابور |
| `400` / `422` | Bad Request / Unprocessable | بنية غير صالحة / فشل التحقق الدلالي |
| `401` / `403` | Unauthorized / Forbidden | نقص المصادقة / نقص الصلاحية |
| `404` / `409` | Not Found / Conflict | مورد مفقود / تعارض أو تكرار |
| `429` | Too Many Requests | تجاوز حد الطلبات (مع ترويسة `Retry-After`) |
| `500` / `503` | Server Error / Unavailable | خطأ داخلي / تعذر مؤقت |

| الفئة | الحد | النافذة |
|---|---|---|
| Anonymous | 60 طلب | دقيقة |
| Authenticated | 1,000 طلب | ساعة |
| Premium / Webhook | 10,000 طلب | ساعة |
````

---

### 23.4 الملف 10: `docs/04-DATABASE.md` — تصميم قاعدة البيانات

````markdown
# 🗄️ تصميم قاعدة البيانات والترحيل الآمن (Database Design)

| البند | القيمة |
|---|---|
| **المحرك والإصدار** | PostgreSQL `17+` (أو `18`) |
| **نمط التصميم** | Normalized `3NF` مع فك تطبيع مدروس للأداء عند الحاجة |
| **الترميز والوقت** | `UTF-8` وجميع الطوابع الزمنية `TIMESTAMPTZ` بتوقيت `UTC` |
| **تجميع الاتصالات** | `PgBouncer` (Transaction Pooling) |

---

## 1. مخطط العلاقات الكامل (ERD)

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : has
    USERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : included_in

    USERS {
        uuid id PK
        string email UK
        string password_hash
        string name
        string role
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    SESSIONS {
        uuid id PK
        uuid user_id FK
        string refresh_token_hash UK
        timestamptz expires_at
        timestamptz revoked_at
    }

    PRODUCTS {
        uuid id PK
        string sku UK
        string title
        decimal unit_price
        int stock_qty
        boolean is_active
    }

    ORDERS {
        uuid id PK
        uuid user_id FK
        string idempotency_key UK
        decimal total_amount
        string status
        timestamptz created_at
    }

    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        int quantity
        decimal unit_price
    }
```

---

## 2. مثال تعريف جدول قياسي (`users`)

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| `id` | `UUID` | `PRIMARY KEY` (يفضّل UUIDv7 للتسلسل الزمني) | المعرّف الفريد |
| `email` | `CITEXT` / `VARCHAR(255)` | `NOT NULL` | البريد الإلكتروني (حساسيته مُوحّدة) |
| `password_hash` | `TEXT` | `NULL` (قد يستخدم Passkey/OAuth) | تجزئة Argon2id |
| `name` | `VARCHAR(100)` | `NOT NULL` | الاسم الكامل |
| `role` | `VARCHAR(30)` | `NOT NULL DEFAULT 'user'` | الدور الصلاحي |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | تاريخ الإنشاء |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | تاريخ آخر تحديث |
| `deleted_at` | `TIMESTAMPTZ` | `NULL` | الحذف الناعم (Soft Delete) |

**الفهارس المُوصى بها (تُنشأ في الإنتاج بـ `CONCURRENTLY`):**
```sql
CREATE UNIQUE INDEX CONCURRENTLY idx_users_email_active
    ON users (LOWER(email)) WHERE deleted_at IS NULL;

CREATE INDEX CONCURRENTLY idx_users_role
    ON users (role) WHERE deleted_at IS NULL;

CREATE INDEX CONCURRENTLY idx_users_created_at_brin
    ON users USING BRIN (created_at);
```

---

## 3. دليل اختيار الفهارس في PostgreSQL

| نوع الفهرس | الاستخدام الأمثل | مثال عملي |
|---|---|---|
| **B-Tree (الافتراضي)** | المساواة، النطاقات (`>`, `<`), الترتيب, PK/FK | `WHERE email = $1 ORDER BY created_at DESC` |
| **Partial Index** | استبعاد السجلات المحذوفة أو الحالات النادرة | `WHERE deleted_at IS NULL` أو `WHERE status = 'pending'` |
| **Covering (`INCLUDE`)** | استعلامات Index-Only دون قراءة الجدول | `CREATE INDEX ... ON orders(user_id) INCLUDE (status, total_amount)` |
| **GIN** | البحث داخل `JSONB` أو المصفوفات أو Full-Text | `WHERE metadata @> '{"tier":"pro"}'` |
| **GiST** | البيانات الجغرافية (PostGIS) أو النطاقات | استعلامات القرب الجغرافي |
| **BRIN** | جداول السجلات والزمن الضخمة المتزايدة تسلسليًا | `created_at` في جداول مليارية بحجم فهرس ضئيل جدًا |

---

## 4. استراتيجية الهجرات بدون توقف (Expand-Contract Zero-Downtime Migrations)

نستخدم `[Prisma / Alembic / Flyway / Liquibase]` مع الالتزام الصارم بـ:
- ✅ **لا تعدّل هجرة مطبّقة سابقًا** — أنشئ هجرة جديدة دائمًا.
- ✅ **توافق أمامي وخلفي:** يجب أن يعمل الكود القديم والجديد مع المخطط خلال نافذة النشر التدريجي.
- ✅ **تعديل/حذف الأعمدة عبر Expand-Contract:** أضف العمود الجديد أولًا ← اكتب للعمودين ← انقل القراءة للجديد ← احذف الكود القديم ← احذف العمود القديم في نشر منفصل.
- ✅ **منع أقفال الإنتاج:** تعيين `lock_timeout = '3s'` قبل أوامر `ALTER TABLE` واستخدام `CREATE INDEX CONCURRENTLY`.

---

## 5. النسخ الاحتياطي وقواعد التسمية

| النوع | التكرار | الاحتفاظ | الهدف |
|---|---|---|---|
| **WAL Archiving (PITR)** | مستمر | 7–14 يومًا | استعادة لأي ثانية (**RPO < 5 دقائق**) |
| **Full Snapshot** | يومي | 30 يومًا | تعافٍ سريع (**RTO <= ساعة**) |
| **Restore Drill** | ربع سنوي | موثق | اختبار الاستعادة في بيئة معزولة |

- **قواعد التسمية:** الجداول جمع `snake_case` (`order_items`)، الأعمدة مفرد `snake_case` (`user_id`)، الفهارس `idx_{table}_{columns}`، والقيود الفريدة `uq_{table}_{columns}`.
````

---

### 23.5 الملف 11: `docs/05-SECURITY.md` — استراتيجية الأمان التفصيلية

````markdown
# 🔒 استراتيجية الأمان الداخلية (Internal Security Strategy)

| البند | القيمة |
|---|---|
| **مسؤول الأمان (Security Champion)** | [الاسم] |
| **آخر مراجعة وتدقيق** | YYYY-MM-DD |
| **المرجعيات** | OWASP Top 10:2025، NIST SP 800-63B، [GDPR / PCI-DSS] |

---

## 1. المصادقة وإدارة الهوية (IAM)

### 1.1 البروتوكولات والرموز
- **المصادقة الخارجية/الحديثة:** OAuth 2.1 + PKCE و**Passkeys (WebAuthn / FIDO2)**.
- **JWT Signing (وليس Encryption):** التوقيع بخوارزميات غير متماثلة (**`EdDSA` أو `ES256` أو `RS256`**) وتوزيع المفاتيح العامة عبر **JWKS** مع تدوير مفاتيح التوقيع دوريًا.
- **عمر الرموز:** `Access Token` لا يتجاوز **15 دقيقة**؛ `Refresh Token` بمدة أقصاها 30 يومًا مع تفعيل **Refresh Token Rotation** وإبطال سلسلة الجلسة فور رصد إعادة استخدام (Token Reuse Detection).
- **تخزين الرموز في المتصفح:** داخل Cookies بخصائص `HttpOnly; Secure; SameSite=Strict` وليس `localStorage`.
- **MFA:** إلزامي لحسابات الإدارة والوصول للبنية التحتية.

### 1.2 سياسة كلمات المرور (وفق NIST SP 800-63B)
- الحد الأدنى: **15 حرفًا** للمصادقة أحادية العامل، و**8 حرفًا** كحد أدنى عند وجود MFA (وفق NIST SP 800-63B-4)، مع تشجيع الجمل السرية Passphrases حتى 64+ حرفًا.
- التجزئة (Hashing): **Argon2id** (الخيار الأول) أو `bcrypt` (cost >= 12).
- الفحص ضد كلمات المرور المسرّبة (Breached Password Check).
- **لا تغيير دوري قسري كل 90 يومًا** — التغيير يُطلب فورًا فقط عند الاشتباه بتسريب أو اختراق.

### 1.3 التفويض (Authorization)
- التحقق على مستوى الكائن في كل طلب لمنع **BOLA/IDOR** (لا تثق بمعرّف يُمرَّر من العميل دون فحص ملكية السجل في الاستعلام).
- مبدأ **Least Privilege** و**Deny-by-Default**.

---

## 2. التشفير، الأسرار، و CI/CD بلا مفاتيح ثابتة

| النطاق | التقنية والمعيار |
|---|---|
| النقل (In Transit) | **TLS 1.3** مع تفعيل **HSTS** |
| التخزين (At Rest) | **AES-256-GCM** عبر KMS مُدار |
| الأسرار (Secrets) | HashiCorp Vault / AWS Secrets Manager / Azure Key Vault |
| نشر CI/CD | **OIDC Workload Identity** (رموز قصيرة العمر دون مفاتيح AWS/GCP دائمة) |

---

## 3. مصفوفة الحماية من OWASP Top 10:2025

| # | الثغرة | الضابط المطبق في المشروع |
|---|---|---|
| `A01` | Broken Access Control | RBAC/ABAC + تحقق ملكية كل كائن + CORS مقيد |
| `A02` | Security Misconfiguration | Hardening + تعطيل debug + CSP و Security Headers |
| `A03` | Software Supply Chain Failures | SBOM (CycloneDX) + Cosign + Dependabot + Lockfiles |
| `A04` | Cryptographic Failures | TLS 1.3 + AES-256-GCM + Argon2id |
| `A05` | Injection | Parameterized Queries + التحقق الصارم بالـ Schema (Zod/Pydantic) |
| `A06` | Insecure Design | Threat Modeling (STRIDE) + Idempotency + Rate Limiting |
| `A07` | Authentication Failures | Passkeys/MFA + حماية Brute-Force + Rotation |
| `A08` | Software or Data Integrity Failures | التحقق من تواقيع الصور والـ Commits + حماية فرع `main` |
| `A09` | Security Logging and Alerting Failures | سجلات JSON منقّحة من PII + تنبيهات شذوذ + Audit Log |
| `A10` | Mishandling of Exceptional Conditions | Fail-closed + عدم كشف Stack Traces للمستخدم |

---

## 4. المراقبة الأمنية وسلسلة التوريد

- توليد **SBOM** وتوقيع صور الحاويات بـ **Cosign** في كل إصدار.
- فحص الحاويات بـ `Trivy` وحظر الصور التي تحتوي على ثغرات `CRITICAL/HIGH` قابلة للإصلاح.
- تسجيل جميع عمليات `Admin` وتعديلات الصلاحيات في **Immutable Audit Log**.
````

---

### 23.6 الملف 12: `docs/06-DEVOPS.md` — دليل النشر والتشغيل

````markdown
# ⚙️ دليل النشر والتشغيل (DevOps & Infrastructure Guide)

---

## 1. البيئات المعزولة (Environments)

| البيئة | الغرض | مصدر البيانات | النشر |
|---|---|---|---|
| **Local** | التطوير السريع | Docker Compose + Seed | يدوي محليًا |
| **Preview / CI** | فحص كل Pull Request | قاعدة بيانات مؤقتة | تلقائي عند فتح PR |
| **Staging** | التحقق النهائي و E2E و Load Test | نسخة مجهولة الهوية (Anonymized) | تلقائي عند الدمج في `main` |
| **Production** | خدمة المستخدمين الفعليين | PostgreSQL Multi-AZ + PITR | GitOps (ArgoCD) مع بوابات |

---

## 2. خط أنابيب CI/CD الآمن (Keyless OIDC)

```mermaid
graph LR
    A[Pull Request] --> B[Lint + Typecheck + Secret Scan]
    B --> C[Unit + Integration Tests]
    C --> D[SAST + Dependency Scan]
    D --> E[Build Docker + Trivy + SBOM + Cosign]
    E --> F[Deploy Staging via OIDC + E2E]
    F --> G[Canary / Blue-Green Production]
```

---

## 3. الحاويات الآمنة (Multi-Stage Production Dockerfile)

```dockerfile
# Stage 1: تثبيت جميع الاعتماديات وبناء المشروع ثم تقليص حزم التطوير
FROM node:24-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

# مرحلة التطوير المحلي (يستهدفها compose.yaml عبر target: dev)
FROM node:24-alpine AS dev
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
CMD ["npm", "run", "dev"]

# Stage 2: بيئة تشغيل خفيفة بمستخدم غير جذر
FROM node:24-alpine AS runtime
ENV NODE_ENV=production
RUN addgroup -S -g 10001 app && adduser -S -u 10001 app -G app
WORKDIR /app

COPY --from=builder --chown=app:app /app/dist ./dist
COPY --from=builder --chown=app:app /app/node_modules ./node_modules
COPY --from=builder --chown=app:app /app/package.json ./package.json

# رقم لا اسم: كي يتحقق Kubernetes من runAsNonRoot
USER 10001:10001
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -qO- http://127.0.0.1:3000/healthz || exit 1

CMD ["node", "dist/main.js"]
```

---

> **ملاحظة توافق (v3.1):** إن اعتمدت صور `Distroless` بدل `Alpine` (التوصية الأعلى في القسم 10) فاحذف تعليمة `HEALTHCHECK` من الـ Dockerfile أعلاه — فالصورة بلا `wget` ولا shell — واعتمد `livenessProbe`/`readinessProbe` على Kubernetes آليةً وحيدة للصحة.

## 4. النشر المحصّن على Kubernetes (Valid `apps/v1` + SecurityContext + PDB)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  labels:
    app.kubernetes.io/name: app
spec:
  replicas: 3
  selector:
    matchLabels:
      app.kubernetes.io/name: app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app.kubernetes.io/name: app
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        seccompProfile:
          type: RuntimeDefault
      terminationGracePeriodSeconds: 30
      containers:
      - name: app
        image: registry.example.com/org/app:1.0.0
        ports:
        - name: http
          containerPort: 3000
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop: ["ALL"]
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
        livenessProbe:
          httpGet:
            path: /healthz
            port: 3000
          initialDelaySeconds: 15
          periodSeconds: 20
          timeoutSeconds: 3
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /readyz
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 10
          timeoutSeconds: 3
          failureThreshold: 3
        volumeMounts:
        - {name: tmp, mountPath: /tmp}
      volumes:
      - {name: tmp, emptyDir: {}}
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: app-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: app
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: app
  minReplicas: 3   # أعلى من minAvailable في PDB
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

---

## 4.5 موارد الشبكة والعزل (Service / Gateway API / NetworkPolicy — Zero Trust)

```yaml
# الخدمة الداخلية — ClusterIP فقط؛ لا NodePort ولا LoadBalancer مباشر على الـ Pods
apiVersion: v1
kind: Service
metadata:
  name: app-svc
  labels: {app.kubernetes.io/name: app}
spec:
  type: ClusterIP
  selector: {app.kubernetes.io/name: app}
  ports:
  - name: http
    port: 80
    targetPort: http          # 3000 على الـ Pod
---
# Gateway API (ingress-nginx المجتمعي متقاعد منذ مارس 2026)
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: app-gateway
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod   # يتطلب تفعيل دعم Gateway API في cert-manager
spec:
  gatewayClassName: replace-with-your-gateway-class
  listeners:
  - name: https
    protocol: HTTPS
    port: 443
    hostname: app.example.com
    tls: {mode: Terminate, certificateRefs: [{name: app-tls}]}
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: {name: app-route}
spec:
  parentRefs: [{name: app-gateway}]
  hostnames: [app.example.com]
  rules:
  - backendRefs: [{name: app-svc, port: 80}]
# حدود المعدل وWAF تُضبط بسياسات المتحكم المختار أو عند الـ CDN
---
# Zero Trust: منع الولوج الافتراضي ثم سماح صريح مسمّى فقط (القسم 10.3)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: default-deny-ingress}
spec:
  podSelector: {}
  policyTypes: [Ingress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: allow-ingress-to-app}
spec:
  podSelector: {matchLabels: {app.kubernetes.io/name: app}}
  policyTypes: [Ingress]
  ingress:
  - from:
    # البوابة وPrometheus في نطاقات أخرى عادةً؛ عدّل الأسماء لبيئتك
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: gateway-system}}
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: monitoring}}
    ports: [{port: 3000, protocol: TCP}]
```

> **القاعدة:** لا اتصال مسموح إلا مسمّى بوصفه؛ اقرأ إثبات العزل من اختبار `NetworkPolicy` في CI (نمط Testcontainers مقابل منفذ محظور) لا من الرسم المعماري وحده.

## 5. GitOps واستراتيجيات النشر والتعافي

| الاستراتيجية | المزايا | العيوب | متى نعتمدها؟ |
|---|---|---|---|
| **Rolling Update** | اقتصادية وبلا توقف | تعايش مؤقت بين نسختين | الخدمات القياسية المتوافقة عكسيًا |
| **Blue-Green** | تراجع فوري (Rollback) | ضعف الموارد مؤقتًا | الأنظمة الحرجة |
| **Canary** | اختبار على 5–10% من المستخدمين | يتطلب Service Mesh/Ingress ذكيًا | الإصدارات عالية المخاطرة |

- **GitOps (ArgoCD):** مستودع الإعدادات في Git هو مصدر الحقيقة الوحيد، مع تفعيل Rollback آلي عند تدهور مقاييس الأخطاء أو زمن الاستجابة.
````

---

### 23.7 الملف 13: `docs/07-TESTING.md` — استراتيجية الاختبار

````markdown
# 🧪 استراتيجية الاختبار وضمان الجودة (Testing Strategy)

---

## 1. هرم الاختبار الحديث (Modern Testing Pyramid)

```text
          /\
         /E2E\          (10%) — Playwright + axe-core (الرحلات الحرجة)
        /------\
       /Contract\       (10%) — Pact / OpenAPI Schema Validation
      /----------\
     /Integration \     (25%) — Testcontainers (DB/Redis/Queue حقيقية)
    /--------------\
   /  Unit Tests    \   (55%) — سريعة ومعزولة + Mutation Testing دوري
  /------------------\
```

---

## 2. مستويات الاختبار وأدواتها

### 2.1 اختبارات الوحدة (Unit Tests)
- **الأداة:** `[Vitest / Jest / Pytest / Go test]`
- **السرعة:** `< 100ms` للاختبار الواحد دون اعتماد على شبكة أو قرص.
- **مثال تطبيقي (توليد تجزئة آمنة واختبار التحقق):**

```javascript
describe('PasswordHasher & UserService', () => {
  it('hashes password with Argon2id and never stores plaintext', async () => {
    const repo = createInMemoryUserRepo();
    const service = new UserService(repo, argon2Hasher);

    const user = await service.register({
      email: 'ahmad@example.com',
      password: 'correct-horse-battery-staple',
    });

    expect(user.passwordHash).not.toBe('correct-horse-battery-staple');
    expect(user.passwordHash.startsWith('$argon2id$')).toBe(true);
  });
});
```

### 2.2 اختبارات التكامل والعقود (Integration & Contract Testing)
- **Integration (Testcontainers):** تشغيل PostgreSQL 17 وRedis داخل حاويات مؤقتة في CI لاختبار الاستعلامات الفعلية والهجرات والأقفال.
- **Contract Testing (Pact / OpenAPI):** التحقق الآلي من أن الواجهة الخلفية لم تكسر عقد الاستجابة المتوقع في الواجهة الأمامية أو الخدمات المستهلكة.

### 2.3 اختبارات E2E وإمكانية الوصول (Accessibility)
- **الأداة:** `Playwright` مدمجًا مع `@axe-core/playwright` لرصد انتهاكات WCAG 2.2 AA تلقائيًا في كل رحلة حرجة (تسجيل الدخول، الشراء، لوحة التحكم).

### 2.4 اختبارات الطفرة، الأداء، والفوضى
- **Mutation Testing:** تشغيل `Stryker` أو `mutmut` على وحدات الحسابات والأمان للتأكد من فعالية الـ Assertions.
- **Load & Stress (`k6`):** اختبار الحمل قبل الإصدارات الكبرى (`1,000 RPS` مع `p95 < 200ms`).
- **Security Scanning:** `Semgrep` (SAST)، `OWASP ZAP` (DAST)، و`Trivy` (SCA/Containers).

---

## 3. قواعد منع الاختبارات الهشة (Anti-Flakiness Policy)

- ❌ يُمنع استخدام `sleep(ms)` أو `setTimeout` الثابت للانتظار؛ اعتمد الانتظار المشروط على الأحداث أو الحالة.
- ❌ يُمنع الاعتماد على بيانات إنتاج حقيقية أو ترتيب تنفيذ الاختبارات.
- ✅ ثبّت الزمن عبر Clock Mocking في اختبارات انتهاء صلاحية الجلسات والفواتير.

---

## 4. بوابات القبول في CI (Acceptance Gates)

- ✅ تغطية الشفرة الحرجة (Business Logic) `> 85%` والإجمالية `> 80%`.
- ✅ `0` ثغرات حرجة أو عالية غير مبررة.
- ✅ نجاح 100% من اختبارات العقود والرحلات الحرجة بزمن CI إجمالي `< 12 دقيقة`.
````

---

### 23.8 الملف 14: `docs/08-UI-UX.md` — دليل التصميم وتجربة المستخدم

````markdown
# 🎨 دليل التصميم وتجربة المستخدم (UI/UX & RTL Guide)

---

## 1. نظام التصميم والمتغيرات (Design Tokens & Dark Mode)

```css
:root {
  --color-primary: #2563eb;
  --color-secondary: #7c3aed;
  --color-bg-canvas: #ffffff;
  --color-bg-surface: #f8fafc;
  --color-text-primary: #0f172a;
  --color-text-muted: #475569;
  --color-success: #16a34a;
  --color-warning: #d97706;
  --color-error: #dc2626;
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 16px;
}

@media (prefers-color-scheme: dark) {
  :root {
    --color-bg-canvas: #0b1120;
    --color-bg-surface: #1e293b;
    --color-text-primary: #f8fafc;
    --color-text-muted: #94a3b8;
  }
}
```

### 1.1 الطباعة والمسافات
- **الخط العربي:** `IBM Plex Sans Arabic` أو `Cairo` أو `Tajawal` (ارتفاع السطر: `1.6` للنصوص).
- **الخط الإنجليزي والأرقام:** `Inter` مع ميزة `tabular-nums` في الجداول المالية.
- **سُلّم المسافات (4px Grid):** `4, 8, 12, 16, 24, 32, 48, 64px`.

---

## 2. هندسة الاتجاه العربي (RTL) وثنائية الاتجاه (Bidi)

### 2.1 قواعد التموضع والاتجاه
| العنصر | في واجهة LTR (الإنجليزية) | في واجهة RTL (العربية) |
|---|---|---|
| محاذاة النص الافتراضية | يسار (`start`) | يمين (`start`) |
| القائمة الجانبية الرئيسية (Sidebar) | يسار (`inline-start`) | يمين (`inline-start`) |
| موقع الشعار (Logo) | أعلى اليسار | أعلى اليمين (دون قلب رسمة الشعار) |
| أسهم الرجوع والتقدم | يسار = رجوع، يمين = تقدم | يمين = رجوع، يسار = تقدم |
| الأيقونات العالمية (بحث، قفل، إعدادات) | لا تُعكس | لا تُعكس |

### 2.2 CSS Logical Properties وعزل النصوص المختلطة
```css
/* ✅ معيار إلزامي */
.card-header {
  padding-inline-start: 16px;
  margin-inline-end: 8px;
  border-inline-start: 3px solid var(--color-primary);
  text-align: start;
}
```

```html
<html dir="rtl" lang="ar">
<!-- عزل البريد أو الكود أو رقم الهاتف داخل النص العربي -->
<p>للتواصل اتصل على <bdi dir="ltr">+000 000 000 000</bdi> أو <bdi>support@example.com</bdi></p>
```

---

## 3. حالات العناصر، الوصولية (WCAG 2.2 AA)، والحركة المسؤولة

- **الحالات الثماني لكل عنصر تفاعلي:** `Default`, `Hover`, `Focus-visible`, `Active`, `Disabled`, `Loading (Skeleton)`, `Error`, `Success`.
- **WCAG 2.2 AA:** تباين نصوص `>= 4.5:1`، حجم هدف لمس لا يقل عن `24×24px` (ويُفضّل `44×44px` على الموبايل)، وتنقل كامل بالكيبورد.
- **الحركة المسؤولة (`prefers-reduced-motion`):**

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 4. الأداء البصري واختبار قابلية الاستخدام

- **Core Web Vitals:** `LCP < 2.5s`، `INP < 200ms`، `CLS < 0.1`.
- **اختبار الاستخدام:** جلسات متابعة مع 5 مستخدمين حقيقيين لقياس معدل إتمام المهام الحرجة وزمنها قبل الإطلاق.
````

---

### 23.9 الملف 15: `docs/09-USER-GUIDE.md` — دليل المستخدم النهائي

````markdown
# 📖 دليل المستخدم النهائي (User Guide)

| البند | القيمة |
|---|---|
| **اسم التطبيق** | [اسم المشروع] |
| **الإصدار** | 1.0.0 |
| **اللغات المدعومة** | العربية (RTL) / الإنجليزية (LTR) |

---

## 1. مقدمة ومتطلبات التشغيل

**[اسم المشروع]** هو [وصف موجز في سطرين لما يقدمه التطبيق للمستخدم].
يعمل بسلاسة عبر أحدث إصدارات Chrome وFirefox وSafari وEdge، ويدعم التصفح بلوحة المفاتيح وقارئات الشاشة.

---

## 2. البدء السريع وتسجيل الدخول

1. **إنشاء حساب:** افتح صفحة التسجيل، أدخل بريدك الإلكتروني وكلمة مرور قوية (15 حرفًا فأكثر)، ثم فعّل الحساب عبر رمز التحقق.
2. **تأمين الحساب (Passkey / MFA):** يُنصح بتفعيل مفتاح المرور (Passkey) أو تطبيق المصادقة الثنائية من `الإعدادات > الأمان`.

---

## 3. الميزات الرئيسية والاختصارات

### 3.1 [الميزة الأولى]
1. انتقل إلى `[المسار في القائمة]`.
2. اضغط على زر `[الإجراء]` واملأ الحقول المطلوبة.
3. اضغط `حفظ` — ستصلك رسالة تأكيد فورية.

### 3.2 اختصارات لوحة المفاتيح المفيدة
| الاختصار | الوظيفة |
|---|---|
| `/` أو `Ctrl + K` | فتح البحث السريع |
| `Esc` | إغلاق النافذة المنبثقة الحالية |
| `Tab` / `Shift + Tab` | التنقل بين العناصر التفاعلية |

---

## 4. استكشاف الأخطاء الشائعة وحلها (Troubleshooting)

| المشكلة | السبب المحتمل | الحل السريع |
|---|---|---|
| تعذر تسجيل الدخول بعدة محاولات | تفعيل الحماية المؤقتة ضد التخمين | انتظر 15 دقيقة أو استخدم استعادة الحساب |
| بطء تحميل الصفحة | إضافة متصفح مانعة أو اتصال متقطع | جرّب التصفح الخاص أو أعد تحميل الصفحة |

---

## 5. الخصوصية، تصدير البيانات، والدعم الفني

- **تصدير أو حذف بياناتك:** من `الإعدادات > الخصوصية والبيانات` يمكنك طلب نسخة من بياناتك أو حذف الحساب نهائيًا.
- **الدعم الفني:** `[contact@example.com]` | هاتف: `[رقم الدعم]` (الأحد–الخميس، 9 صباحًا – 6 مساءً).
- **سجل التحديثات:** راجع [CHANGELOG.md](../CHANGELOG.md).
````

---

### 23.10 الملف 16: `docs/10-ADMIN-GUIDE.md` — دليل المدير والمشرف

````markdown
# 👨‍💼 دليل المدير والمشرف (Administrator Guide)

---

## 1. الوصول الآمن للوحة الإدارة

- **الرابط:** `https://admin.example.com` (مقيد عبر VPN / Zero Trust Access عند اللزوم).
- **الصلاحيات المطلوبة:** `admin` أو `super_admin` فقط مع **MFA / Passkey إلزامي** دون استثناء.

---

## 2. إدارة المستخدمين والأدوار (RBAC)

| الدور | نطاق الصلاحيات | متى يُمنح؟ |
|---|---|---|
| `super_admin` | إدارة كاملة للنظام والصلاحيات وإعدادات الأمان | لعدد محدود جدًا (2–3 أفراد للطوارئ) |
| `admin` | إدارة المستخدمين والمحتوى ومراجعة السجلات | لمديري العمليات |
| `editor` | إنشاء وتعديل المحتوى فقط | لفريق المحتوى |
| `viewer` | قراءة التقارير واللوحات فقط | للمدققين والمحللين |

---

## 3. المراقبة والتنبيهات التشغيلية

- **لوحات المراقبة:** Grafana + OpenTelemetry + Sentry RUM.
- **تنبيهات الميزانية والأداء:** تنبيه فوري عند استنزاف SLO Error Budget، أو ارتفاع معدل `5xx > 1%`، أو تجاوز ميزانية السحابة 80%.

---

## 4. النسخ الاحتياطي والتحقق الدوري

```bash
# فحص حالة النسخ الاحتياطية وآخر نقطة استعادة متاحة
./scripts/backup-status.sh

# اختبار استعادة على بيئة معزولة (إلزامي كل ربع سنة)
./scripts/restore-verify.sh --from=latest --target=staging-drill
```

> السكريبتان أعلاه **أمثلة واجهات توضيحية**؛ ابنِهما وفق خطوات النسخ والاستعادة في `docs/12-RUNBOOKS.md` (pg_dump/WAL-G) واختبرهما في CI قبل اعتمادهما للاستخدام الدوري.

---

## 5. حوكمة الأمان الإداري (وفق NIST SP 800-63B)

- استخدام **Passkeys (FIDO2)** أو كلمات مرور طويلة فريدة مع مدير كلمات مرور ومصادقة ثنائية مقاومة للتصيّد.
- **لا نفرض تغيير كلمة المرور كل 90 يومًا** ما لم يثبت تسريب أو اشتباه باختراق؛ عند الاشتباه تُبطل جميع الجلسات فورًا وتُدوّر المفاتيح.
- تسجيل جميع إجراءات الإدارة الحساسة في **Immutable Audit Log** ومراجعة قائمة `super_admin` كل 90 يومًا (Access Review).
````

---

### 23.11 الملف 17: `docs/11-ADR/0001-template.md` — سجل القرارات المعمارية

````markdown
# ADR-0001: [عنوان القرار المعماري المختصر]

| البند | القيمة |
|---|---|
| **التاريخ** | YYYY-MM-DD |
| **الحالة** | [مقترح (Proposed) / مُعتمد (Accepted) / مرفوض (Rejected) / مستبدل بـ ADR-XXXX] |
| **صاحب القرار** | [الاسم] |
| **المراجعون** | [الأسماء] |

---

## 1. السياق والمشكلة (Context)
[ما المشكلة الهندسية أو التجارية التي نواجهها؟ وما القيود الموجودة (الوقت، الميزانية، الفريق، الأداء)؟]

---

## 2. محركات القرار (Decision Drivers)
- [مثال: تقليل زمن الوصول للـ MVP خلال 6 أسابيع]
- [مثال: الحفاظ على اتساق معاملات الدفع ACID]
- [مثال: عدم زيادة عبء التشغيل على فريق من 5 مطورين]

---

## 3. الخيارات المدروسة (Considered Options)

| الخيار | المزايا | العيوب والمخاطر | التكلفة التشغيلية |
|---|---|---|---|
| **الخيار A (المختار): Modular Monolith** | بساطة النشر، معاملات ACID، سهولة التصحيح | يتطلب انضباطًا صارمًا في حدود الوحدات | منخفضة |
| **الخيار B: Microservices** | استقلالية نشر عالية للفرق الكبيرة | تعقيد الشبكات وTracing والاتساق الموزع | مرتفعة |

---

## 4. القرار المتخذ والمبررات (Decision Outcome)
**القرار:** اعتماد `[الخيار A]` لأن `[المبرر الواضح المرتبط بمحركات القرار]`.

---

## 5. التبعات والتحقق (Consequences & Confirmation)
- **الإيجابيات:** [...]
- **المقايضات والسلبيات المقبولة:** [...]
- **شروط إعادة النظر (Revisit Trigger):** [مثال: إذا تجاوز عدد الفرق 4 فرق مستقلة أو تجاوز الحمل X RPS]
- **آلية التحقق:** [مثال: فحص حدود الوحدات آليًا في CI عبر dependency-cruiser]
````

---

### 23.12 الملف 18: `docs/12-RUNBOOKS.md` — أدلة التشغيل للحوادث

````markdown
# 📕 أدلة التشغيل والاستجابة السريعة (Operational Runbooks)

> ⚠️ **قاعدة ذهبية أثناء الحادث:** شخّص أولًا ولا تُعد التشغيل بشكل أعمى قبل أخذ لقطة للسجلات والمقاييس؛ فقد تمحو آثار السبب الجذري.

---

## 1. الحادث: فشل اتصال أو بطء حاد في قاعدة البيانات

### 1.1 الأعراض
- ارتفاع أخطاء `500/503` مع رسائل `Connection pool exhausted` أو `Timeout`.

### 1.2 التشخيص الآمن أولًا
```bash
# 1. فحص حالة قاعدة البيانات وتجمع الاتصالات
pg_isready -h db.example.com
kubectl logs -l app.kubernetes.io/name=app --tail=150 | grep -i "postgres\|pool\|timeout"
# 2. فحص الاستعلامات الطويلة أو المقفولة داخل PostgreSQL (قراءة فقط)
psql "$DATABASE_URL_READONLY" -c "SELECT pid, now() - query_start AS duration, state, left(query, 80) FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC LIMIT 10;"
```

### 1.3 الاحتواء والمعالجة
1. إن كان هناك استعلام عالق (`active > 60s`) يسبّب قفلًا، أنهِ العملية المتسببة (`SELECT pg_terminate_backend(<pid>);`) بدل إعادة تشغيل الخادم بالكامل.
2. إذا سقطت النسخة الأساسية تمامًا، نفّذ الترقية للـ Read Replica الموثقة وفق إجراء Failover، ثم صعّد لـ SRE/DBA Lead إذا لم يُحل خلال **15 دقيقة**.

---

## 2. الحادث: تراجع بعد نشر جديد (Bad Release / Spike in 5xx)

### 2.1 الأعراض
- قفزة في معدل `5xx` أو `p99 Latency` مباشرة بعد دمج ونشر إصدار جديد.

### 2.2 المعالجة الفورية (خلال < 3 دقائق)
1. إذا كان النشر محكومًا بـ **Feature Flag**، عطّل الميزة فورًا دون انتظار إعادة بناء.
2. نفّذ **Rollback**. مع GitOps و`selfHeal` يُلغى `rollout undo` تلقائيًا، فالتراجع هو `git revert` في مستودع الإعدادات؛ والأمر التالي لغير GitOps فقط:
```bash
kubectl rollout undo deployment/app
kubectl rollout status deployment/app --timeout=120s
```
3. تحقق من عودة `/readyz` إلى `200 OK` وانخفاض معدل الأخطاء في Grafana لمدة 15–30 دقيقة.

---

## 3. الحادث: تراكم طابور الرسائل وامتلاء Dead Letter Queue (DLQ)

### 3.1 الأعراض
- تنبيه `Queue Lag > threshold` أو وصول رسائل حرجة إلى `DLQ`.

### 3.2 التشخيص والحل
1. افحص عيّنة من رسائل `DLQ` لتحديد هل السبب عطل مزود خارجي أم Poison Pill (رسالة تالفة).
2. إذا كان السبب عطلًا خارجيًا عابرًا وأُصلح، ارفع عدد عمال المعالجة مؤقتًا وأعد ضخ الرسائل (Replay) على دفعات محكومة (`Rate-limited Replay`).

---

## 4. الحادث: اشتباه تسريب سر أو انتهاء شهادة TLS

1. **تدوير فوري (Revoke & Rotate):** ألغِ المفتاح/التوكن المسرّب فورًا من Vault/المزود وأصدر بديلًا قبل التحقيق في مصدر التسريب.
2. **تدقيق السجلات:** راجع سجل الوصول خلال نافذة التعرض واكتب Postmortem خلال 48 ساعة.
````

---

### 23.13 الملف 19: `docs/13-ONBOARDING.md` — دليل انضمام المطورين الجدد

````markdown
# 🚀 دليل انضمام المطورين الجدد (Developer Onboarding Guide)

مرحبًا بك في الفريق! 🎉 هدف هذا الدليل أن تُشغّل المشروع محليًا وتفتح أول Pull Request لك بنجاح خلال **اليوم الأول**.

---

## 📅 قائمة مهام اليوم الأول

- [ ] استلام الصلاحيات: Git Repository، قنوات Slack/Teams، ولوحات المراقبة (Read-only مبدئيًا).
- [ ] تفعيل **MFA / Passkey** على حساب GitHub وحسابات السحابة.
- [ ] قراءة الوثائق الأساسية أدناه وفهم المعمارية وحدود النطاق.
- [ ] تشغيل المشروع محليًا ونجاح جميع الاختبارات.

---

## 🛠️ إعداد بيئة التطوير المحلية

### 1. المتطلبات الأساسية
```bash
# macOS (Homebrew)
brew install node@24 postgresql@17 redis docker

# أو Ubuntu/Debian: تأكد من تثبيت Node 24 LTS + Docker Engine + Git
```

### 2. الاستنساخ وتجهيز البيئة
```bash
git clone git@github.com:[org]/[repo].git
cd [repo]
cp .env.example .env
# ملاحظة: لا تضع مفاتيح إنتاج حقيقية في .env المحلي
```

### 3. تشغيل الاعتماديات والتطبيق
```bash
docker compose up -d db redis   # تشغيل الخدمات المحلية
npm ci
npm run migrate
npm run seed
npm run dev
```

### 4. التحقق من الصحة والاختبارات
```bash
curl -fsS http://localhost:3000/readyz
npm run lint && npm run test
```

---

## 📚 القراءات الإلزامية (بروابطها الصحيحة)

| الملف | الأهمية | متى تقرؤه؟ |
|---|---|---|
| [README.md](../README.md) | ⭐⭐⭐ | الساعة الأولى |
| [02-ARCHITECTURE.md](02-ARCHITECTURE.md) | ⭐⭐⭐ | اليوم الأول |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | ⭐⭐⭐ | قبل أول Commit |
| [05-SECURITY.md](05-SECURITY.md) و [SECURITY.md](../SECURITY.md) | ⭐⭐⭐ | الأسبوع الأول |
| [07-TESTING.md](07-TESTING.md) | ⭐⭐ | قبل كتابة أول اختبار |

---

## 🤝 ثقافة الفريق وأول مهمة لك

- **PRs صغيرة ومركّزة:** يُراجع الكود بسرعة أكبر عندما يكون الـ PR محدّد الهدف.
- **الاختبار والتوثيق مع الكود:** في نفس الـ Pull Request.
- **توثيق الأسئلة:** إذا واجهتك عقبة أثناء الإعداد، حدّث هذا الملف مباشرة في أول PR لك!

| الدور | المسؤول |
|---|---|
| Technical Lead | `[الاسم]` |
| DevOps / SRE | `[الاسم]` |
| Security Champion | `[الاسم]` |
| Product Manager | `[الاسم]` |
````

---

### 23.14 الملف 20: `docs/14-THREAT-MODEL.md` — نموذج التهديدات (STRIDE)

````markdown
# 🛡️ نموذج التهديدات (Threat Model — STRIDE)

| البند | القيمة |
|---|---|
| **النظام أو الميزة المدروسة** | [اسم النظام/الميزة] |
| **الإصدار والتاريخ** | [vX.Y — YYYY-MM-DD] |
| **المالك الأمني (Security Owner)** | [الاسم أو الدور] |
| **الحالة** | [مسودة / تحت المراجعة / معتمد — يُراجع مع كل ميزة جديدة أو تحول معماري] |

---

## 1. الأصول وأصحاب المصلحة (Assets & Stakeholders)

| الأصل | السرية (Confidentiality) | السلامة (Integrity) | التوافر (Availability) | ملاحظات |
|---|---|---|---|---|
| [بيانات اعتماد المستخدمين والتوكنات] | عالية | عالية | متوسطة | [سياق الاستخدام والتخزين] |
| [بيانات العملاء الشخصية (PII)] | عالية | عالية | عالية | [تشمل التزام قانون حماية البيانات — القسم 30] |
| [مفاتيح التشفير وأسرار النظام] | حرجة | حرجة | عالية | [Vault + تدوير آلي — القسم 10] |

## 2. حدود الثقة (Trust Boundaries)

| الحد | الوصف | آلية الرقابة على الحد |
|---|---|---|
| TB1 | [متصفح المستخدم ⇄ بوابة API العامة] | [WAF + Rate Limiting + التحقق من JWT وCSP] |
| TB2 | [خدمة الطلبات ⇄ قاعدة البيانات] | [شبكة خاصة + أقل صلاحية IAM + TLS داخلي] |
| TB3 | [نظام خارجي (بوابة دفع/Identity) ⇄ النظام] | [mTLS + Webhook Signature + Allowlist IP] |

## 3. مصفوفة STRIDE لكل عنصر رئيسي

| العنصر | S — التزوير (Spoofing) | T — العبث (Tampering) | R — التنكر (Repudiation) | I — كشف المعلومات (Info Disclosure) | D — رفض الخدمة (DoS) | E — رفع الامتياز (Elevation) | الضوابط والقرار |
|---|---|---|---|---|---|---|---|
| [واجهة تسجيل الدخول] | [سحب كلمات مرور/تكرار توكن] | [تلاعب بمعاملات الجلسة] | [نفي عملية تسجيل دخول] | [رسائل خطأ تكشف وجود الحساب] | [حملة حجب على /login] | [تجاوز MFA] | [OTP + Rate Limit + سجلات تدقيق؛ قرار: معالَج قبل الإطلاق] |
| [API الدفع] | — | [تعديل المبلغ في الطلب] | [نفي عملية دفع] | [كشف أرصدة عبر IDOR] | [قائمة طلبات متكررة] | [تصعيد دور المستخدم] | [Idempotency-Key + توقيع الطلب + فحص ملكية المورد؛ قرار: …] |

## 4. سيناريوهات الاستخدام الخبيث الأعلى خطورة (Top Abuse Cases)

| # | السيناريو | الاحتمال | الأثر | القرار (Mitigate / Avoid / Transfer / Accept) | المُخرَج والموعد |
|---|---|---|---|---|---|
| 1 | [تعداد المستخدمين عبر استجابات التسجيل] | متوسط | متوسط | Mitigate | [استجابة موحدة + تحقق متدرج — قبل الإطلاق] |
| 2 | [إساءة استهلاك ميزة LLM (Prompt Injection → تسرب PII)] | متوسط | عالٍ | Mitigate | [عزل السياق + بوابة Evals — القسم 9.2] |

## 5. بقايا المخاطر والقبول الرسمي (Residual Risks & Sign-off)

| المخاطرة المتبقية | تبرير القبول | القبول من (مالك الأصل) | المراجعة القادمة |
|---|---|---|---|
| [الخطر المتبقي بعد الضوابط] | [لماذا لا يُعالج الآن] | [الدور والاسم] | [YYYY-MM-DD] |

> **القاعدة الحاكمة:** لا يُعتمد أي إطلاق يحمل تهديدًا عالي الأثر دون ضابط مطبق ومُختبر، أو قبول موثق بالاسم من مالك الأصل. يُحدَّث هذا النموذج مع كل ميزة جديدة وتحول معماري، ويُراجع سنويًا على الأقل (يتكامل مع القسم 10 و`docs/05-SECURITY.md`).
````

---

### 23.15 الملف 21: `docs/15-I18N-ARABIC.md` — التوطين العربي المتقدم

````markdown
# 🌍 التوطين العربي المتقدم (Arabic i18n & Locale Engineering)

| البند | القيمة |
|---|---|
| **اللغات المدعومة** | [العربية (افتراضية) — الإنجليزية (ثانوية)] |
| **المنطقة الافتراضية** | [ar-JO / ar-SA / ar-EG — حسب سوق المشروع] |
| **المالك** | [الدور/الاسم] |

---

## 1. سياسات المنطقة الافتراضية (Locale Policies)

| القرار | السياسة الافتراضية | البديل الموثق |
|---|---|---|
| **الاتجاه** | RTL افتراضيًا (`dir="rtl"` على الجذر) مع فحص Bidi لكل نص مختلط | LTR للنصوص التقنية المستقلة فقط |
| **الأرقام** | الأرقام الغربية [0-9] في السياقات المالية والـ APIs والرموز | الأرقام العربية-الهندية [٠-٩] للعرض العام إن طلب العميل |
| **التقويم** | الميلادي (Gregorian) | الهجري بتقويم أم القرى عبر `Intl.DateTimeFormat('ar-SA-u-ca-islamic-umalqura')` |
| **الفصل والمقاطع** | الأسبوع يبدأ [الأحد/السبت حسب السوق]، أول يوم عمل [..] | ضبطه عبر بيانات المنطقة لا الكود |
| **العملة والتنسيق** | [ر.س / د.أ / ج.م] عبر `Intl.NumberFormat` مع عملة ISO | لا تُنسق العملات يدويًا أبدًا |

## 2. قواعد i18n الإلزامية

- **ممنوع الجمع النصي للترجمات** (concatenation): كل رسالة مفتاح مُعامَل مع placeholders — `مرحبًا {name}` لا `"مرحبًا " + name`.
- **قواعد الجمع العربية عبر ICU MessageFormat** (صفر/واحد/اثنان/قليل/كثير/آخر): `{count, plural, zero {لا رسائل} one {رسالة واحدة} two {رسالتان} few {# رسائل} many {# رسالة} other {# رسالة}}`.
- **أرقام الهواتف** عبر libphonenumber بصيغة E.164 للتخزين والعرض المحلي للواجهة.
- **النص المختلط الاتجاه** (عربي يحوي كودًا أو رقمًا إنجليزيًا) يُعزل دائمًا: `dir="auto"` على الحاويات و`<bdi>` للقيم المُدخلة من المستخدم.
- **حساسية الحروف والفرز:** الفرز العربي عبر `Intl.Collator('ar')` (يتجاهل التشكيل ويدعم الهمزات) لا عبر ترتيب UTF-8.

## 3. اختبار التوطين الوهمي (Pseudo-localization) — بوابة إلزامية قبل كل إصدار

- توسيع النص ~40%: `[Œééé ẞtřîñğ űłöñğ]` لكشف كسر الواجهات والنصوص المقصوصة.
- تعويض الأرقام: `[٠١٢٣]`، وتحويل علامات الترقيم `[+ → ؟]` لكشف أي نص صلب (hardcoded) خارج ملفات الترجمة.
- فحص آلي في CI: أي سلسلة نصية عربية داخل ملفات الكود (لا ملفات الترجمة) تفشل البوابة.

## 4. الخطوط العربية وتشكيل النص في المخرجات

- **الخط الأساسي:** [Noto Naskh Arabic / Cairo / Tajawal] مع fallback للنظام؛ تباعد الأسطر ≥ 1.6 لوضوح الحركات والتشكيل، وتحميل `font-display: swap` مع مجموعة فرعية (subsetting) للحروف.
- **مخرجات PDF والتقارير:** محرك يدعم تشكيل الحروف المتصلة (HarfBuzz) — يُمنع تسليم PDF عربيًا مولدًا بمكتبة لا تدعم shaping (حروف مقطعة أو معكوسة).
- **اختبار عينات إلزامي في كل قالب تقرير:** «اللغة العربية 🧪 [v1.2] (123,456.78 ر.س؟)» — تُتحقق الاتجاه والأرقام والترقيم والرموز معًا.

## 5. إمكانية الوصول واللوحات بالعربية

- اختصارات لوحة المفاتيح تعمل بكلا التخطيطين (عربي/إنجليزي) دون تعارض.
- أسماء الشاشات والتسميات للقارئ الصوتي (Screen Reader) بالعربية الفصحى الواضحة — لا ترجمة حرفية للنصوص التقنية.
- تتكامل مع معايير WCAG 2.2 AA وRTL/Bidi في القسم 8 و`docs/08-UI-UX.md`.
````

---

### 23.16 الملف 23: `docs/16-AI-GOVERNANCE.md` — حوكمة أنظمة الذكاء الاصطناعي في الإنتاج

````markdown
# 🧠 حوكمة أنظمة الذكاء الاصطناعي في الإنتاج (AI Governance & Model Ops)

الامتثال التشغيلي للقسم 9: كل نظام AI يعمل في الإنتاج يحمل ملف حوكمة حيًّا يُراجع مع كل إصدار نموذج أو Prompt أو تغيير حدود الأدوات.

| البند | القيمة |
|---|---|
| **النظام/الميزة** | [اسم النظام الذكي] |
| **الإصدار/التاريخ** | [vX.Y — YYYY-MM-DD] |
| **مالك الحوكمة** | [الدور/الاسم] |

## 1. بطاقة النموذج (Model Card) — لكل نموذج/إصدار
| الحقل | القيمة |
|---|---|
| النموذج والإصدار | [اسم النموذج/الإصدار] |
| المهمة وحدود الاستخدام المسموح | [دعم العملاء الآلي… — يمنع استخدام البطاقة لـ [المواضيع الحساسة]] |
| مصادر البيانات | [الأصول، الرخص، إزالة PII، سياسة الاحتفاظ (القسم 10.5)] |
| أداء Evals المرجعي | [الدقة على Golden Dataset — عتبة القبول ≥ [%]] |
| المخاطر المتبقية وقبولها | [الخطر — مالك القبول — المراجعة القادمة] |

## 2. حدود الأدوات والصلاحيات (Tool Boundaries)
- **Allowlist إجباري:** كل أداة يستدعيها الوكيل مسجلة بصلاحياتها الأدنى؛ الرفض الافتراضي لأي أداة غير مدرجة.
- **عزل الشبكة:** Egress Allowlist للنموذج/الوكيل — لا وصول حر للإنترنت أو للشبكة الداخلية.
- **Human-in-the-Loop:** الإجراءات الحساسة (نشر، حذف، دفع، بريد جماعي، تغيير صلاحيات) تتطلب تأكيدًا بشريًا صريحًا مسجلًا.
- **ميزانية الجلسة:** سقف tokens/زمن/تكلفة لكل استدعاء وجلسة، مع قطع فوري وتنبيه عند التجاوز (يرتبط بالقسم 14).

## 3. سجل الـ Prompts (Prompt Registry)
| إصدار Prompt | الهدف | المالك | النموذج المتوافق | نتيجة Evals | الحالة |
|---|---|---|---|---|---|
| [support-v3] | [..] | [..] | [model@rev] | [92% — 2026-12-20] | معتمد |
- كل Prompt إصدار مُدار في المستودع (لا تعديل مباشر في الإنتاج)، وكل إطلاق يربط نسخة Prompt بنسخة النموذج ونتيجة Evals.

## 4. بوابة Evals قبل الإصدار
- Golden Dataset ≥ [200] حالة تشمل الحواف وهجمات **Prompt Injection** (قوالبها في `docs/14-THREAT-MODEL.md`).
- عتبات القبول: [الدقة ≥ 90%] و[تسرب PII = 0] و[رفض الهجمات ≥ 95%] — الفشل يمنع النشر آليًا (بوابة القسم 29.2).
- مراجعة بشرية لعينات عشوائية (≥ 30) شهريًا مع قياس الانحراف (Drift) عن الخط المرجعي وإعادة التدريب/التقييم عند الفجوة.

## 5. مراقبة الإنتاج والحوادث
| المؤشر | العتبة | الإجراء عند التجاوز |
|---|---|---|
| تكلفة الوحدة (ألف طلب) | ارتفاع > 20% عن الخط | مراجعة Prompt/النموذج + تقييد مؤقت |
| زمن الاستجابة p95 | تجاوز العتبة المعلنة | تنبيه + تحميل محدود |
| معدل الهلوسة/الرفض الخاطئ المكتشف | > 2% | إيقاف تدريجي للنسخة + Postmortem خلال 48 ساعة |

- سجل حوادث AI (تداخل سياق بين مستأجرين، تسرب، سلوك غير متوقع) مع تحليل جذر وإغلاق موثق — يرتبط بـ `docs/12-RUNBOOKS.md`.
````

---

### 23.17 الملف 24: `.github/CODEOWNERS` — مراجعة إجبارية حسب المسار

````text
# CODEOWNERS — آخر نمط مطابق يفوز. أنشئ الفرق (@org/team-*) في إعدادات المستودع أولًا.
# القاعدة: لا دمج دون اعتماد مالك المسار (Branch Protection: Require review from Code Owners).

# الافتراضي العام
*                                       @org/team-core

# التوثيق والقرارات المعمارية
/docs/                                  @org/team-core @org/team-docs
/docs/11-ADR/                           @org/team-core

# الأمان والامتثال — GitHub يكتفي بموافقة أحد المالكين؛ لفرض الفريقين معًا استخدم Repository Rulesets
/docs/05-SECURITY.md                    @org/team-security
/engineering-policy.yml                 @org/team-platform @org/team-security
/.github/CODEOWNERS                     @org/team-platform @org/team-security

# خطوط CI والبنية التحتية
/.github/workflows/                     @org/team-platform @org/team-security
/infra/                                 @org/team-platform @org/team-security
**/*.tf                                 @org/team-platform @org/team-security

# البيانات — كل هجرة تمر على الأمان
**/*.sql                                @org/team-backend @org/team-security
/apps/api/src/payments/                 @org/team-backend @org/team-security

# نظام التصميم والواجهة
/apps/web/src/design-system/            @org/team-frontend
/apps/web/src/i18n/                     @org/team-frontend @org/team-content
````

---

### 23.18 الملف 25: `.github/PULL_REQUEST_TEMPLATE.md` — قالب طلب الدمج

````markdown
# 📥 طلب دمج (Pull Request)

| البند | القيمة |
|---|---|
| **التذكرة المرتبطة** | [ISSUE-123] |
| **نوع التغيير** | [ميزة / إصلاح / هجرة بيانات / أمن / وثائق / refactor] |
| **المخاطرة** | [منخفضة / متوسطة / عالية — تبرير العالية] |

## الوصف والمبرر
[ماذا ولماذا بأثر قابل للقياس إن أمكن؛ أي افتراضات اتخذها الوكيل الذكي تُذكر هنا صراحة]

## بوابات الجودة (لا تُشطب إلا بعد نجاح فعلي في CI)
- [ ] `lint` + `typecheck` نظيفان، ولا تنبيهات جديدة مُخفاة بتعليقات ignore
- [ ] اختبارات جديدة تغطي التغيير؛ التغطية لا تنخفض (حرجة ≥ 85% — القسم 25.2)
- [ ] لا أسرار في الفرق (`gitleaks` اجتاز) ولا PII في السجلات الجديدة
- [ ] الهجرة (إن وجدت) Expand-Contract قابلة للتراجع وجرُّبت على Staging (`docs/04-DATABASE.md`)
- [ ] الوثائق المتأثرة حُدّثت + سطر في `CHANGELOG.md` تحت `[Unreleased]`
- [ ] الميزة الحساسة أمنيًا مرّت على نموذج التهديدات (`docs/14-THREAT-MODEL.md`)
- [ ] الأثر البصري: لقطات بوضعي RTL وLTR + حالات Loading/Empty/Error

## للمُراجعين
[نقاط تحتاج انتباهًا خاصًا: مقايضات، أجزاء مؤقتة، متابعة مطلوبة]
````

---

### 23.19 الملف 26: `.github/ISSUE_TEMPLATE/bug_report.yml` — قالب تقرير الخطأ

````yaml
name: 🐞 تقرير خطأ (Bug Report)
description: سلوك غير متوقع أو خطأ قابل للإعادة
labels: [bug, needs-triage]
body:
  - type: markdown
    attributes:
      value: |
        شكرًا لإبلاغك. **لا تُلحق أسرارًا أو بيانات حقيقية** في التقرير — المزوّد ببيانات العملاء يفشل في القبول.
  - type: textarea
    id: what-happened
    attributes:
      label: ماذا حدث مقابل المتوقع؟
      placeholder: عند فتح صفحة المدفوعات تظهر 500، بينما المتوقع إتمام الدفع...
    validations: {required: true}
  - type: textarea
    id: steps
    attributes:
      label: خطوات الإعادة (Minimal Repro)
      placeholder: |
        1. سجّل الدخول بحساب اختبار
        2. افتح /checkout
        3. ...
    validations: {required: true}
  - type: dropdown
    id: severity
    attributes:
      label: الأثر على المستخدمين
      options:
        - حرج — تعطل كامل بلا بديل
        - مرتفع — ميزة رئيسية معطلة
        - متوسط — يوجد بديل/التفاف
        - منخفض — تجميلي أو نادر
    validations: {required: true}
  - type: input
    id: version
    attributes:
      label: الإصدار أو الالتزام (commit)
      placeholder: v1.2.3 أو a1b2c3d
    validations: {required: true}
  - type: textarea
    id: logs
    attributes:
      label: السجلات ذات الصلة (بلا PII)
      render: shell
  - type: checkboxes
    id: attest
    attributes:
      label: تأكيدات
      options:
        - label: بحثت عن تقارير مكررة ولم أجد
        - label: ألتزم بمدونة السلوك (Contributor Covenant 3.0)
````

---

### 23.20 الملف 27: `.github/ISSUE_TEMPLATE/feature_request.yml` — قالب طلب ميزة

````yaml
name: ✨ طلب ميزة (Feature Request)
description: اقترح تحسينًا أو ميزة جديدة بحلقة قيمة واضحة
labels: [enhancement, needs-triage]
body:
  - type: textarea
    id: problem
    attributes:
      label: المشكلة التي تعالجها (وليس الحل)
      description: من يتأثر اليوم وبأي تكلفة؟ (القيمة قبل الحل)
      placeholder: فريق الدعم يقضي 3 ساعات يوميًا في تصدير تقارير يدوية...
    validations: {required: true}
  - type: textarea
    id: current
    attributes:
      label: البديل المستخدم حاليًا
    validations: {required: true}
  - type: textarea
    id: proposal
    attributes:
      label: الحل المقترح
      description: السلوك المطلوب والحدود الوظيفية — مع شاشات RTL عند أي واجهة
    validations: {required: true}
  - type: dropdown
    id: impact
    attributes:
      label: نطاق التأثير المتوقع
      options: [غالبية المستخدمين, شريحة كبيرة, شريحة صغيرة, استخدام داخلي]
    validations: {required: true}
  - type: checkboxes
    id: checks
    attributes:
      label: تأكيدات
      options:
        - label: راجعت خريطة الطريق ولم أجد الميزة مبرمجة
        - label: الميزة متوافقة مع مدونة السلوك ومعايير الوصولية (WCAG 2.2 AA)
````

---

### 23.21 الملف 28: `.github/workflows/ci.yml` — خط CI/CD المطبق للمرجع

````yaml
# CI وفق engineering-policy.yml والقسم 29.2
# قبل الاعتماد: ثبّت كل uses بالـ SHA الكامل (القسم 13.4)
name: CI
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  quality:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
        with: {fetch-depth: 0}
      - uses: actions/setup-node@v4
        with: {node-version: 24, cache: npm}
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - name: فحص الأسرار (gitleaks — القسم 10.2)
        uses: gitleaks/gitleaks-action@v2
        env: {GITHUB_TOKEN: "${{ secrets.GITHUB_TOKEN }}"}

  tests:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    services:
      postgres:
        image: postgres:17
        env: {POSTGRES_USER: test, POSTGRES_PASSWORD: test, POSTGRES_DB: app_test}
        options: >-
          --health-cmd pg_isready --health-interval 10s
          --health-timeout 5s --health-retries 5
        ports: ["5432:5432"]
    env:
      DATABASE_URL: postgresql://test:test@localhost:5432/app_test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: {node-version: 24, cache: npm}
      - run: npm ci
      - run: npm run migrate -- --env test
      - run: npm run test -- --coverage
      # حد المسارات الحرجة (85%) يُضبط في إعداد أداة التغطية
      - name: بوابة التغطية الإجمالية 80 (القسم 25.2)
        run: npx nyc report --check-coverage --branches 80 --lines 80

  security:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - name: SAST (Semgrep — القسم 13.3)
        run: pipx run semgrep scan --config p/default --error
      - name: فحص الاعتماديات (Trivy)
        uses: aquasecurity/trivy-action@v0.35.0
        with: {scan-type: fs, severity: "HIGH,CRITICAL", exit-code: "1", ignore-unfixed: true}

  release:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: [quality, tests, security]
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
      id-token: write        # OIDC Keyless — بلا مفاتيح ثابتة
      packages: write
    steps:
      - uses: actions/checkout@v4
      - name: اسم الصورة (ghcr يشترط أحرفًا صغيرة)
        run: echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}:${GITHUB_SHA}" >> "$GITHUB_ENV"
      - uses: docker/login-action@v3
        with: {registry: ghcr.io, username: "${{ github.actor }}", password: "${{ secrets.GITHUB_TOKEN }}"}
      - run: docker build --pull -t "$IMAGE" .
      - name: فحص الصورة قبل الدفع
        uses: aquasecurity/trivy-action@v0.35.0
        with: {image-ref: "${{ env.IMAGE }}", severity: "HIGH,CRITICAL", exit-code: "1", ignore-unfixed: true}
      - name: دفع الصورة وأخذ الـ digest
        run: |
          docker push "$IMAGE"
          echo "DIGEST=$(docker inspect --format='{{index .RepoDigests 0}}' "$IMAGE")" >> "$GITHUB_ENV"
      - name: توليد SBOM للصورة (SPDX — القسم 13.5)
        uses: anchore/sbom-action@v0
        with: {image: "${{ env.DIGEST }}", format: spdx-json, output-file: sbom.spdx.json}
      - uses: sigstore/cosign-installer@v3
      - name: توقيع الصورة وإرفاق SBOM
        run: |
          cosign sign --yes "$DIGEST"
          cosign attest --yes --type spdxjson --predicate sbom.spdx.json "$DIGEST"
````

---

### 23.22 الملف 29: `.env.example` — قالب البيئة المحلية (قيم وهمية فقط)

````bash
# .env.example — القيم هنا وهمية؛ انسخه إلى .env وعدّل محليًا.
# يمنع إلحاق .env الحقيقي بـ Git (gitleaks يحظرها — القسم 10.4). لا أسرار إنتاجية هنا إطلاقًا.

NODE_ENV=development
PORT=3000
LOG_LEVEL=info

# قاعدة البيانات (مطابقة لخدمة db في compose.yaml)
DATABASE_URL=postgresql://app:app@localhost:5432/app_dev

# Redis
REDIS_URL=redis://localhost:6379/0

# المصادقة — OIDC/JWKS فقط: لا مفاتيح توقيع ثابتة في البيئة (القسم 10.2)
AUTH_ISSUER=http://localhost:8080/realms/app
AUTH_AUDIENCE=app-api
SESSION_TTL_MIN=30

# المراقبة (OTel — القسم 11)
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_SERVICE_NAME=app

# حدود التشغيل
RATE_LIMIT_RPS=100
WORKER_CONCURRENCY=4

# الميزات (علم ميزات بسيط للتطوير)
FEATURE_NEW_CHECKOUT=false
````

---

### 23.23 الملف 30: `compose.yaml` — خدمات التطوير المحلية

````yaml
# بيئة التطوير المحلية — لا أسرار إنتاجية هنا إطلاقًا؛ البيانات من .env عبر env_file.
# قواعد الإنتاج (Multi-AZ/HPA/PDB) موثقة في docs/06-DEVOPS.md — Compose للتطوير فقط.
name: app-dev

services:
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app        # تطوير محلي فقط
      POSTGRES_DB: app_dev
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app_dev"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--maxmemory", "256mb", "--maxmemory-policy", "allkeys-lru"]
    ports: ["6379:6379"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5

  app:
    build: {context: ., target: dev}
    env_file: [.env]
    environment:                 # داخل شبكة Compose الأسماء db وredis لا localhost
      DATABASE_URL: postgresql://app:app@db:5432/app_dev
      REDIS_URL: redis://redis:6379/0
    depends_on:
      db: {condition: service_healthy}      # لا بدء قبل جاهزية فعلية
      redis: {condition: service_healthy}
    ports: ["3000:3000"]

volumes:
  pgdata: {}
````

---

### 23.24 الملف 31: `.dockerignore` — استبعاد سياق البناء

````text
# سياق بناء أصغر = بناء أسرع وطبقات أقل حِملًا وسطح تسريب أنظف (القسم 10.4)
node_modules
dist
coverage
.git
.github
docs/
reports/
*.log
.env
.env.*
!.env.example
.DS_Store
tests/
**/__pycache__
````

---

## 24. دليل استخدام الحزمة السريع + مصفوفة الأهمية

### 🎯 كيف تستخدم هذه الحزمة عمليًا؟

**1. لمشروع جديد:**
- أنشئ الملفات الجذرية السبعة ومجلد `docs/` من القسم 21.
- احذف من `docs/` الملفات غير المنطبقة على طبيعة مشروعك (مثل `08-UI-UX.md` لخدمة API بحتة، أو `10-ADMIN-GUIDE.md` لمكتبة برمجية).
- استبدل كل عبارة بين `[...]` ببيانات مشروعك الحقيقية.

**2. لمشروع قائم:**
1. حدّث `README.md` و`SECURITY.md` و`CONTRIBUTING.md` أولًا.
2. أنشئ `docs/02-ARCHITECTURE.md` و`docs/04-DATABASE.md` لتوثيق الواقع الفعلي.
3. أضف `docs/12-RUNBOOKS.md` و`docs/13-ONBOARDING.md` لتقليل الاعتماد على الذاكرة الشفهية.

### 📊 مصفوفة الأهمية الكاملة لجميع الملفات الـ 31 حسب نوع وحجم المشروع

| # | الملف | مسار الملف | مشروع صغير / MVP | مشروع SaaS متوسط | مشروع مؤسسي | خدمة API بحتة |
|---:|---|---|---:|---:|---:|---:|
| 1 | النظرة العامة | `README.md` | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 2 | سجل التغييرات | `CHANGELOG.md` | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 3 | دليل المساهمة | `CONTRIBUTING.md` | ⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 4 | مدونة السلوك | `CODE_OF_CONDUCT.md` | ⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| 5 | سياسة الإبلاغ الأمني | `SECURITY.md` | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 6 | الترخيص | `LICENSE` | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 7 | وثيقة التصميم | `docs/01-SDD.md` | ⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| 8 | الوثيقة المعمارية | `docs/02-ARCHITECTURE.md` | ⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 9 | توثيق الـ API | `docs/03-API.md` | ⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 10 | قاعدة البيانات | `docs/04-DATABASE.md` | ⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| 11 | استراتيجية الأمان الداخلية | `docs/05-SECURITY.md` | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 12 | دليل التشغيل والنشر | `docs/06-DEVOPS.md` | ⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 13 | استراتيجية الاختبار | `docs/07-TESTING.md` | ⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 14 | دليل التصميم والواجهة | `docs/08-UI-UX.md` | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | — |
| 15 | دليل المستخدم النهائي | `docs/09-USER-GUIDE.md` | ⭐ | ⭐⭐⭐ | ⭐⭐⭐ | — |
| 16 | دليل المدير والمشرف | `docs/10-ADMIN-GUIDE.md` | — | ⭐ | ⭐⭐⭐ | — |
| 17 | سجل القرارات المعمارية | `docs/11-ADR/0001-template.md` | — | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| 18 | أدلة الحوادث | `docs/12-RUNBOOKS.md` | — | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 19 | دليل المطورين الجدد | `docs/13-ONBOARDING.md` | ⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| 20 | نموذج التهديدات | `docs/14-THREAT-MODEL.md` | ⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 21 | التوطين العربي المتقدم | `docs/15-I18N-ARABIC.md` | ⭐ | ⭐⭐ | ⭐⭐⭐ | — |
| 22 | تعليمات وكلاء AI | `AGENTS.md` | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 23 | حوكمة أنظمة AI | `docs/16-AI-GOVERNANCE.md` | — | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| 24 | مالكو الكود | `.github/CODEOWNERS` | ⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| 25 | قالب PR | `.github/PULL_REQUEST_TEMPLATE.md` | ⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 26 | قالب تقرير خطأ | `.github/ISSUE_TEMPLATE/bug_report.yml` | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| 27 | قالب طلب ميزة | `.github/ISSUE_TEMPLATE/feature_request.yml` | ⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐ |
| 28 | خط CI/CD | `.github/workflows/ci.yml` | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 29 | البيئة المحلية | `.env.example` | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| 30 | خدمات التطوير | `compose.yaml` | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| 31 | استبعاد البناء | `.dockerignore` | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |

---

# 📊 الجزء الخامس: المعايير والمؤشرات والخاتمة

---

## 25. مؤشرات النجاح الرئيسية ومقاييس DORA (KPIs & DORA Metrics)

تُقاس جودة الهندسة والتشغيل عبر عتبات رقمية موضوعية في لوحات المراقبة ومراجعات ما قبل الإطلاق:

### 25.1 مؤشرات DORA لأداء التطوير والتسليم

| المؤشر | النخبة المؤسسية (Elite Target) | ما يكشفه عن الفريق |
|---|---|---|
| **وتيرة النشر (Deployment Frequency)** | عدة مرات يوميًا / عند الطلب | سلاسة CI/CD وصغر التغييرات |
| **زمن الوصول للإنتاج (Lead Time for Changes)** | `< 1 يوم` | سرعة المراجعة والاختبار الآلي |
| **معدل فشل التغييرات (Change Failure Rate)** | `< 5%` | جودة الاختبارات وفاعلية Staging/Canary |
| **زمن التعافي من النشر الفاشل (Failed Deployment Recovery Time — MTTR سابقًا)** | `< 1 ساعة` | جودة Runbooks وObservability وRollback |
| **معدل إعادة العمل (Deployment Rework Rate — المقياس الخامس)** | `< 5%` | استقرار الإصدارات وجودة المراجعة قبل الدمج |

> قيم مرجعية استرشادية لا أهداف إلزامية: يُقاس خط أساس 90 يومًا ثم تُعتمد أهداف كل فريق ومالك لوحتها.

### 25.2 عتبات الجودة، الأمان، والأداء

| المجال | المؤشر | الهدف الإلزامي |
|---|---|---|
| **الاختبارات** | تغطية منطق العمل الحرج / الإجمالية | `> 85%` حرجة / `> 80%` إجمالية |
| **الاستجابة** | زمن استجابة API (`p95`) | `< 200ms` |
| **الواجهة** | Core Web Vitals (`LCP / INP / CLS`) | `< 2.5s / < 200ms / < 0.1` |
| **الموثوقية** | الالتزام بالـ SLO (حسب Tier 0–3) | هدف فئة الخدمة في 5.2 (مثل `99.95%` لـ Tier 1) |
| **الأمان** | الثغرات الحرجة والعالية غير المعالجة | `0` حرجة وعالية خارج استثناء معتمد (10.6) |
| **الذكاء الاصطناعي** | دقة Evals على Golden Dataset + تجاوز الميزانية | اجتياز عتبة الدقة المحددة + `0` تسرب PII |

---

## 26. طريقة الاستخدام العملي لهذه الوثيقة

لتفادي التشتت بين المرجع النظري والملفات التنفيذية في مستودعك، اتبع هذا الفصل الواضح:

1. **في مستودع المعايير المركزي (أو في مجلد `docs/standards/`):** احتفظ بهذه الوثيقة كاملة بعنوان `MASTER_ENGINEERING_REFERENCE.md` كمرجع حي للفريق وتدقيق المشاريع.
2. **في كل مشروع برمجي جديد أو قائم:** استخرج **الجزء الرابع (31 ملفًا)** إلى جذر المشروع ومجلد `docs/` واملأ بيانات المشروع الفعلية، وانسخ سكريبتي القسم 4 إلى مجلد `scripts/audit/`.
3. **عند المراجعة والتدقيق:** شغّل `evaluator.py` قبل الإطلاق لقياس الجاهزية رقميًا والتحقق من عدم وجود عوائق حرجة (`NO-GO`)، واستخدم برومبت القسم 1 أو 2 لفحص الكود بالذكاء الاصطناعي.

### 🛠️ سيناريوهات التطبيق السريع

| السيناريو | المسار العملي الموصى به |
|---|---|
| بدء مشروع جديد من الصفر | القسم 5 (SLO Tier) ← القسم 20 (SDD العشري) ← الجزء الرابع (إنشاء الملفات الـ 31) |
| استلام مشروع قائم للصيانة | القسم 1 (البرومبت الكامل بالأدلة) ← القسم 4.2 (`evaluator.py` الموزون) |
| مراجعة جاهزية قبل الإطلاق (Pre-Launch) | القسم 4.2 (`evaluator.py`) + القسم 10 + القسم 25 (DORA & KPIs) |
| تدقيق أمني أو إضافة ميزات AI | القسم 9 (AI/LLMOps & OWASP LLM) + القسم 10 (OWASP 2025) |
| تحسين الواجهة ودعم العربية | القسم 3 + القسم 8 + القسم 4.1 (`design_reviewer.py`) + `docs/08-UI-UX.md` |
| إعداد فريق تطوير جديد | `docs/13-ONBOARDING.md` + `CONTRIBUTING.md` + القسم 18 |
| توليد توثيق مشروع جديد آليًا | القسم 29.1 (`bootstrap_docs.py`) + الجزء الرابع (31 ملفًا) |
| فرض الامتثال كبوابة CI | القسم 29.2 (`engineering-policy.yml`) + القسم 13 |
| اعتماد ما قبل الإطلاق (توقيعية — Release Manager) | القسم 32 + تقرير القسم 31 |

---

## 27. القواعد الذهبية والخاتمة

### 🏆 القواعد الذهبية الخمس

1. **الوثيقة القديمة أسوأ من عدم وجود وثيقة** — راجعها مع كل تغيير معماري أو إصدار رئيسي.
2. **الأدلة قبل الانطباعات** — لا تقبل تقييمًا أو تقرير تدقيق دون شواهد رقمية أو مواضع محددة في الكود.
3. **الأمان والصمود بالتصميم لا بالتجميل اللاحق** — OIDC، أقل صلاحية، Timeouts، وZero-Downtime Migrations من اليوم الأول.
4. **Docs as Code** — احفظ التوثيق والمخططات والـ ADRs في نفس مستودع الكود بجانب التعديلات.
5. **شاركها واجعلها ثقافة فريق** — التميز الهندسي ممارسة يومية مشتركة، لا مهمة فردية لمرة واحدة.

### 🏁 الخاتمة

تمثل هذه الوثيقة بنسختها الحالية (`v3.3`) منظومة هندسية متكاملة تجمع بين أدوات التدقيق بالذكاء الاصطناعي المضبوطة بالأدلة، وأدوات القياس الآلي الموزون بعتبات الإطلاق، والمرجع المعماري والأمني الحديث (بما يشمل هندسة الذكاء الاصطناعي وOWASP 2025 وSRE وFinOps)، وقالب التصميم العشري، وحزمة التوثيق العالمية المكونة من 31 ملفًا قالبيًا تُملأ حقولها قبل التطبيق.

> "الوثيقة القديمة أسوأ من عدم وجود وثيقة" — حافظ على تحديث هذا المرجع ليبقى دستورًا عمليًا حيًا لجودة مشاريعك.

---

### 📝 سجل تحديث الوثيقة (Document Changelog)

| الإصدار | التاريخ | أبرز التحديثات والتحسينات | المُعدّ |
|---|---|---|---|
| `1.0.0` | 2026 | إعداد المرجع الأساسي (SDD، البنية التحتية، OOP، UI/UX، AI) | عامر عمر الأطرش |
| `2.0.0` | 2026 | دمج الإضافات المؤسسية (أمان متقدم، مراقبة، FinOps، حوادث، اختبار) + حزمة التوثيق العالمية | عامر عمر الأطرش |
| `2.0.0-T` | 2026-12-17 | التجميع الموحّد في خمسة أجزاء وتوحيد التنسيق | عامر عمر الأطرش |
| `3.0.0` | 2026-12-23 | ترقية شاملة: تحديث البرومبتات بضوابط الأدلة ومنع الهلوسة؛ إعادة هندسة `design_reviewer.py` و`evaluator.py` (تخطي N/A، أوزان، عوائق إطلاق حرجة، تصدير JSON+Markdown، مقارنة `--compare`)؛ توسيع الذكاء الاصطناعي لـ RAG/LLMOps/OWASP LLM 2026؛ التحديث لـ OWASP Top 10:2025 وNode 24 LTS وPostgreSQL 17+ وNIST 800-63B وContributor Covenant 3.0 وRFC 9457؛ إصلاح Dockerfile وKubernetes YAML ومخطط ERD واتجاهات RTL وروابط Onboarding وتغطية جميع الملفات الـ 19 في مصفوفة الأهمية؛ وإضافة مقاييس DORA ومستويات SLO | عامر عمر الأطرش |
| `3.1.0` | 2026-12-24 | ترقية التدقيق الخارجي بالأدلة: مواءمة NIST SP 800-63B-4 (15 حرفًا أحادي العامل / 8 ضمن MFA)؛ توحيد أوزان المحاور السبعة بين القسم 2 و`evaluator.py`؛ المقياس المرسخ للأدلة (28)؛ الأتمتة `bootstrap_docs.py` و`engineering-policy.yml` (29)؛ الامتثال الإقليمي (الأردن 24/2023، السعودية PDPL، الإمارات، GDPR) وخريطة ISO 27001/SOC 2 والحوكمة (30)؛ ملفان جديدان: `docs/14-THREAT-MODEL.md` و`docs/15-I18N-ARABIC.md` (المجموع 21)؛ مثال تقرير تدقيق مكتمل (31)؛ تسميات DORA الرسمية وإصلاح شارات README وملاحظة توافق Distroless/HEALTHCHECK | عامر عمر الأطرش |
| `3.2.0` | 2026-12-24 | ترقية «المرجع التنفيذي الجاهز للتطبيق»: قوالب الحوكمة التشغيلية (`AGENTS.md`، `CODEOWNERS`، قوالب PR والقضايا، خط `ci.yml` كامل بـ OIDC/Cosign/Trivy، `.env.example`، `compose.yaml`، `.dockerignore`)؛ `docs/16-AI-GOVERNANCE.md` (Model Card وحدود الأدوات وسجل Prompts وبوابة Evals)؛ وضع CI غير التفاعلي في `evaluator.py` (`--answers`/`--fail-under`)؛ موارد Kubernetes الشبكية (Service/Ingress/NetworkPolicy بـ Zero Trust)؛ أقسام مرجعية جديدة: IaC، الموبايل وسطح المكتب، تعدد المستأجرين، الخصوصية التشغيلية (DSAR/Retention)، حوكمة التراخيص، Webhooks وسياسة الإيقاف؛ قائمة اعتماد Go/No-Go التوقيعية (32) ومسرد المصطلحات (33)؛ إصلاحات الاتساق: توحيد أمر compose، إكمال جدول README، توضيح سكريبتات الأدمن؛ الحزمة الآن 31 ملفًا | عامر عمر الأطرش |
| `3.3.0` | 2026-12-30 | تطبيق CR-01–CR-14 على النص الكامل (عوضًا عن 3.2.1 المقتطعة)؛ الأقسام 5.3–5.4 و6.4 و9.5 و10.6 و11.1–11.2 و12.5–12.6 و13.2–13.5 و15.3 و19.4 و32.1 و34–38؛ إصلاح `evaluator.py` (خروج ناجح مع NO-GO، درجات خارج 1–5، تخطي محور الأمان) وإضافة وضع CI لـ `design_reviewer.py`؛ إصلاح قوالب Kubernetes وCI وCompose وDockerfile؛ إزالة بيانات التواصل الشخصية من قوالب الحزمة | عامر عمر الأطرش (بمساعدة Claude) |

---

# 🧪 الجزء السادس: القياس المقنن والتنفيذ والامتثال

---

## 28. المقياس المرسخ للأدلة (Evidence-Anchored Scoring Rubric)

يحسم هذا القسم أكبر فجوة منهجية في الإصدارات السابقة: أن الدرجة من 1 إلى 5 كانت انطباعية. من الآن فصاعدًا، **لا تُمنح أي درجة دون دليل قابل للفحص**، وتُقرأ الدرجات وفق المراسين التالية المرتبطة ببنود `evaluator.py` (القسم 4.2) وبرومبت التدقيق المكثف (القسم 2) بحيث تنتج المسارات الثلاثة الرقم نفسه للمشروع نفسه.

**قواعد الاستخدام الإلزامية:**

1. **الدليل قبل الدرجة:** لكل معيار تُمنح درجة 3 فأعلى سطر دليل (مسار ملف، رابط سجل CI، مخرج أمر تشغيل). درجة بلا دليل تُسقط إلى 2 تلقائيًا في التقرير الرسمي.
2. **المراسين فقط:** الدرجة 4 تعني «مطابق للمرسّخ 5 مع فجوة واحدة موثقة»، والدرجة 2 تعني «مطابق للمرسّخ 1 مع ضوابط جزئية موثقة». أي رقم بين المراسين يتطلب تعليقًا يحدد اتجاه الفجوة.
3. **التخطي (N/A)** يُمنح فقط عندما تكون الخاصية خارج نطاق المشروع فعلًا (مثل محور AI لمشروع بلا ميزات ذكاء اصطناعي)، ويُعيد `evaluator.py` وزن النتيجة آليًا.

> منذ 3.3.0 ينفذ `evaluator.py` القاعدة 1 آليًا: درجة 3 فأعلى بحقل `note` فارغ تُسجل 2.

### 28.1 المراسين السبعة (محورًا بمحور)

| المحور (الوزن) | الدرجة 5 — مطابق بالأدلة | الدرجة 3 — مطابق جزئيًا | الدرجة 1 — غائب أو حرج |
|---|---|---|---|
| **1. البنية التحتية و SRE (20%)** | Multi-AZ بلا SPOF + HPA/PDB + مسابر حياة منفصلة (`healthz` لا تلمس DB) + DRP مُجرّب فعليًا بأهداف RPO/RTO موثقة في تقرير تجربة | توافر عالٍ مُحقق لكن DRP مسودة غير مُجرّبة أو PDB ناقص للخدمات الحرجة | نقطة فشل واحدة ظاهرة، أو لا `Timeouts` على الاستدعاءات الخارجية |
| **2. هندسة الكود والبيانات (15%)** | حدود وحدات واضحة بلا God Classes + هجرات Expand-Contract مطبقة فعلًا + لا N+1 (مُتحقق بالسجل) + Outbox للمعاملات الموزعة | معمارية نظيفة لكن هجرات متوقفة الخدمة سابقًا أو كاش بلا سياسة إبطال موثقة | God Classes مثبتة أو هجرات توقف الخدمة دون خطة |
| **3. التصميم و UI/UX (10%)** | الحالات الثلاث كاملة (Loading/Error/Empty) + تدقيق `axe-core` سليم + LCP < 2.5s و INP < 200ms مُثبت بقياس RUM | حالات كاملة ودعم RTL لكن دون تدقيق وصول آلي أو دون قياس أداء حي | حالات فارغة/خطأ غائبة أو تباين دون AA (4.5:1) |
| **4. الأمان وسلسلة التوريد (25%)** | أسرار في Vault مع تدوير آلي + OIDC بلا مفاتيح ثابتة في CI + SBOM وCosign وSAST/DAST كلها بوابات فعلية بلا ثغرات حرجة مفتوحة | أسرار مُدارة جزئيًا (متغيرات بيئة مشفرة دون تدوير) أو فحوص أمنية تعمل دون بوابات فاشلة | أسرار في الكود أو خط CI، أو لا فحص اعتماديات إطلاقًا |
| **5. المراقبة والحوادث (10%)** | تتبع موزع OpenTelemetry عبر الخدمات + تنبيهات Burn-rate مرتبطة بـ SLO + Runbook لكل تنبيه PagerDuty | مقاييس وسجلات JSON دون تتبع موزع أو دون ربط التنبيهات بالـ SLO | لا تنبيهات استباقية، أو تنبيهات لا يتطلب أي منها تدخلًا بشريًا |
| **6. الاختبار وجودة CI (10%)** | تغطية حرجة > 85% + Testcontainers + Contract Testing + Mutation على الوحدات الحرجة + بوابات Pre-merge كاملة | Unit/Integration فقط مع تغطية إجمالية > 70% | تغطية < 40% أو اختبارات Flaky تُعاد تلقائيًا لتخفي العشوائية |
| **7. الذكاء الاصطناعي و FinOps (10%)** | دفاع Prompt Injection مطبق + Evals بوابة إصدار على Golden Dataset + ميزانية تكلفة لكل وحدة (ألف طلب/مستخدم) + Tagging كامل 100% | Evals تعمل دون بوابة إصدار، أو Tagging جزئي دون اقتصاديات وحدة | لا حماية Prompt Injection ولا تتبع تكلفة إطلاقًا |

### 28.2 إجراء التقييم المرسخ خطوة بخطوة

1. شغّل `evaluator.py` وأدخل الدرجات وفق المراسين أعلاه، وألحق بكل درجة ≤ 2 ملاحظة إلزامية تحمل **الدليل** لا الرأي.
2. أي محور حرج (1 و4) بدرجة أدنى من 3 يُحجب الإطلاق آليًا — لا جلسة نقاش تتجاوز هذا الحكم.
3. أرفق ملف JSON المولد مع تقرير Markdown في سجل الإصدار، وصنّف أولويات المعالجة وفق جدول القرار في القسم 4.2.
4. أعد التقييم بعد المعالجة وقارن عبر خيار `--compare`؛ الفارق المطلوب بين جولتين متتاليتين إما تراجع موثق للفجوة أو قرار قبول رسمي.

---

## 29. الأتمتة والتنفيذ: التوليد الآلي وبوابات CI (Automation & CI Gates)

المرجع الذي يُطبق يدويًا يُطبق جزئيًا. هذا القسم يحول الوثيقة من نص مرجعي إلى منصة تنفيذ: توليد الحزمة بأمر واحد، وفرض الامتثال كبوابة آلية في كل Pull Request.

### 29.1 التوليد الآلي للحزمة — `bootstrap_docs.py`

سكريبت `bootstrap_docs.py` (مرفق مع هذا الإصدار بجانب الوثيقة، ويعمل اتحاديًا مع القسم 4) يستخرج **ملفات الحزمة الـ 31 كاملة** من هذا المرجع إلى بنية مشروع جاهزة بدل النسخ اليدوي المعرض للإهمال:

```bash
# التوليد الكامل (الجذر + docs/ + ADRs) مع التحقق من الاكتمال
python3 bootstrap_docs.py --src "MASTER_ENGINEERING_REFERENCE_v3_3_0.md" --out ./my-project

# معاينة الملفات دون كتابة فعلية
python3 bootstrap_docs.py --src "MASTER_ENGINEERING_REFERENCE_v3_3_0.md" --list
```

يُنشئ السكريبت: الملفات الجذرية السبعة، و`docs/01` حتى `docs/16`، و`docs/11-ADR/0001-template.md`، ثم يتحقق من العدد (31) ومن تسلسل الأرقام وعدم فراغ أي ملف، ويطبع قائمة المخرجات. الملفات تُنشأ بحقولها `[...]` كما هي لتُملأ ببيانات المشروع (راجع القسم 24).

### 29.2 بوابة الامتثال الآلية — `engineering-policy.yml`

ملف سياسة يُحفظ في جذر المستودع وتقرأه خطوط CI لتعطيل الدمج عند المخالفة؛ كل بند مربوط برقم قسم في هذا المرجع حتى تبقى البوابة والمرجع متزامنين:

```yaml
# engineering-policy.yml — بوابات الامتثال الإلزامية المرتبطة بأقسام المرجع
version: 3.3
gates:
  security:                      # القسم 10 (OWASP Top 10:2025) والقسم 13
    secrets_scan:  { tools: [gitleaks, trufflehog], fail_on_hit: true, ref: "10.2" }
    sast_dast:     { tools: [semgrep, trivy], max_critical: 0, max_high: 0, ref: "13.3" }
    supply_chain:  { require_sbom: true, require_cosign: true, dependabot_on: true, ref: "13.5" }
  testing:                       # القسم 16 والقسم 25.2
    coverage:      { critical_min: 85, overall_min: 80, ref: "25.2" }
    flaky_budget:  { max_auto_retry_rate_pct: 1, forbid_sleep: true, ref: "16" }
  reliability:                   # القسم 5 والقسم 6
    probes:        { require_readyz: true, forbid_db_in_healthz: true, ref: "6.4" }
    slo_tier:      { allowed: [T0, T1, T2, T3], burn_rate_alerts: true, ref: "5.2" }
  data:                          # القسم 12
    migrations:    { forbid_blocking: true, require_expand_contract: true, ref: "12.5" }
release_decision:               # القسم 4.2 والقسم 28
  source: "evaluator.py v3.3 + Evidence-Anchored Rubric"
  go_min: 90
  conditional_go_min: 75
  no_go_if: [critical_axis_below_3, any_p0_blocker]
```
**تشغيل المقيّم كبوابة CI غير تفاعلية:** `evaluator.py` يدعم `--answers` و`--non-interactive` و`--allow-na` و`--fail-under`:

```bash
python3 evaluator.py --answers eval.json --non-interactive --allow-na --fail-under 80   # 0 اجتياز | 1 فشل | 2 مدخلات خاطئة
```

بنية `eval.json`:

```json
{
  "project": "مشروع التدقيق",
  "reviewer": "CI",
  "answers": {
    "نص المعيار الحرفي كما في REVIEW_AXES": { "score": 4, "note": "دليل: رابط/موضع" },
    "معيار خارج نطاق المشروع": { "score": null, "note": "سبب عدم الانطباق" }
  }
}
```

> كل معيار يجب أن يرد في `answers`؛ الناقص أو المجهول أو الخارج عن 1–5 يُنهي التشغيل برمز 2. البوابة تفشل عند أي عائق حرج ولو تجاوزت النتيجة الحد، ويُحفظ التقرير في الحالتين.



**قاعدة التشغيل:** أي تعديل على هذا الملف يحتاج مراجعة مالك الأمان ومالك المنصة معًا (تُفرض بـ Repository Rulesets؛ فـ CODEOWNERS وحده يكتفي بأحدهما)، وأي بند في المرجع يُعدَّل لاحقًا يجب أن ينعكس هنا بنفس رقم القسم قبل الدمج.

### 29.3 صيانة المرجع ذاته بالأتمتة

- **فحص الروابط آليًا** (lychee أو markdown-link-check) على هذا المرجع في CI عند كل تعديل — الروابط المرجعية جزء من الدقة الموعودة.
- **المراسي الثابتة:** عند تعديل أي عنوان، تُحدَّث روابط خريطة القراءة والفهرس في نفس الـ Pull Request؛ تغيير العناوين العربية مع الرموز التعبيري يولد مراسي مختلفة بين العارضات (GitHub/VS Code)، فلا تُعدَّل العناوين المتروحة بالروابط إلا مع تحديث روابطها فورًا.
- **النشر:** يُنصح بنسخة HTML قابلة للبحث (mdBook أو Docusaurus) تُبنى آليًا من هذا الملف الواحد وتنشر مع كل إصدار.

---

## 30. الامتثال الإقليمي وحوكمة الوثيقة (Regional Compliance & Governance)

### 30.1 الامتثال لقوانين حماية البيانات الشخصية — المنطقة العربية

تكتمل المصفوفة الأمنية في القسم 10 بسمة قانونية إقليمية؛ الجدول أدناه يحدد المتطلبات الجوهرية ومكان تحقيقها في هذا المرجع:

| الإطار | المتطلبات الجوهرية المؤثرة هندسيًا | مكان التنفيذ في المرجع |
|---|---|---|
| **الأردن — قانون حماية البيانات الشخصية رقم 24 لسنة 2023** | الأساس القانوني للمعالجة وإشعار صاحب البيانات؛ إخطار الجهة المختصة بالانتهاك خلال المهلة المحددة؛ حقوق الوصول والتصحيح والإلغاء؛ قيود النقل خارج الحدود بموافقة الجهة؛ تسمية مسؤول لحماية البيانات في الجهات ذات النطاق الواسع | `docs/05-SECURITY.md` (سجل المعالجات وDSR) + القسم 11 (سجلات دون PII) + القسم 10.2 (التشفير) + `docs/14-THREAT-MODEL.md` (أصول PII) |
| **السعودية — نظام حماية البيانات الشخصية (PDPL)** | الموافقة الصريحة أو مصلحة مشروعة موثقة؛ قيود النقل الخارجي عبر ضوابط الحماية المقررة؛ إخطار المتضرر بالانتهاك؛ حقوق صاحب البيانات (الإشعار/الوصول/التصحيح/الإتلاف) | نفس مواضع التنفيذ أعلاه + سياسة إتلاف البيانات في `docs/04-DATABASE.md` |
| **الإمارات — المرسوم بقانون اتحادي 45 لسنة 2021** | الموافقة، والغرض المحدد، وأمن المعالجة، والإخطار بالانتهاك | كما أعلاه |
| **GDPR (للخدمات الأوروبية)** | الدور (المتحكم/المعالج)؛ DSR خلال شهر؛ إخطار الانتهاك خلال 72 ساعة؛ DPIA للمعالجة عالية المخاطر | `docs/05-SECURITY.md` + Runbook حوادث البيانات في `docs/12-RUNBOOKS.md` |

> **قاعدة التطبيق:** يُطبق القانون الأشد صرامة بين قانون المستخدم النهائي وقانون مقر الجهة، وتُوثق مصفوفة الانطباق الخاصة بكل مشروع في `docs/05-SECURITY.md` قبل الإطلاق.

### 30.2 خريطة الجاهزية لـ ISO 27001:2022 وSOC 2

لمن يستهدف شهادة أو مراجعة خارجية، تُقرأ ضوابط المرجع كأدلة تحضيرية مباشرة:

| الضابط | في ISO 27001:2022 | في SOC 2 (TSC) | مكان تغطيته في المرجع |
|---|---|---|---|
| سياسات الأمن المعلنة | A.5.1 | CC1 | هذا المرجع بأكمله (وثيقة السياسات) |
| أمن دورة حياة التطوير | A.8.25 / A.8.28 | CC8.1 | القسم 13 + القسم 10 + `docs/07-TESTING.md` |
| إدارة التهيئة وسلسلة التوريد | A.8.9 / A.5.21 | CC8.1 | القسم 13.5 (SBOM/Cosign) + القسم 18 |
| التحكم في الوصول والهوية | A.5.15–A.5.18 / A.8.5 | CC6.1–CC6.3 | القسم 10.1–10.3 (IAM/OIDC/أقل صلاحية) |
| التسجيل والمراقبة | A.8.15 / A.8.16 | CC7.2 | القسم 11 (سجلات JSON وتتبع موزع) |
| إدارة الحوادث | A.5.24–A.5.28 | CC7.3–CC7.5 | القسم 15 + `docs/12-RUNBOOKS.md` |
| الاستمرارية والنسخ الاحتياطي | A.5.29 / A.8.13 | A1.2–A1.3 | القسم 5.2 + القسم 12.6 (PITR/DRP) |

### 30.3 حوكمة هذه الوثيقة (Document Governance)

الوثيقة الحية تحتاج جدول حياة معلنًا، وإلا تتحول لمرجع متقادم بحسن نية:

| البند | السياسة المعتمدة |
|---|---|
| **الملكية** | المالك: عامر عمر الأطرش؛ المعتمد: [اسم المعتمد]؛ مراجعة مزدوجة لأي تعديل في الأقسام الحرجة (10، 28، 29) من مالك الأمان ومالك المنصة |
| **الدورية** | مراجعة شاملة كل **3 أشهر**؛ فحص سريع لإصدارات القسم 37 كل **شهر** |
| **مشغلات التحديث الفوري** | إصدار مرجع رسمي جديد (OWASP / NIST / DORA / معيار W3C ذو صلة) — أو تحول معماري — أو حادث SEV0/SEV1 أنتج دروسًا وقائية |
| **قناة التغيير** | كل تعديل عبر Pull Request على ملف المرجع مع سطر في سجل التحديث أدناه — ممنوع التعديل المباشر |
| **ترخيص المرجع نفسه** | CC BY-SA 4.0 للتداول والاقتباس مع النسبة؛ قوالب الحزمة (الجزء الرابع) تبقى MIT للاستخدام الحر في المشاريع |
| **ضبط التغيير** | كل تغيير جوهري بطلب CR (قالب 36.2) ثم مراجعة فاعتماد، مع سطر في سجل التحديث |
| **الأرشفة** | تُحفظ النسخ المعتمدة 5 سنوات (مقترح) مع Checksum لكل نسخة |
| **الإدارة الإصدارية** | Semver: تغيير مرجعي رسمي = رقم ثانوي؛ تصحيح دقة = رقم تصحيحي؛ إعادة هيكلة كبرى = رقم رئيسي |

---

## 31. ملحق: مثال تقرير تدقيق مكتمل (Sample Filled Audit Report)

نموذج مكتمل لمخرج التقييم على مشروع افتراضي، ليكون معيار الشكل والعمق المطلوب في كل تقرير رسمي:

| البند | القيمة |
|---|---|
| **المشروع** | محفظة المدفوعات «قمر باي» (افتراضي) |
| **Tier** | Tier 1 — SLO 99.95% (القسم 5.2) |
| **الأداة** | `evaluator.py` v3.3 + المقياس المرسخ (القسم 28) |
| **التاريخ والمقيم** | 2026-12-24 — [اسم المقيم] |

| المحور | الوزن | الدرجة | الدليل (من المقياس المرسخ) |
|---|---:|---:|---|
| 1. البنية التحتية و SRE | 20% | 4.3 | Multi-AZ + HPA/PDB كاملة؛ DRP مسودة لم تُجرَّب بعد (فجوة موثقة) |
| 2. هندسة الكود والبيانات | 15% | 3.7 | هجرات Expand-Contract مطبقة؛ Outbox جزئي في وحدة الطلبات |
| 3. التصميم و UI/UX | 10% | 4.0 | الحالات الثلاث كاملة + axe سليم + LCP 2.3s (RUM) |
| 4. الأمان وسلسلة التوريد | 25% | 4.7 | Vault + OIDC + SBOM/Cosign فعلًا؛ scopes الإدارة التنظيمية ناقصة في OpenAPI |
| 5. المراقبة والحوادث | 10% | 4.3 | تتبع موزع + Burn-rate؛ Runbooks تغطي 9 من 10 تنبيهات |
| 6. الاختبار وجودة CI | 10% | 3.7 | تغطية حرجة 87% إجمالية 82% + Testcontainers؛ Mutation لم يُشغَّل |
| 7. الذكاء الاصطناعي و FinOps | 10% | 3.0 | Tagging كامل 100%؛ لا ميزانية تكلفة للوحدة ولا بوابة Evals |

**النتيجة الموزونة: 81.7%** — قرار الجاهزية: **CONDITIONAL GO** (لا عوائق حرجة؛ لا محور حرج أدنى من 3).

| # | أولوية المعالجة | المرجع | الموعد |
|---:|---|---|---|
| 1 | تجربة DRP فعليًا وتوثيق RPO/RTO المقاس | القسم 5.2 | أسبوعان |
| 2 | ميزانية تكلفة لكل وحدة + بوابة Evals قبل تفعيل ميزات الذكاء الاصطناعي | القسم 9.3 والقسم 14 | أسبوعان |
| 3 | تشغيل Mutation Testing على وحدات تسوية المدفوعات | القسم 16 | 3 أسابيع |
| 4 | إكمال scopes واجهة الإدارة ومراجعة IDOR على المبالغ | القسم 10 + `docs/14-THREAT-MODEL.md` | أسبوع |

> هذا المثال يُنسخ ويمتلئ لكل مشروع؛ القاعدة: **جدول بأدلة، رقم موزون، قرار صريح، أولويات بمواعيد** — وأي تقرير بلا أحد من هذه الأربعة ليس تقرير تدقيق.

---

---

## 32. قائمة اعتماد ما قبل الإطلاق (Go/No-Go Release Sign-off)

تُستكمل هذه القائمة قبل أول نشر إنتاجي وقبل كل إصدار رئيسي. **القرار GO لا يُصدر إلا بجميع التوقيعات**، وأي صف NO-GO يحجب الإطلاق حتى المعالجة أو القبول الموثق بالاسم من مالك الصف (القاعدة الحاكمة للقسم 28).

| # | بوابة الاعتماد | المعيار القابل للفحص | المرجع | المالك | القرار (GO/NO-GO) | التوقيع/التاريخ |
|---:|---|---|---|---|---|---|
| 1 | الأمان | صفر ثغرات حرجة/عالية مفتوحة خارج استثناء معتمد (10.6)؛ `gitleaks` نظيف؛ SBOM + Cosign مكتملان | 10 / 13.5 | [مالك الأمان] | | |
| 2 | الاختبار | تغطية حرجة ≥ 85% وإجمالية ≥ 80%؛ لا Flaky في آخر 3 تشغيلات CI | 16 / 25.2 | [QA Lead] | | |
| 3 | الأداء | p95 < 200ms؛ CWV خضراء على بيئة بنية إنتاج مشابهة | 19 / 25.2 | [Perf Eng] | | |
| 4 | البيانات | الهجرات جرُّبت على Staging بنسخة إنتاجية مموهة ونجحت بلا توقف + خطة عكسية | 12.1 | [DBA/Backend] | | |
| 5 | التشغيل | مسابر الحياة والتوافر خضراء؛ Runbooks للتنبيهات الجديدة؛ DRP مُجرّب خلال آخر 90 يومًا | 5 / 6 / 15 | [SRE] | | |
| 6 | المراقبة | تتبع OTel كامل للنهاية-إلى-النهاية؛ لا PII في السجلات؛ تنبيهات Burn-rate مفعلة | 11 | [SRE] | | |
| 7 | الخصوصية والقانوني | RoPA محدث؛ مسار DSAR مختبر؛ Retention مطبق؛ فحص تراخيص نظيف (13.1)؛ الانطباق القانوني موثق | 10.5 / 30.1 | [DPO/قانوني] | | |
| 8 | الوثائق | README وCHANGELOG وRunbooks محدثة للإصدار؛ مصفوفة القسم 24 مطابقة للمستودع | 17 / 24 | [Tech Lead] | | |
| 9 | الذكاء الاصطناعي (إن وجد) | Evals اجتازت العتبة؛ Model Card محدثة؛ حدود الأدوات والعزل مفعلة | 9 / `docs/16` | [مالك AI] | | |
| 10 | التراجع | Rollback مختبر فعليًا على Staging (وسم إصدار + هجرة عكسية) ووقت التعافي مقاس | 6.2 | [SRE] | | |
| 11 | الموثوقية | ميزانية خطأ الخدمة دون حد المنع، أو الإصدار إصلاح موثوقية | 5.3 | [SRE] | | |
| 12 | اعتماد الإصدار | جميع الصفوف أعلاه GO ومرفقة بأدلتها | 36.3 | [Release Manager] | | |

**القرار النهائي:** ☐ GO — يُنشر وفق استراتيجية القسم 5 (Canary/Blue-Green حسب الخطورة) | ☐ NO-GO — مع قائمة المعالجات ومالك وموعد لكل منها.
مُعتمد نهائيًا من: [الاسم/الدور] — التاريخ: [YYYY-MM-DD] — يُرفق مع هذه القائمة تقرير `evaluator.py` الموثق (نموذجه في القسم 31).

### 32.1 التحقق بعد النشر (ليس من قرار ما قبل النشر)

مراقبة نشطة 30 دقيقة على الأقل (مقترح): معدل الأخطاء وp95 وBurn Rate مقابل ما قبل النشر. عند تجاوز العتبة يُنفذ التراجع فورًا ويُسجل السبب.

---

## 33. مسرد المصطلحات (Glossary)

مرجع سريع لمصطلحات المرجع — كل مدخل يربط بموضع التعمق:

| المصطلح | الشرح المختصر | القسم |
|---|---|---|
| **SLO / SLA / Error Budget** | هدف التوافر الداخلي / التعاقد الخارجي / هامش الفشل المسموح | 5.2 |
| **Burn Rate** | سرعة استهلاك ميزانية الخطأ؛ أساس تنبيهات SLO الاستباقية | 11 |
| **MTTR / Recovery Time** | زمن التعافي من النشر الفاشل — تسمية DORA الرسمية | 25.1 |
| **RPO / RTO** | فقدان البيانات الأقصى المقبول / زمن استعادة الخدمة بعد الكارثة | 6.1 |
| **PITR** | استعادة نقطة زمنية من النسخ الاحتياطية (WAL/Incremental) | 12.6 |
| **Expand-Contract** | هجرة مخطط بمرحلتين آمنتين بلا توقف | 12.1 |
| **RLS** | أمان الصفوف: عزل بيانات المستأجرين داخل جدول مشترك | 12.4 |
| **Outbox / Saga** | ذرّة كتابة+حدث / معاملات موزعة بتعويض | 12.3 |
| **Circuit Breaker / Bulkhead** | قطع التبعية العاطلة / عزل مجمعات الموارد | 6.2 |
| **Idempotency-Key** | مفتاح تفرد يجعل الإعادة الآمنة آمنة النتيجة | 6.2 |
| **SBOM** | قائمة مواد البرمجيات: مكوّنات وتراخيص كل حزمة | 13.5 |
| **Cosign / OIDC Keyless** | توقيع الصور بلا مفاتيح ثابتة عبر هوية CI | 10.2 |
| **SAST / DAST** | فحص ثابت للكود / فحص ديناميكي للتطبيق المشغل | 13.3 |
| **IaC / Drift** | البنية التحتية ككود / انحراف الواقع عن الـ Git | 6.3 |
| **HPA / PDB** | مقياس تلقائي للـ Pods / ضمان أدنى نسخ أثناء الصيانة | 6.4 |
| **OTel** | OpenTelemetry: معايير التتبع والمقاييس والسجلات الموزعة | 11 |
| **Bidi / RTL** | ثنائية الاتجاه وهندسة العربية في الواجهات | 8.2 |
| **Prompt Injection** | هجوم تحويل سلوك النموذج عبر مدخلات خبيثة | 9.2 |
| **Golden Dataset / Evals** | عينة مرجعية ثابتة لتقييم أنظمة AI كبوابة إصدار | 9.3 |
| **Model Card** | بطاقة حوكمة نموذج: الغرض والحدود والأداء والمخاطر | `docs/16` |
| **Crypto-Shredding** | حذف فعلي عبر تدمير مفتاح التشفير الخاص بالبيانات | 10.5 / 12.3 |
| **DSAR** | طلبات أصحاب البيانات: الوصول/التصحيح/الحذف/النقل | 10.5 |
| **Canary / Blue-Green** | نشر تدريجي بنسبة / بيئتان بتبديل فوري | 6 (GitOps) |
| **Baseline** | قياس مرجعي قبل وضع الهدف أو قبل التغيير | 25.1 |
| **DoD** | تعريف الإنجاز | 34 |
| **KEV** | قائمة CISA للثغرات المستغلة فعليًا | 10.6 |
| **SLSA / Provenance** | مستويات سلامة سلسلة التوريد وإثبات منشأ البناء | 13.5 |
| **Gateway API** | البديل الحديث لـ Ingress في Kubernetes | 6.4 |
| **N/A (التخطي)** | معيار غير منطبق يُعاد معه تدوير الأوزان آليًا | 4.2 / 28 |

---

# 🔐 الجزء السابع: الامتثال القابل للتدقيق

---

## 34. مستويات التطبيق وقواعد الصياغة وتعريف الإنجاز

| المستوى | متى | ما يشمله |
|---|---|---|
| **أساسي** | أداة داخلية أو MVP بلا مستخدمين خارجيين كثر | ضوابط «أساسي» في القسم 35 وبوابات 13.2 للأساسي |
| **قياسي** | معظم مشاريع الإنتاج | الأساسي + ضوابط «قياسي» |
| **كامل** | أنظمة حرجة (Tier 0) أو خاضعة لتنظيم صارم | كل الضوابط |

- يُوثق المستوى في SDD. معالجة بيانات حساسة أو مدفوعات ترفع المشروع إلى «قياسي» على الأقل.
- **الصياغة:** في هذا القسم والقسم 35 كل ضابط منطبق **ملزم**. خارجهما: «يجب/إلزامي» ملزم، و«يُفضّل/مقترح» موصى به.
- **تعريف الإنجاز:** نص في موضعه، ومالك، ومعيار قبول قابل للاختبار، ودليل، ولكل رقم طريقة قياس، وتحديث الفهرس وسجل التغييرات، ومراجعة لغوية وتقنية.

---

## 35. مصفوفة الضوابط القابلة للتدقيق

† يُطبق فقط عند وجود الخاصية (بيانات شخصية، قاعدة بيانات، واجهة، API، ذكاء اصطناعي، Kubernetes)، ويُعلل عدم الانطباق. نسخة التتبع: `compliance_matrix.csv`.

| المعرف | الضابط | من مستوى | المالك | الدليل | القسم |
|---|---|---|---|---|---|
| GOV-01 | مالك ومعتمد ودورة مراجعة للوثائق | أساسي | مالك الوثيقة | سجل الاعتماد | 30.3 |
| GOV-02 | كل تغيير جوهري بـ CR أو PR مع سجل تغييرات | أساسي | مالك الوثيقة | سجل PR وCHANGELOG | 30.3 |
| DOC-01 | SDD يحدد المستوى وTier والتكلفة المتوقعة | قياسي | قائد التقنية | `docs/01-SDD.md` | 20 |
| DOC-02 | ADR لكل قرار معماري كبير | قياسي | المعماري | `docs/11-ADR/` | 17 |
| SEC-01 | مصادقة معيارية وMFA للحسابات الإدارية | أساسي | مالك الأمان | إعداد مزود الهوية | 10.1 |
| SEC-02 | تفويض على مستوى الكائن (BOLA/IDOR) | أساسي | مالك الأمان | اختبار آلي سلبي | 10.1 |
| SEC-03 | فحص الأسرار والاعتماديات في كل PR | أساسي | DevOps | سجل CI | 13.3 |
| SEC-04 | تشفير النقل والبيانات الحساسة الراكدة | أساسي | مالك الأمان | نتيجة فحص وإعداد KMS | 10.3 |
| SEC-05 | مهل إصلاح الثغرات واستثناءات موقعة | أساسي | مالك الأمان | لوحة الثغرات | 10.6 |
| SEC-06 | STRIDE لكل ميزة حساسة | قياسي | مالك الأمان | `docs/14-THREAT-MODEL.md` | 10.6 |
| SEC-07 | سجل تدقيق ثابت ومراجعة صلاحيات ربع سنوية | قياسي | مالك الأمان | محضر المراجعة | 10.6 |
| SEC-08 | SBOM وتوقيع وProvenance وتثبيت Actions بالـ SHA | قياسي | DevOps | مخرجات الإصدار | 13.4–13.5 |
| SEC-09 | DAST واختبار اختراق كل 6 أشهر | كامل | مالك الأمان | تقرير الاختبار | 13.3 |
| LIC-01 | بوابة تراخيص الاعتماديات | قياسي | قانوني / DevOps | سجل CI | 13.1 |
| PRV-01† | تصنيف البيانات الشخصية وجدول احتفاظ | أساسي | DPO | RoPA | 10.5 |
| PRV-02† | مسار DSAR وإخطار الخرق | أساسي | DPO | تمرين موثق | 10.5، 15.3 |
| PRV-03† | DPIA للمعالجة عالية المخاطر | قياسي | DPO | تقرير DPIA | 30.1 |
| DAT-01† | ترحيل Expand-Contract بخطة تراجع | أساسي | قائد Backend | قائمة 12.5 | 12.5 |
| DAT-02† | نسخ احتياطي مع اختبار استعادة | أساسي | SRE / DBA | تقرير الاستعادة | 12.6 |
| DAT-03† | RPO/RTO لكل Tier وتجربة DR | قياسي | SRE | تقرير GameDay | 12.6 |
| REL-01 | مهل وإعادة محاولة وCircuit Breaker | أساسي | مالك الخدمة | اختبار أعطال | 6.2 |
| REL-02 | SLO وسياسة ميزانية الخطأ | قياسي | مالك الخدمة | لوحة SLO | 5.2–5.3 |
| REL-03 | تنبيهات Burn Rate وتنبيهات غير SLO | قياسي | SRE | قواعد التنبيه | 11.1 |
| REL-04† | مسابر وPDB وHPA ومُحددات مختبرة | قياسي | Platform | فحص CI | 6.4 |
| REL-05 | خطة سعة واختبار حمل | كامل | SRE | تقرير الحمل | 5.4 |
| OBS-01 | سجلات مهيكلة بلا PII | أساسي | مالك الخدمة | عينة سجلات | 11 |
| OBS-02 | تتبع موزع مع حدود كاردينالية وتكلفة | قياسي | SRE | لوحة التكلفة | 11.2 |
| API-01† | OpenAPI وأخطاء RFC 9457 و`request_id` | قياسي | قائد Backend | `openapi.yaml` | 19.4 |
| API-02† | Idempotency وCursor وسياسة إيقاف | قياسي | قائد Backend | اختبارات العقد | 19.4 |
| QA-01 | اختبارات وحدة للمنطق الحرج داخل CI | أساسي | QA | تقرير التغطية | 16 |
| QA-02 | تكامل وعقود وE2E | قياسي | QA | سجل CI | 16 |
| QA-03 | طفرة وفوضى وأداء | كامل | QA / SRE | تقارير الأدوات | 16 |
| UX-01† | WCAG 2.2 AA آليًا ويدويًا | قياسي | Frontend | تقرير الوصولية | 8.1 |
| UX-02† | RTL/Bidi وتوطين | قياسي | Frontend | لقطات RTL/LTR | 8.2 |
| OPS-01 | تراجع مختبر | أساسي | SRE | سجل التجربة | 32 |
| OPS-02 | قائمة Go/No-Go موقعة | قياسي | Release Manager | القائمة الموقعة | 32 |
| OPS-03 | Severity وRunbooks وPostmortem | قياسي | SRE | سجل الحوادث | 15 |
| AI-01† | Evals بوابة إصدار | أساسي | مالك AI | نتيجة Golden Dataset | 9.3 |
| AI-02† | أقل صلاحية للوكلاء وموافقة بشرية | أساسي | مالك AI | اختبار الصلاحيات | 9.2 |
| AI-03† | سجل نماذج واختبار عدائي | قياسي | مالك AI | السجل والتقرير | 9.5 |
| FIN-01 | وسوم إلزامية وتنبيهات ميزانية | قياسي | مالك التكلفة | لوحة الفوترة | 14 |
| FIN-02 | اقتصاديات الوحدة | كامل | مالك التكلفة | تقرير شهري | 14 |

---

## 36. القوالب الإلزامية

### 36.1 قالب SLO

```markdown
### SLO: [اسم الخدمة]
- SLI: [تعريف القياس]
- Target: [99.9% / 30d]
- Measurement: [Prometheus / RUM / Logs]
- Error Budget: [الدقائق أو الطلبات]
- Burn Rate Alerts: [14.4x (1h+5m), 6x (6h+30m), 1x (3d+6h)]
- Owner: [الاسم]
```

### 36.2 قالب طلب التغيير (CR)

```markdown
### CR-[رقم]: [العنوان] — [P0 مانع اعتماد / P1 قبل الإطلاق / P2 تحسين]
- المشكلة والمبرر:
- النص أو التغيير المقترح:
- معيار القبول:
- الدليل:
- المالك / الإصدار المستهدف:
```

### 36.3 قالب الاستثناء وقبول المخاطرة

```markdown
| البند | القيمة |
|---|---|
| الضابط أو الثغرة | [المعرف] |
| السبب والأثر | [..] |
| الضابط التعويضي | [..] |
| المالك / المعتمد | [..] / [..] |
| تاريخ الانتهاء | [YYYY-MM-DD] |
```

### 36.4 قالب Postmortem (بلا لوم)

```markdown
# [SEVx] [العنوان] — [YYYY-MM-DD]
- الأثر: [المدة، المستخدمون، الميزانية المستهلكة]
- الخط الزمني: [كشف → استجابة → احتواء → استعادة]
- الأسباب (5 Whys):
- ما نجح / ما تعثر:
- الإجراءات: | الإجراء | المالك | الموعد | التحقق |
```

قوالب STRIDE وADR وRunbook وModel Card ضمن ملفات الحزمة (القسم 23).

---

## 37. المراجع المعيارية المثبتة

| المرجع | الإصدار المثبت | المصدر | تحقُّق 2026-12-30 |
|---|---|---|:---:|
| OWASP ASVS | 5.0.0 | https://github.com/OWASP/ASVS | ✅ |
| OWASP Top 10 | 2025 | https://top10.owasp.org/2025/en/ | ✅ |
| OWASP Top 10 for LLM Applications | 2026 | https://genai.owasp.org/ | ✅ |
| NIST SSDF (SP 800-218) | 1.1 (الإصدار 1.2 مسودة) | https://csrc.nist.gov/projects/ssdf/publications | ✅ |
| SLSA | 1.2 | https://slsa.dev/spec/ | ✅ |
| OpenTelemetry Semantic Conventions | 1.46.0 | https://github.com/open-telemetry/semantic-conventions/releases | ✅ |
| NIST SP 800-63B | الإصدار 4 | https://pages.nist.gov/800-63-4/ | — |
| ISO/IEC 27001 | 2022 | https://www.iso.org/standard/27001 | — |
| CIS Benchmarks | حسب المنتج، يُثبت في SDD | https://www.cisecurity.org/cis-benchmarks | — |
| WCAG | 2.2 | https://www.w3.org/TR/WCAG22/ | — |
| DORA | المقاييس الخمسة | https://dora.dev/ | ✅ |
| RFC 9457 / 9700 / 9745 / 8594 | — | https://www.rfc-editor.org/ | — |

«—» تعني أن المعتمد يؤكد الإصدار قبل التوقيع.

---

## 38. سجل الاعتماد والبنود المفتوحة

| الدور | الاسم | القرار | التاريخ | التوقيع |
|---|---|---|---|---|
| المالك | عامر عمر الأطرش | | | |
| المعتمد | [اسم المعتمد] | | | |
| الأمان | [الاسم] | | | |
| SRE / المنصة | [الاسم] | | | |
| Release Manager | [الاسم] | | | |

**مفتوح قبل الاعتماد:**

- اعتماد القيم الموسومة (مقترح) أو تعديلها.
- تثبيت GitHub Actions بالـ SHA الكامل، وتجربة قوالب CI وKubernetes وCompose على مشروع فعلي (فُحصت صياغتها لا تشغيلها).
- مراجعة قانونية لمهل الإخطار في كل دولة منطبقة.
- مراجعة قوالب الحزمة النثرية سطرًا بسطر.

---

© 2026 — إعداد: **عامر عمر الأطرش**
للتواصل: ‎`+962 778 456 655` | `nsnmsos1988@gmail.com`
