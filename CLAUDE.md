# Jezik

Учење језика у стилу Duolingo-а за говорнике српског: словеначки, шпански и италијански.
Репо: `ludwize/kravos-jezik` (јаван). Пакет: `net.kravos.jezik`. Грана: `main`.

## Правила рада
- Разговарај на српском, ћирилицом, екавицом, кратко и опуштено. Језик интерфејса задржи какав је у апликацији.
- Модел: ради на Sonnet-у. Планирање и тражење багова ради на Opus-у (subagent са `model: opus`). Ако не може, затражи да се модел пребаци.
- Репо је јаван: у фајлове, commit поруке и логове не уписуј ништа лично, ни кључеве ни лозинке.
- Ако се ово разликује од кода, важи код; јави разлику и исправи овај фајл.
- Пре испоруке провери build и екране на емулатору, па реци шта је проверено, а шта није.

## Одлуке о апликацији
- Вежбе додиром, куцањем и говором; streak и дневни циљ одвојени по језику; widget са речју дана.
- Курсеви мешају разговор, путовања, серије и филмове и вести.

## Структура (`app/src/main/java/net/kravos/jezik/`)
- `data/` курс, напредак, сесија
- `audio/Speaker`
- `ui/screens/` пут учења, сесија, вежбе, приче
- `widget/`, `work/` реч дана

## Build и издања
- Kotlin / Compose, minSdk 26, compileSdk и targetSdk 35. Build ради GitHub Actions (`.github/workflows/build.yml`); облачно окружење без приступа Google Maven-у не може да гради Android.
- **Сваки push на `main` прави ново издање** (release `build-N`, верзија `1.0.N`) које апликација сама нуди за ажурирање. За измене без издања користи `[skip ci]`.
- Потписивање: `signing/release.jks.enc` + secret `KP_SIGNING_PASS`. Не комитуј откључан keystore и не мењај кључ, јер ажурирање престаје да ради.
- Самоажурирање: `update/Updater.kt` чита `releases/latest`, па репо мора да остане јаван.
- Курсеви: `course/{sl,es,it}.txt` → `tools/build_course.py` → `assets/courses/*.json`.
- Звук: `tools/gen_audio.py` (Piper гласови), покреће `.github/scripts/audio.sh` на runner-у, са кешом.
- APK се објављује и на грану `ci-logs/apk`.
- Веб: `web/build.py` + `web.yml` на GitHub Pages; напредак на вебу је у localStorage. Измене у `course/` и `tools/` покрећу и веб.

## Тестирање
- Smoke тест на емулатору (`.github/scripts/smoke.sh`): отвара екране, снима их и хвата падове. Резултати иду на грану `ci-logs/smoke`; погледај слике.
- Лог неуспелог build-а: грана `ci-logs/build`.
- Лог генерисања звука: `ci-logs/audio`.

## Уочено у репоу
- README помиње само словеначки, а курсева има три.
- У `app/build.gradle.kts` резервна вредност репоа је `ludwize/kravos.jezik` (тачка уместо цртице). Важи само за build ван GitHub Actions.
