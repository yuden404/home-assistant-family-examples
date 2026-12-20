# Home Assistant examples from a real family system

Free examples. Generic entity names. Copy, rename, test.

Disclosure: these examples come from my paid course, The Family Home That Runs Itself. 76 text lessons, $29, one payment, no video, no money back guarantee. Full lesson list before buying: https://rokach8.gumroad.com/l/wyszfm

## Examples

1. `examples/leak-alert.yaml` - leak sensors that alert both adults by room name, plus a night water flow check.
2. `examples/presence-fused.yaml` - fused presence from GPS and Wi-Fi, with guest mode and a delay so the house does not empty itself by mistake.
3. `examples/ai-agent-checklist.md` - what to check before you connect an AI agent to your home.
4. `examples/gradual-morning-ramp.yaml` - a 20 minute kids morning ramp: music first, then light and shutter in three steps, with a per room skip toggle that also mutes the speaker.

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
