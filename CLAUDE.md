# Büdcəm

Sadə şəxsi xərc və gəlir izləmə PWA-sı. İstifadəçi Azərbaycan dilində yazır: cavablar və tətbiqin bütün mətnləri Azərbaycan dilində olmalıdır. İstifadəçi "çox qarışıq sistem istəmirəm" deyib, ona görə interfeys sadə qalmalıdır.

## Struktur
- `src/app.html` — tətbiqin bütün kodu (HTML + CSS + JS, bir fayl). Dəyişiklikləri burada edin.
- `src/build.py` — `src/app.html`-dən kökdəki `index.html`-i yaradır. Hər dəyişiklikdən sonra `python3 src/build.py` işlədin və hər iki faylı commit edin.
- `index.html`, `manifest.json`, `sw.js`, ikonlar — GitHub Pages-də yayımlanan fayllar (main budağı, kök qovluq): https://budcem.github.io/ (repo budcem/budcem.github.io; köhnə elshanmov47/budcem ünvanı 2026-11-02 köçürüldü)
- `sw.js` — oflayn işləmə üçün keş. Faylların siyahısı dəyişəndə `CACHE` versiyasını artırın. Öz fayllar: əvvəlcə şəbəkə (yeniliklər dərhal), şəbəkə 3 s-dən çox ləngisə keşdəki nüsxə. Versiyalı kitabxanalar (gstatic Firebase, cdnjs): ayrıca `budcem-lib-v1` keşindən dərhal (cache-first, yeniləmədə silinmir; Firebase versiyası dəyişsə LIB adını artırın). Firebase skriptləri paralel yüklənir (`async=false`), build.py-da preload/preconnect var.

