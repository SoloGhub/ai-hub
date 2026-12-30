# ai-hub

ده المكان اللي بيبدأ منه أي مشروع مع Claude أو Codex: دليل قصير، وقواعد واحدة للاتنين.

الريبو هو فولدر مشروع محفوظ على GitHub، ومعاه تاريخ كل تعديل. جنب كل معلومة مصدرها: رسمي، ثانوي، أو استنتاج.

## النظام في سطرين

- **ai-hub (هنا):** الدليل، والقواعد المشتركة في `shared/rules.md`.
- **[ai-project-template](https://github.com/SoloGhub/ai-project-template):** القالب. أي مشروع جديد بيتعمل منه.

GitHub مفيهوش فولدرات تجمع الريبوهات (ثانوي)، فالترتيب بالنوع:

- **الـ AI:** `ai-hub` والقالب، public.
- **الشغل:** ريبو واحد اسمه `work`، private، وكل مشروع فولدر جواه.
- **المواقع:** [sites](https://github.com/SoloGhub/sites)، public، فيه لينكات المواقع كلها في مكان واحد.
- **أي حاجة تانية:** ريبو لوحده من القالب.

لينك الموقع مربوط باسم الريبو اللي طالع منه (رسمي). عشان كده الريبو ده ما يتغيرش اسمه ويفضل public، والتعديل يحصل في `work` ويتنشر منه بموافقة Solo.

## ابدأ مشروع جديد

1. افتح [القالب](https://github.com/SoloGhub/ai-project-template) ودوس **Use this template**، وبعدها **Create a new repository**.
2. اكتب الاسم، واختار **Public** أو **Private**. الصفحة بتبدأ على Public.
3. افتح الريبو الجديد في Claude أو Codex واكتب: "جهّز المشروع ده".
4. جاوب على سؤال الهدف، وهو يملا الملفات.

## Public ولا Private

- **Public:** أي حد يقدر يقرا، ومحدش يعدّل غير اللي معاه صلاحية (رسمي). مناسب للأدوات والقوالب.
- **Private:** إنت بس، واللي تديله صلاحية (رسمي). ابدأ بيه لو فيه بيانات عملاء أو ورق قانوني أو طبي.
- **خد بالك:** لو ملف خاص اترفع على public، مسحه بعدها مش كفاية، لأنه بيفضل في التاريخ (استنتاج).
- **الإيميل:** أي تعديل من موقع GitHub بيتسجل بإيميلك، وبيبان في الـ public. اختيار **Keep my email addresses private** في [إعدادات الإيميل](https://github.com/settings/emails) بيخفيه في التعديلات الجديدة بس (رسمي).

## الأسماء

حروف إنجليزي صغيرة وبينها شرطة، والموضوع الأول: `market-report`، `client-portal`. وكلمة `ai-` في الأول للريبوهات المشتركة بين الأدوات بس.

## كل أداة بتدخل إزاي

الفكرة: توصّل الأداة بـ GitHub مرة، وتختار **All repositories**. الاختيار ده بيشمل الريبوهات الحالية واللي هتتعمل بعدين (رسمي، من نص صفحة إعدادات التطبيق على GitHub).

- **Claude:** عن طريق [تطبيق Claude على GitHub](https://github.com/apps/claude).
- **ChatGPT وCodex:** عن طريق [ChatGPT Codex Connector](https://github.com/apps/chatgpt-codex-connector).
- **Gemini:** الـ public بلينك الريبو، والـ private محتاج ربط GitHub مرة. بياخد نسخة وقت الرفع، ومش بيتحدّث لوحده (رسمي).
- **أي أداة تانية:** الـ public بتتقرا من اللينك. لو هتعدّل أو هتقرا private، وصّلها بنفس الفكرة لو ليها تطبيق على GitHub.
- **أداة بتطلب Token:** ده زي الباسورد (رسمي). ما يتكتبش في ريبو ولا في شات.

عشان تراجع مين واصل: [صفحة التطبيقات في إعدادات GitHub](https://github.com/settings/installations).

## إيه المشترك وإيه لكل مشروع

- **مشترك:** أسلوب الرد، ونظام الشغل، والأمان. الأصل في `shared/rules.md`، ونسخة منه جوه `AGENTS.md` في كل مشروع.
- **لكل مشروع:** الهدف، وقواعده الخاصة، وحالته في `STATUS.md`.
- **المهارات:** في `.agents/skills`. Codex بيقراها من هناك، وClaude بيوصلها من `.claude/skills` (رسمي).

`CLAUDE.md` فيه سطر واحد بيوصّل Claude لـ `AGENTS.md`، فالتعليمات مكتوبة مرة واحدة (رسمي).

## تغيير قاعدة مشتركة

1. افتح `ai-hub` في Claude أو Codex وقول القاعدة الجديدة.
2. في أي مشروع قديم اكتب: "حدّث القواعد المشتركة".

المشاريع القديمة ما بتتحدّثش لوحدها، لازم الخطوة التانية.

## الحماية

- `.gitignore` بيسيب ملفات الدخول والمستندات بره من الأول.
- `scripts/check-files.sh` بيفحص قبل الحفظ، وبيشتغل كمان على GitHub بعد كل رفع.
- الفحص بيمسك أشكال المفاتيح المعروفة وأنواع الملفات. ما بيفهمش لو اسم عميل مكتوب وسط كلام عادي.

## Codex جوه جلسات Claude السحابية

البلجن ما بيتسطبش من ملف جوه الريبو في السحابة (رسمي). اللي بيسطبه هو الـ setup script في إعدادات البيئة السحابية.

## المصادر

رسمي:

- [المواقع على GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [القوالب على GitHub](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)
- [صلاحيات التطبيقات على GitHub](https://docs.github.com/en/apps/using-github-apps/reviewing-and-modifying-installed-github-apps)
- [Tokens على GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [CLAUDE.md وAGENTS.md](https://code.claude.com/docs/en/memory)
- [بيئات Claude السحابية](https://code.claude.com/docs/en/cloud-environments)
- [AGENTS.md في Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md.md)
- [المهارات في Codex](https://learn.chatgpt.com/docs/build-skills.md)
- [GitHub مع Gemini](https://support.google.com/gemini/answer/16176929)

ثانوي:

- [طلب الفولدرات في مجتمع GitHub](https://github.com/orgs/community/discussions/200336)
- [مشاركة المهارات بين Claude Code وCodex](https://dev.to/coreyepstein/how-to-share-skills-and-memory-across-claude-code-codex-and-cursor-544m)
- [بلجنات الريبو ما بتتسطبش في السحابة](https://github.com/anthropics/claude-code/issues/104953)
