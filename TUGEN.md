# TUGEN-форк `react-native-webview`

Локальный форк upstream [react-native-webview](https://github.com/react-native-webview/react-native-webview)
для лаунчера TUGEN.

## От чего ответвлено

- Upstream: `https://github.com/react-native-webview/react-native-webview.git`
- Тег upstream: `v15.0.0` (`package.json`: `"version": "15.0.0"`)
- Коммит upstream: `1831185b63c59ab891998a1f56dd230afef8a20b`
  (`chore(release): 15.0.0 [skip ci]`, 2026-07-05)
- Ветка форка: `tugen-desktop`
- Тег форка: `v15.0.0-tugen-desktop.1`

Remote `upstream` смотрит на upstream-репозиторий; remote `origin` намеренно не настроен.

## TUGEN-коммиты и зачем они

Правки перенесены из patch-package-патча лаунчера
`bak/tugen.launcher/patches/react-native-webview+15.0.0.patch`
(в патче пути вида `node_modules/react-native-webview/...`, к репозиторию применено через `git apply -p3`).

### 1. `persistCookiesForDomain` — чтобы вход в аккаунт переживал перезапуск приложения

- `apple/RNCWebViewImpl.h`, `apple/RNCWebViewImpl.m`, `apple/RNCWebViewManager.mm` — новое
  view-свойство `persistCookiesForDomain` и метод `persistCookiesOfDomain`, вызываемый после
  `webView:didFinishNavigation:` (в `onLoadingFinish`). WebKit не пишет session-cookies на диск,
  поэтому вход, хранящийся в них, терялся при перезапуске. После каждой загрузки страницы cookies
  указанного домена и его поддоменов получают срок действия «через 100 лет», session-cookies
  становятся постоянными. Меняется только срок действия — имена, значения и флаги cookies не
  читаются и не изменяются.
- `windows/ReactNativeWebView/RCTWebView2ComponentView.cpp`, `.../RCTWebView2ComponentView.h` —
  `PersistCookiesOfDomain()` после успешной навигации: `CookieManager::GetCookiesAsync(L"")`,
  фильтр по домену и поддоменам, `Expires` = сейчас + 400 дней (максимум Chromium), затем
  `AddOrUpdateCookie`.
- `src/WebViewTypes.ts`, `lib/WebViewTypes.d.ts`, `windows/.../RCTWebView2.g.h` — тип и поле
  `persistCookiesForDomain` (`@platform macos, windows`).
- `src/RCTWebView2NativeComponent.windows.ts`, `lib/RCTWebView2NativeComponent.windows.js` —
  проброс свойства в Windows-нативный компонент.

### 2. Windows: `injectedJavaScriptBeforeContentLoaded` до первой навигации

- `RCTWebView2ComponentView.cpp` / `.h` — скрипт регистрируется через
  `CoreWebView2::AddScriptToExecuteOnDocumentCreatedAsync` (`InstallBeforeContentScript`),
  навигация ждёт регистрации (`NavigateOrDefer`): первый документ не должен выполниться без
  скрипта. При изменении скрипта старый id снимается через
  `RemoveScriptToExecuteOnDocumentCreated`.

### 3. Windows: навигация только при смене URI

- `RCTWebView2ComponentView.cpp` — `UpdateProps` сравнивает `oldProps->newSource.uri` с новым
  URI и перезагружает страницу только если адрес действительно изменился; прочие обновления
  пропсов больше не вызывают повторную навигацию.

### 4. Windows: размер WebView при масштабе экрана (например, 125 %)

- `RCTWebView2ComponentView.cpp` — `UpdateLayoutMetrics` переводит `Frame` из DIP в пиксели
  через `PointScaleFactor`, ставит размер `ChildSiteLink.ActualSize` острова в очередь UI-потока
  (`DispatcherQueue().TryEnqueue`, после того как RNW выставит свой размер при подключении
  острова) и задаёт размеры самому WebView2. Без этого XamlIsland рисовал в масштабе 1, и на
  125 % WebView занимал 1 / 1,25 места.

### 5. Windows: `onLoadingError` при неудачной загрузке

- `RCTWebView2ComponentView.cpp` — `OnNavigationCompleted` при `!args.IsSuccess()` и статусе,
  отличном от `OperationCanceled` (это не ошибка, а навигация, заменённая другой), эмитит
  `onLoadingError` с `domain = "CoreWebView2WebErrorStatus"`, `code` = статус ошибки. При
  успешной загрузке вызывается `PersistCookiesOfDomain()`.

### 6. Windows: сборка на Visual Studio 18 (PlatformToolset v145)

- `windows/ReactNativeWebView/ReactNativeWebView.vcxproj` — `PlatformToolset` `v143` →
  `v145`. В VS 18 нет средств сборки v143, без этого проект не собирается.

## Важно про сверку с `node_modules`

В `tugen.launcher/node_modules/react-native-webview` лежала установка от 2026-11-15, которая
старше коммитов лаунчера `eb8ef55` (v143 → v145 в vcxproj) и `d412578` (пересобранный ханк
`UpdateLayoutMetrics` в `RCTWebView2ComponentView.cpp`). Поэтому 9 из 11 файлов форка совпадают с
`node_modules` побайтово, а `RCTWebView2ComponentView.cpp` и `ReactNativeWebView.vcxproj`
отличаются ровно на эти более новые ханки патча. Форк соответствует актуальному файлу патча;
чтобы догнать его, лаунчеру достаточно заново выполнить `patch-package` (патч накладывается на
чистый пакет 15.0.0 без конфликтов).

`lib/` в upstream в `.gitignore` (это результат `bun run prepare`). Два изменённых патчем файла
из `lib/` (`lib/WebViewTypes.d.ts` и `lib/RCTWebView2NativeComponent.windows.js`) добавлены в
репозиторий принудительно (`git add -f`), чтобы 11 файлов патча жили в форке целиком. Остальные
файлы `lib/` собираются командой:

```bash
bun install
bun run prepare:types
bun run build
```

## Что нужно сделать отдельно

- **Создать репозиторий форка на GitHub вручную** и добавить remote `origin`, например:
  ```bash
  git remote add origin git@github.com:<org>/tugen-react-native-webview-desktop.git
  git push -u origin tugen-desktop --tags
  ```
  Сам форк никуда не пушился.
- Адрес репозитория форка и патч-пакет в лаунчере нужно обновлять согласованно.

## Как перебазировать на новый upstream

1. Получить теги/ветки upstream:
   ```bash
   git fetch upstream --tags
   ```
2. Проверить версию в теге и создать новую ветку от нужного тега (например, `v16.0.0`):
   ```bash
   git show v16.0.0:package.json | grep '"version"'
   git checkout -b tugen-desktop-v16 v16.0.0
   ```
   либо перебазировать существующую ветку:
   ```bash
   git rebase v16.0.0 tugen-desktop
   ```
3. Перенести TUGEN-правки. Удобнее всего применить актуальный патч к корню форка:
   ```bash
   git apply -p3 --check ../path/to/tugen.launcher/patches/react-native-webview+16.0.0.patch
   git apply -p3 ../path/to/tugen.launcher/patches/react-native-webview+16.0.0.patch
   ```
   При конфликтах — разрешить вручную, сохраняя смысл правок из разделов выше.
4. Пересобрать `lib/`:
   ```bash
   bun install
   bun run prepare:types
   bun run build
   ```
   Проверить, что `src/`-правки попали в `lib/RCTWebView2NativeComponent.windows.js` и
   `lib/WebViewTypes.d.ts`, и принудительно добавить их (`git add -f`), если `lib/` по-прежнему в
   `.gitignore`.
5. Проверить `diff` изменённых файлов с патченым `node_modules` лаунчера (после свежего
   `patch-package`) и создать новый тег, например:
   ```bash
   git commit -am "TUGEN: ..."
   git tag v16.0.0-tugen-desktop.1
   ```
6. Не пушить в `upstream`; пушить только в `origin` (свой репозиторий форка).
