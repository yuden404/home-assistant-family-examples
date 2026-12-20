# Home Assistant examples from a real family system

Free examples. Generic entity names. Copy, rename, test.

Disclosure: these examples come from my paid course, The Family Home That Runs Itself. 76 text lessons, regular price $29, one payment, no video, no money back guarantee. Holiday sale until December 31, 2026: 60% off applied automatically, final price $11.60. Readers of this repo get an extra 15% on the holiday price with code `GITHUB15`, final price $9.86. Gumroad does not stack discount codes, so `GITHUB15` is set to 66% off the regular price until December 31, 2026. Same final price, no math needed. Full lesson list before buying: https://rokach8.gumroad.com/l/wyszfm/GITHUB15

## Examples

1. `examples/leak-alert.yaml` - leak sensors that alert both adults by room name, plus a night water flow check.
2. `examples/presence-fused.yaml` - fused presence from GPS and Wi-Fi, with guest mode and a delay so the house does not empty itself by mistake.
3. `examples/ai-agent-checklist.md` - what to check before you connect an AI agent to your home.
4. `examples/gradual-morning-ramp.yaml` - a 20 minute kids morning ramp: music first, then light and shutter in three steps, with a per room skip toggle that also mutes the speaker.
5. `examples/mosquito-slayer-sunset.yaml` - a plug load that only matters after dark, on at sunset, off at sunrise.
6. `examples/auto-lock-backup-sensor.yaml` - auto-lock 30 seconds after the door closes, triggered by a cheap contact sensor backing up the lock sensor.
7. `examples/armed-but-unlocked.yaml` - catches the gap between arming the house and locking the door.
8. `examples/no-school-auto-mark.yaml` - a no-school helper set at 06:00 from the school calendar, before morning routines run.
9. `examples/unavailable-watchdog.yaml` - critical sensors that must never silently die, one alert if one is unavailable for hours.

## Also from my system, free and open

- [ha-whatsapp-school](https://github.com/yuden404/ha-whatsapp-school) - WhatsApp school and kindergarten groups turned into daily summaries, a weekly schedule, and reminders. AppDaemon, Home Assistant, and an LLM. Read the ban risk warning in that repo before you run it. WAHA is an unofficial WhatsApp client, so use a dedicated number, never your main one.

## Rules these examples follow

- Name sensors by place, not by model. The alert message uses the friendly name.
- A false "nobody is home" costs trust. A false "someone is home" costs a little electricity. Bias accordingly.
- Test presence for a week in observe only mode before you hang the alarm or the AC on it.
- Anything on pressurized pipe is a plumber job. The sensor on the floor is yours.
- A skip toggle must skip everything, including the speaker. Half skipped is just a quieter alarm clock.

## License

Use these examples in your own home. Do not resell them as a course.