## Məlumat
- Ayrıca saytda (GitHub Pages) hər kəs öz hesabı ilə daxil olur: Firebase layihəsi `budcem-1e99e` (Spark, pulsuz), Email/Password girişi. İstifadəçi adı `ad@budcem.app` e-poçtuna çevrilir. Məlumat Firestore-da `users/{uid}` sənədində (meta) və `users/{uid}/records` kolleksiyasındadır. Qayda: yalnız `request.auth.uid == uid`. Firebase SDK (compat 10.14.1) gstatic-dən yüklənir; sandboxda gstatic bloklanıb, test üçün `npm pack firebase@10.14.1` və Playwright route istifadə edin.
- Yeni hesaba telefondakı köhnə `localStorage` məlumatı (`budcem.v1`) bir dəfə köçürülür (`budcem.uploadedTo`), localStorage silinmir. Hesab doludursa, Xülasədə "Hesaba əlavə et" kartı çıxır. Firebase yüklənməsə (ilk açılış internetsiz), tətbiq köhnə qaydada yalnız telefonda işləyir.
- Saxlanılan sahələr: `categories`, `records`, `reminders`, `done`, `plan`, `cards`, `profile` ({name, photo} — kiçildilmiş JPEG data URI), `catsVersion`. Köhnə məlumatı pozmayın: yeni sahə əlavə edəndə boş olduqda standart dəyər verin.
- Ayarlar (yuxarıdakı profil/dişli düyməsi) pəncərəsində: ad və profil şəkli, tünd rejim, hesab (e-poçt əlavə et, şifrəni dəyiş, bərpa kodunu dəyiş, çıxış) və JSON ehtiyat nüsxə (yüklə / bərpa et).
- Şifrələmə (bulud): məlumat telefonda AES-GCM ilə şifrələnir, Firestore-da yalnız `enc: {iv, ct}` (+ meta-da açıq `catsVersion`) saxlanılır. Təsadüfi açar `users/{uid}/keys/main`-də iki dəfə bağlanıb: parolla (`pw`) və istifadəçinin özünün təyin etdiyi bərpa kodu ilə (`rc`), PBKDF2. Açar telefonda `budcem.key.<uid>`-də qalır (çıxışda silinmir), ona görə parol e-poçtla sıfırlansa, həmin telefonda yeni parolla avtomatik yenidən bağlanır (`syncPass`). Açarı olmayan cihazda sıfırlanmış parolla girəndə bərpa kodu soruşulur. Köhnə şifrəsiz yazılar girişdə şifrələnir (`encryptOld`).
- Taksit kartları: `cards` sahəsi `[{id, name, limit, opening}]` (meta sənəddə). Kartla alış adi xərcdir: `pay: "card"` və `cardId` (bir dəfə sayılır). Karta pul köçürmə `kind: "cardpay"` və `cardId`: xərc deyil, hesabatlarda sayılmır, yalnız həmin kartın borcunu azaldır. `cardId` olmayan köhnə yazılar `card1`-ə aiddir; köhnə `cardOpening` ilk kartın `opening`-inə köçürülür. Kart borcu = opening + kartla xərclər − ödənişlər; qalan borcu düzəltmək fərqi `opening`-ə yazır. Əməliyyatı olan kart silinmir.
- Hesablar (2026-11-02): `acc: "cash"` nağd hesabdır; `acc` olmayan bütün yazılar (köhnələr də) "bank" (Bank kartı) hesabındadır. Köçürmə `kind: "transfer"`, `from`/`to` (bank|cash): xərc/gəlir deyil, hesabatlarda sayılmır, ümumi Qalığı dəyişmir. Karta ödəniş də `acc` daşıya bilər. Kommunal xərcində istəyə bağlı `sub` (İşıq/Su/Qaz).
- Rəylər: Ayarlar → "Bizə müraciət edin" Firestore `feedback` kolleksiyasına {kind, text, uid, user, name, created, ua} yazır (şifrəsiz, admin konsolda oxuyur). Qayda: daxil olmuş istifadəçi öz uid-i ilə `create` və yalnız öz mesajlarını `read` edə bilər. Admin cavabı konsolda `reply` sahəsinə yazır; tətbiq "Müraciətlərim"də göstərir; oxunmamış cavab varsa ayarlar düyməsində və "Bizə müraciət edin"də qırmızı zəng görünür (`budcem.seenReplies`).
- Yenilik bildirişi: `NEWS` sabiti ({id, title, text}) Xülasədə bir dəfə göstərilir (`budcem.newsSeen`); yeni xəbər üçün id və mətni dəyişin.
- Geri al: `store.history` (son 30 əməliyyat, yalnız yazılar: əlavə, dəyişiklik, silmə; köçürmə və karta ödəniş də daxil). Ayarlarda "Silkələyəndə geri al" (`budcem.shakeUndo` yadda qalır; iOS-da Apple icazəni hər açılışda yenidən istəyir, ona görə düyməyə bir dəfə basmaq lazımdır). Silkələmə yalnız son əməliyyatı geri alır (`store.shakeArmed`: yeni əməliyyatda açılır, geri alınanda bağlanır). Kateqoriya, plan və xatırladıcı dəyişiklikləri geri alınmır.
- Kodda `window.claude` yoxlanışları claude.ai artifact versiyası üçündür; ayrıca saytda onlar işləmir və localStorage istifadə olunur.

## Əsas funksiyalar
Xərclər 4 başlıqdan birinə aiddir (Ehtiyac, İstək, İnvestisiya, Kredit) və redaktə olunan xərc maddəsinə. Gəlirlər. Aylıq xülasə və təqvim (gün-gün xərc), ödəniş xatırladıcıları (bir ödəniş ayda bir neçə gün xatırladıla bilər), Plan bölməsi (gəlir planı, başlıq və maddə limitləri), Excel hesabatı (SheetJS cdnjs-dən yüklənir), tünd rejim açarı.

## Yoxlama
Dəyişiklikdən sonra Playwright ilə iPhone ölçüsündə (390px) açıb əsas axınları yoxlayın: xərc əlavə etmək, xülasə, plan, təqvim. Səhifə üfüqi sürüşməməlidir.

