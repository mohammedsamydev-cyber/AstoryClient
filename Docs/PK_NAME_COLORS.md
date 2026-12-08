# PK stage 3: name colours by PK points (UNTESTED)

English first, Arabic below. / الشرح بالعربي تحت.

## EN

Branch: `feature/pk-name-colors` (client). Pairs with server branch
`feature/pk-name-sync` (patch P131), which builds on stage 2
(`feature/pk-points-log`, P130). Everything here is UNTESTED: not compiled,
not run. Server stage 2 is also still untested by the owner.

Rule (AstoryServer `Docs/GameServer/PK-SYSTEM-RULES.md` §2): PK points
0-29 = white name, 30-99 = red, 100+ = black. Only the overhead NAME is
coloured; guild, title, HP bars are untouched. Possessed players keep the
reference possess colour (it wins over PK colour).

### How it works

1. Server P131 sends opcode **6562** with PK points keyed by character name:
   a full sync at login (every character with points > 0) and a broadcast
   whenever someone's colour band changes.
2. `UAsdaNetSubsystem` parses it (`HandlePacket_World`, OP_PK_POINTS_SYNC)
   into `PkPointsByName` and fires `OnPkPoints`.
3. `UAsdaWorldSubsystem` applies points to the live actor's nameplate
   (self or peer, matched by name) or at spawn from the cache.
4. `UAsdaNameplateComponent::RefreshNameplate` colours the name:
   red >= `asda.PK.RedAt` (default 30), black >= `asda.PK.BlackAt`
   (default 100). Rollback key: `asda.PK.NameColor 0` (always normal colour).
   Colours are editable UPROPERTYs on the nameplate (`PkRedColor`,
   `PkBlackColor`); the nameplate widget asset does NOT change (no
   regeneration, no editor step).

### Windows test steps

1. Server: build `Patches/AsdaPatch/build.bat`, set `[P131_PkNameSync] Mode=1`
   in patches.ini (default is 0 = log only), restart GameServer.
2. Client: build the branch in the editor/VS as usual, run against that server.
3. Two clients: char A kills char B in free battle 3 times -> A passes 30
   points -> A's name turns red for B (and for A) once the broadcast lands
   (check PatchLog `[pk131] broadcast 6562` and client log `6562 PK:`).
4. White: a fresh char's name stays white. Black: needs 100 points
   (10 kills; or set `asda.PK.BlackAt` lower for a quick check, e.g.
   `asda.PK.BlackAt 40` then 4 kills -> black after red).
5. Decay: 1 point per 6 online minutes; colour reverts when the band
   crossing is broadcast.

---

## AR

الفرع: `feature/pk-name-colors` (الكلاينت). بيشتغل مع فرع السيرفر
`feature/pk-name-sync` (باتش P131)، المبني على مرحلة 2
(`feature/pk-points-log`, P130). كل ده **غير مُختبر**: ماتبنياش وماجربناهوش.
مرحلة 2 نفسها لسه ماتجربتش منك.

القاعدة (ملف `PK-SYSTEM-RULES.md` §2 على السيرفر): نقاط PK من 0 لـ 29 = اسم
أبيض، من 30 لـ 99 = أحمر، 100 أو أكتر = أسود. بيتلون **اسم اللاعب فوق راسه
بس**؛ الكلان واللقب وشريط الدم مش بيتغيروا. اللاعب الممسوك (possess) لونه
الأصلي بيكسب على لون الـ PK.

### بيشتغل إزاي

1. السيرفر (P131) بيبعت أوبكود **6562** فيه نقاط الـ PK بالاسم: مزامنة كاملة
   عند تسجيل الدخول (كل اسم عنده نقاط > 0)، ورسالة عامة لما حد يعدي حد لون
   (أبيض/أحمر/أسود).
2. الكلاينت بيقراه في `HandlePacket_World` ويخزنه في `PkPointsByName`.
3. `UAsdaWorldSubsystem` بيطبق النقاط على بلاكة الاسم (نفسك أو اللاعبين
   اللي حواليك، بالاسم)، أو عند ظهور اللاعب من الكاش.
4. البلاكة بتلوّن: أحمر من `asda.PK.RedAt` (30)، أسود من `asda.PK.BlackAt`
   (100). إلغاء الخاصية: `asda.PK.NameColor 0`. **مفيش أي خطوة في الإيديتور**
   ومفيش أصول بيتعملها إعادة توليد.

### خطوات التجربة على Windows

1. السيرفر: ابني `Patches/AsdaPatch/build.bat`، وحط
   `[P131_PkNameSync] Mode=1` في patches.ini (الافتراضي 0 = تسجيل بس)،
   واعمل ريستارت لـ GameServer.
2. الكلاينت: ابنِ الفرع من الإيديتور/Visual Studio زي العادة واشتغل على
   السيرفر ده.
3. بكلاينتين: اللاعب A يقتل اللاعب B في free battle تلات مرات -> A يعدي
   30 نقطة -> اسمه يحمر عند B (وعنده هو كمان). راقب لوج السيرفر
   `[pk131] broadcast 6562` ولوج الكلاينت `6562 PK:`.
4. الأسود: محتاج 100 نقطة (10 قتلات). للتجربة السريعة قلل الحد:
   `asda.PK.BlackAt 40` -> 4 قتلات يكفوا.
5. الاضمحلال: نقطة كل 6 دقايق أونلاين؛ اللون بيرجع لما الحد يتعدى بالعكس.
