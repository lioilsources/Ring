# ROADMAP — Ring

Mobilní multiplayer hra CONTACT: dva prsty dvou lidí na jednom prstenu s fyzikou, Flutter + Supabase Realtime · poslední commit 2026-08-05.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: rozestavěné / spí (prototyp, poslední commit 2026-08-05; větev claude/ring-floating-water-design-vSa4a má novější vodní shader, nemergnutý)
- Stav: rozestavěné / spí (prototyp, poslední commit 2026-08-05; větev claude/ring-floating-water-design-vSa4a má novější vodní shader, nemergnutý)
- Sdílené balíčky: žádné; chybí Ol1n Pass, telemetrie, žádost o hodnocení

## Zbývá

- [ ] Supabase projekt a DB migrace: v repu žádná migrace ani SQL, `rooms` se jen čte v `room_service.dart` (`Prompts/00-PLAN-CONTACT.md` „Supabase DB schéma“, Fáze 2)
- [ ] Multiplayer: kód pro broadcast, sync (`ring_hint`) a lerp existuje; chybí ověření end-to-end, presence „protihráč připojen“, flick přes síť (`Prompts/00-PLAN-CONTACT.md` Fáze 3; neověřeno)
- [ ] Sociální vrstva: friends/invite stránky existují; chybí online status přes Presence, Universal Links (`apple-app-site-association` v repu není), lobby s avatarem (Fáze 4)
- [ ] Polish: particle efekt, zvuky, idle animace prstenu, „Protihráč se odpojil“, dark mode (Fáze 5; v kódu žádná zmínka o particle ani audiu)
- [ ] Fáze 1 (offline fyzika) je v kódu hotová (`PhysicsWorld`, `RingBody`, `FlickDetector`, `GamePainter`, `HapticEngine`, `SandboxPage`); zbývá ladění fyzikálních konstant na zařízení
- [ ] Větev se shaderem vody: rozhodnout o merge do main (`claude/ring-floating-water-design-vSa4a`, 3 commity před main)
- [ ] Sjednotit s konvencemi: bundle id, ikona, Pass/telemetrie, privacy/support stránky; nic z toho v repu není (appka nemá `docs/`)

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