## Valyuta (USD / EUR)
- Xərc və gəlir formasında valyuta seçimi var (₼ AZN, $ USD, € EUR). `amount` həmişə manatla saxlanılır, hesabatlar dəyişməyib.
- Xarici valyuta yazılarında əlavə sahələr: `cur` ("USD"|"EUR"), `orig` (valyutada məbləğ), `rate` (1 valyuta = neçə ₼). Sətirdə "10 $ (kurs 1,75)" görünür.
- Kurs standart: USD 1,70, EUR 1,88 (istifadəçi təyin etdi, 2026-11-12). Hər yeni yazıda standart kurs gəlir, yazıda dəyişmək olar, amma yadda saxlanmır (`lastRate` həmişə `DEFAULT_RATE` qaytarır). Kurs avtomatik yenilənmir.
- Xatırladıcılar yalnız manatla işləyir.

## Limit xəbərdarlığı
- Plan bölməsinin yuxarı kartı yalnız limiti olan başlıqların xərclərini plana qarşı sayır; limitsiz başlıqların xərci ayrıca "plana daxil deyil" kimi yazılır (2026-11-12, istifadəçi istəyi).
- Plan limitləri (başlıq və maddə, aylıq) Xülasədə "Limit xəbərdarlığı" kartında göstərilir: limitin 80%-i və ya üzərində olanlar, aşılanlar qırmızı. `limitAlerts()` / `limitAlertsHtml()` funksiyaları.
- Xülasədə "Büdcəm" (əvvəl "Qalıq", sonra "Büdcə") yanındakı göz düyməsi qalıq, gəlir, xərc və bank/nağd məbləğlərini "• • • •" ilə əvəz edir (`shownMoney`, `state.hideBal`, yadda qalmır; hər açılışda görünür).

## Bank kartları və sol menyu (2026-11-04)
- Bank kartları: meta `bankCards: [{id, name}]` (`normBanks`, həmişə `bank` id-li kart var). Köhnə yazılar (acc yoxdur) `bank` kartındadır. Əməliyyatda `acc` = bank kartının id-si ("cash" nağd). `accList()`, `accOf()`, `accPatch()`, `accLabel()`, `bankChips()` köməkçiləridir. Əməliyyatı olan kart silinmir.
- Köçürmə: `from`/`to` istənilən hesab id-si ola bilər; iki açılan siyahı ilə seçilir (`acctOptions`, qruplar: Bank kartları, Nağd, Taksit kartları).
- Bank kartında `opening` (başlanğıc balans, standart 0 — köhnə qalıqlar dəyişmir). "Mövcud balans" yazanda fərq `opening`-ə əlavə olunur (taksit kartı kimi). `accBalance` və `carryIn` opening-i nəzərə alır.
- Qalıq kartında üç düymə: "Bank kartları" (bütün bank kartlarının cəmi, basanda Bank kartları bölməsi), "Nağd", "Taksit kartları" (bütün kartların qalığı = limit − borc; limitsiz kartda bu balansdır, −borc, karta mədaxil müsbət görünür — 2026-11-27; basanda Taksit kartları bölməsi; kartın içində "Xərclənən" (borc), "Limit", "Qalıq" — 2026-11-18 istifadəçi istəyi); altında "Köçürmə". Ayrıca kart düymələri (tiles) yoxdur. Hesabat menyudadır.
- Köçürmə taksit kartları ilə də işləyir: hədəf taksit kartıdırsa `cardpay` yazılır (`accPatch(from)`); taksit kartından bank/nağda köçürmə `kind: "transfer", from: "card:<id>"` — kartın borcunu artırır və öz qalığa əlavə olunur (`isCardOut`, `netOf`, `cardDebt`). Kartdan karta köçürmə yoxdur.
- Bildirişlər: sağ üstdəki zəng (`#noteBtn`, `notes()`, `openNotes()`): bu gün/gecikmiş ödənişlər, müraciətə cavab, yenilik (`NEWS`), plan limitləri, ehtiyat nüsxə. Oxunmamışların sayı qırmızı nişanda; menyu açılanda oxundu sayılır (`budcem.seenNotes`). Ödənişlər bölməsi zəng menyusundakı "Ödənişlər ›" ilə açılır. Xülasədəki yenilik, nüsxə və limit kartları zəngə keçib.
- Sol menyu (`openDrawer`, `#drawerRoot`): profil (şəkil, ad, e-poçt, şifrə, bərpa kodu — `openSettings`), hesabat, nüsxə yüklə/bərpa, tünd rejim, silkələmə, bizə müraciət və ən aşağıda hesabdan çıxış. Menyu düyməsi header-də sol tərəfdədir (`#settingsBtn`).
- Xərc maddəsi / gəlir mənbəyi seçimi (`openPicker`) `byUsage` ilə sıralanır: əvvəl ən çox əməliyyat yazılan maddələr (say, məbləğ yox), sonra əlifba sırası (az). Yeni istifadəçidə hamısı əlifba sırasındadır. İstifadəçi bunu təsdiqlədi (2026-11-06; qısa müddət yalnız əlifba sırası sınandı və geri qaytarıldı).
- Əməliyyatlar siyahısında hər yazının altında hesab balansının dəyişməsi: "Bank kartı: 28,89 ₼ → 27,89 ₼" (`getBalSteps`, `balLine`; render-də yenidən hesablanır). Bütün yazılar tarix+created sırası ilə keçilir. Taksit kartı xərci, karta ödəniş və kartdan köçürmədə kartın limiti varsa qalığı (limit − borc, "… qalığı"), yoxdursa balansı (−borc, "… balansı") göstərilir (2026-11-27); köçürmədə "haradan" hesabı. Yazının altında rəngli "Balansı göstər" yazısı var: basanda dəyişiklik açılır, "Gizlə" ilə bağlanır (`balOpen`, `data-balt`; yadda qalmır, redaktə pəncərəsini açmır). Göz düyməsindən asılı deyil (istifadəçi istəyi).
- Hesabat → "Hesablar": seçilmiş hesab (bank kartı, nağd və ya taksit kartı, açılan siyahı) üzrə aylar: ayın əvvəli, giriş, çıxış, dəyişiklik, ayın sonu (`accountMonths`). Aya basanda həmin ayın günləri (yalnız hərəkət olan günlər) açılır. Taksit kartında borc: alış/çıxarış artırır, ödəniş azaldır. Excel faylında "Hesablar" (aylar) və "Hesablar (günlər)" vərəqləri.
- Əməliyyat forması (2026-11-12, yığcam): Saxla/Ləğv et aşağıda (`.rec-bar`, baş barmaq üçün), valyuta məbləğ sahəsinin içində (₼ $ €, `.curs`), başlıqlar bir sırada 4 düymə (`.types.four`), Tarix və Qeyd yan-yana (`.dn`). İstifadəçi bəyəndi (2026-11-12). Köçürmə pəncərəsi də eyni formadadır (məbləğ yuxarıda, Haradan/Hara yan-yana).

## Valyuta hesabları (2026-11-12)
- Valyuta bank kartı və valyuta nağdı `bankCards`-dadır: `cur` ("USD"|"EUR"), nağd üçün `cash: true` (id `cash-…`), `openingAzn` (başlanğıc balansın manat dəyəri, Büdcəm üçün son kursla). Manat nağdı əvvəlki kimi `"cash"`. Köməkçilər: `accCur`, `isCashAcc`, `bankList`, `cashFxList`, `moneyIn`, `accAmt`, `fxSums`, `cashChips`.
- Valyuta hesabının balansı öz valyutasındadır (`accDelta` → `accAmt`): xərc/gəlirdə `orig`, köçürmədə `fromOrig`/`toOrig`. `amount` həmişə manatla qalır, hesabatlar və Büdcəm manatla.
- Əməliyyat formasında valyuta hesabı seçiləndə valyuta həmin hesaba bağlanır.  Köçürmədə "Hara" siyahısında hələ açılmamış "Nağd dollar/avro" da var (`newCashOpts`, id `new:USD`): saxlayanda hesab avtomatik yaranır. Köçürmədə valyutalar fərqlidirsə "Gələn məbləğ" sahəsi çıxır (son kursla doldurulur). Valyuta hesabından taksit kartına ödəniş `cardpay` + `cur/orig/rate`.
- Xülasədə Bank kartları və Nağd düymələrində valyuta cəmləri kiçik sətirdə ("60 $"). Nağd düyməsi "Nağd" pəncərəsini açır (`openCashSheet`: dollar/avro nağdı əlavə et, mövcud balans).
- Büdcəm kartında ₼ $ € seçimi (`budCur`, `budcem.budCur` yadda qalır, `budBox`). Konvertasiya YOXDUR (istifadəçi istəyi): ₼ — yalnız manat hesablarının cəmi və manat hesablarındakı gəlir/xərc; $ və € — yalnız həmin valyutadakı hesablar (yoxdursa 0). Valyuta hesabı yoxdursa ₼ köhnə qaydada (carryIn + netOf) hesablanır.

## Sürətli açılış (2026-11-17)
- Canlı məlumat gələndə son vəziyyət telefonda eyni açarla şifrəli saxlanır (`budcem.snap`, `budcem.snapUid`; `saveSnap`). Növbəti açılışda Firebase gözlənilmədən dərhal göstərilir (`loadSnap`), canlı məlumat gələndə yenilənir. Bu müddətdə edilən yazılar baza qoşulana qədər gözləyir (`snapOnly`, `dbReady`, `endSnap`). Çıxışda snap silinir. Test: saxta Firebase ilə açılış 2,9 s → 0,05 s.
- `sw.js`: öz fayllar üçün şəbəkə gözləmə müddəti 1,5 s (əvvəl 3 s).

## Xəta və düzəliş (2026-11-27)
- 2026-11-12 – 2026-11-27: `openBankEdit`-də manat kartı üçün `x.cur === cur` (undefined vs null) səhv idi; ad/balans saxlananda `opening` sıfırdan yazılır, əməliyyatlar iki dəfə sayılırdı. Düzəldildi (`(x.cur || null) === cur`). Köhnə səhv dəyərləri bərpa etmək mümkün deyil (tarixçə yoxdur).
- Zəngdə bir dəfəlik "Bank kartı balansını yoxlayın" bildirişi (`balfix`, `budcem.balfixSeen`): yalnız manat bank kartında opening≠0, adı dəyişmiş və ya əlavə kartı olanlara; basanda Bank kartları açılır.
- Qayda: balansa toxunan hər dəyişiklikdən sonra köhnə və yeni build-i eyni məlumatla müqayisə edin (kart adı dəyişmək, mövcud balans yazmaq, əməliyyat əlavə etmək) — scratchpad `rename.js` kimi.

## Yeni il teması (2026-12-29)
- Hər il 20 dekabr – 14 yanvar bütün istifadəçilərdə avtomatik açılır (istifadəçi istəyi): yağan qar (`.ny-snow`, 22 ədəd, toxunuşa mane olmur, pəncərələrin altında qalır), Xülasədə "🎄 Yeni iliniz mübarək! <il>" yazısı, Büdcəm kartının üstündə rəngli işıqlar, + düyməsində qar papağı (`html.ny`). `nySeason`, `nyOn`, `applyNY`.
- Sol menyuda yalnız mövsümdə "Yeni il teması" açarı var; söndürən istifadəçidə `budcem.nyOff` yadda qalır. Azaldılmış hərəkət ayarında qar göstərilmir. Məlumata və balanslara toxunmur.
